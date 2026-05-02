# Developer Guide: Architecture

This page documents mimirheim's internal architecture: the data flow from MQTT input to MQTT output, the concurrency model, the solver design, the test architecture, and key design decisions. It is intended for contributors and maintainers.

The canonical authoritative source of implementation decisions is `IMPLEMENTATION_DETAILS.md` in the repository root. This wiki page provides a navigable summary.

---

## Contents

1. [System overview](#1-system-overview)
2. [Configuration loading](#2-configuration-loading)
3. [Concurrency model](#3-concurrency-model)
4. [Readiness state and staleness](#4-readiness-state-and-staleness)
5. [SolveBundle: the data snapshot](#5-solvebundle-the-data-snapshot)
6. [build_and_solve(): the pure function](#6-build_and_solve-the-pure-function)
7. [MIP model design](#7-mip-model-design)
8. [Solver backend](#8-solver-backend)
9. [MQTT publisher](#9-mqtt-publisher)
10. [Fault resilience](#10-fault-resilience)
11. [Testing architecture](#11-testing-architecture)
12. [Module boundaries](#12-module-boundaries)

---

## 1. System overview

```
[MQTT broker]
     │
     │  retained: prices, PV forecasts, load forecasts, device SOC, plug state
     │  not retained: trigger
     ▼
[paho background thread]
     │  on_message → validate → ReadinessState.update()
     │  trigger → is_ready()? → solve_queue.put_nowait(snapshot)
     ▼
[main thread — solve loop]
     │  bundle = solve_queue.get()   (blocks)
     │  result = build_and_solve(bundle, config)
     │  publisher.publish(result)
     ▼
[MQTT broker]
     │
     │  retained: schedule, current, per-device setpoints, last_solve, availability
```

mimirheim is **event-driven**: it does nothing on a timer. Every solve is initiated by a message on the trigger topic. The trigger topic is deliberately not retained — publishing a retained trigger would cause an infinite solve loop after restart.

---

## 2. Configuration loading

At startup, mimirheim:

1. Reads the YAML file at `--config`.
2. Validates it with Pydantic against `MimirheimConfig`.
3. Derives all MQTT topics not explicitly set (via `model_validator`).
4. Exits immediately with a clear error message if validation fails.

All Pydantic models use `ConfigDict(extra="forbid")`. This means any unrecognised field in the config file causes an immediate hard error at startup — there is no silent discard of unknown fields. This is intentional: schema changes are always explicit.

Config is immutable after startup. No config reloading at runtime.

---

## 3. Concurrency model

mimirheim runs exactly two threads:

| Thread | Role |
|--------|------|
| paho background thread | Network I/O, MQTT callbacks, readiness state updates |
| Main thread | Solve loop — assembles bundle, calls solver, publishes result |

```
Background thread:     Main thread:
on_message ───────►  solve_queue (maxsize=1)  ───►  build_and_solve()  ───►  publish()
```

A `threading.Lock` protects `ReadinessState`. The lock is held only long enough to copy state — never during a solve.

`solve_queue` has `maxsize=1`. If a trigger arrives while a solve is already running, `put_nowait` raises `queue.Full` and the trigger is silently dropped. This prevents a queue of stale solves accumulating. The next trigger after the current solve completes picks up the freshest state.

---

## 4. Readiness state and staleness

`ReadinessState` tracks whether mimirheim has all the inputs it needs for a valid solve.

**For sensor topics** (battery SOC, EV SOC, plug state, tank temperatures): readiness is presence-based. Once a retained message has been received since startup, the input is considered available. There is no configurable staleness window for sensors — the most recent retained message is the authoritative value.

**For forecast topics** (prices, PV, load, outdoor temperature): readiness is coverage-based. The set of retained timestamped steps is re-checked on every trigger. A forecast is "ready" when the set of steps covers at least `readiness.min_horizon_hours` of future time. Individual steps are checked for gaps; gaps wider than `readiness.max_gap_hours` produce a warning but do not block the solve.

When a trigger arrives and readiness is not met, mimirheim logs a warning that names the specific missing topics and the reason (e.g. *"0 steps available — topic mimir/input/pv/roof_pv/forecast never received"*) and discards the trigger. The previous retained schedule remains unchanged.

---

## 5. SolveBundle: the data snapshot

`SolveBundle` is a Pydantic model that captures everything mimirheim knows at a given instant. It is created by `ReadinessState.snapshot()` just before the bundle enters the solve queue.

```
ReadinessState (mutable, updated by callbacks)
          │
          │  .snapshot()  [lock held momentarily]
          ▼
SolveBundle (immutable Pydantic model, passed to build_and_solve)
```

`SolveBundle` contains:

- `solve_time_utc`: the current time, floored to the 15-minute boundary
- Resampled flat arrays: prices per step, PV per step, load per step
- Device states: `BatteryInputs`, `EvInputs`, `ThermalBoilerInputs`, etc.
- Per-step confidence values (copied from the raw forecast payloads)

The resampling (from timestamped MQTT payloads to the 15-minute solver grid) is done once at snapshot time, not inside the solver. `build_and_solve()` receives a clean flat representation.

`SolveBundle` uses `ConfigDict(extra="forbid")` like all Pydantic models in mimirheim.

---

## 6. `build_and_solve()`: the pure function

```python
def build_and_solve(bundle: SolveBundle, config: MimirheimConfig) -> SolveResult:
    ...
```

`build_and_solve()` is a **pure function** with no side effects:

- No MQTT calls
- No file I/O
- No logging
- No shared mutable state

It creates a fresh `CBCSolverBackend` (and therefore a fresh CBC model) on every call. It is safe to call from any thread, though in practice it always runs on the main thread.

`debug_dump()` is called by the solve loop **after** `build_and_solve()` returns, not inside it.

---

## 7. MIP model design

### Device contract

Each device class in `mimirheim/devices/` implements a `Device` Protocol with three methods:

| Method | Called by | Purpose |
|--------|-----------|---------|
| `add_variables(ctx, config)` | `build_and_solve()` | Declare decision variables for this device |
| `add_constraints(ctx, config, bundle)` | `build_and_solve()` | Add constraints for this device |
| `objective_terms(ctx, config, bundle)` | `ObjectiveBuilder` | Return terms to add to the objective |

`ModelContext` carries the solver backend and the set of registered variables. It does not carry `SolveBundle` or `MimirheimConfig` — these are always passed explicitly at each call site.

### Power balance

The power balance constraint is assembled in `build_and_solve()` (not inside any device class):

```
import[t] + Σ discharge_d[t] + Σ pv_d[t]  =  export[t] + Σ charge_d[t] + Σ load_d[t]
```

One constraint per time step. Each device contributes its variables to the balance by implementing `charge_terms()` and `discharge_terms()` — not by adding the balance constraint itself.

### Split charge/discharge variables

Batteries and EV chargers use split variables:

- `charge[t]` — power flowing into the device (kW, non-negative)
- `discharge[t]` — power flowing out of the device (kW, non-negative)

This avoids a single signed variable (which would require an integer variable to forbid simultaneous charge and discharge). The power balance constraint sums both directions independently. The SOC equation adds charge-side efficiency and subtracts discharge-side inefficiency:

```
soc[t] = soc[t-1] + Δt × (Σ_i η_i × charge_i[t]) - Δt × (Σ_j (1/η_j) × discharge_j[t])
```

### Piecewise efficiency

Real battery efficiency varies with power level. mimirheim models this as ordered segments, each with a power cap and an efficiency fraction. The solver fills the most efficient segment first (the lowest-efficiency one last) because the objective prefers lower cost. This approximation keeps the model fully linear.

Each segment `i` is a separate variable `charge_seg[t, i]` with upper bound `segment.power_max_kw`. The total charge = `Σ_i charge_seg[t, i]`.

### Objective

```
maximise:  Σ_t  c[t] × (p_export × export[t] - p_import × import[t])
         - Σ_{t,d}  wear_d × (charge_d[t] + discharge_d[t])
```

Where `c[t]` is the per-step confidence value. The confidence scales the price signal, not the physical variables. Physical constraints (SOC bounds, capacity limits) always hold regardless of confidence.

The `ObjectiveBuilder` class assembles this expression from device contributions. It operates as a collector: each device's `objective_terms()` returns a list of `(coefficient, variable)` pairs; the builder sums them and passes the result to the solver backend.

### Full mathematical formulation

The complete model solved each cycle is a mixed-integer linear programme (MILP). A MILP is an optimisation problem where the solver searches for the best values for a set of decision variables — some continuous, some restricted to integers — subject to a set of linear constraints.

**Indices and sets**

- $T$ — set of time steps (typically 4 per hour × horizon hours)
- $\Delta t$ — step duration in hours (0.25 h = 15 minutes)
- $B$ — set of batteries and EV chargers
- $P$ — set of PV arrays and hybrid inverter PV inputs
- $L$ — set of static loads
- $D$ — set of deferrable loads
- $H$ — set of thermal devices (boilers, heat pumps)

**Decision variables — grid**

$$
\text{import}_t \geq 0 \quad \text{(kW, grid import at step } t\text{)}
$$
$$
\text{export}_t \geq 0 \quad \text{(kW, grid export at step } t\text{)}
$$

**Decision variables — storage devices** (batteries, EVs)

For each device $b \in B$ and each charge segment $i$:

$$
\text{charge\_seg}_{t,b,i} \in [0,\ \text{power\_max}_{b,i}] \quad \text{(kW through segment } i\text{)}
$$
$$
\text{discharge\_seg}_{t,b,j} \in [0,\ \text{power\_max}_{b,j}] \quad \text{(kW)}
$$
$$
\text{soc}_{t,b} \in [\text{min\_soc}_b,\ \text{capacity}_b] \quad \text{(kWh)}
$$

**Decision variables — deferrable loads**

For each deferrable load $d \in D$:

$$
y_{t,d} \in \{0, 1\} \quad \text{(binary: 1 if load } d \text{ starts at step } t\text{)}
$$

**Decision variables — thermal devices**

For each on/off thermal device $h \in H$:

$$
z_{t,h} \in \{0, 1\} \quad \text{(binary: 1 if device } h \text{ is on at step } t\text{)}
$$

For SOS2-modulated heat pumps, continuous modulation variables replace the binary; see `IMPLEMENTATION_DETAILS.md §8`.

---

**Power balance constraint** — assembled in `build_and_solve()`, one constraint per step:

$$
\text{import}_t + \sum_{b} \text{discharge}_t^b + \sum_{p} \text{pv}_t^p
= \text{export}_t + \sum_{b} \text{charge}_t^b + \sum_l \text{load}_t^l + \sum_d \text{draw}_t^d + \sum_h \text{elec}_t^h
$$

where $\text{charge}_t^b = \sum_i \text{charge\_seg}_{t,b,i}$, and similarly for discharge.

---

**Battery SOC dynamics** — for each storage device $b$, one constraint per step:

$$
\text{soc}_{t,b} = \text{soc}_{t-1,b}
+ \Delta t \sum_i \eta_{b,i}^{\text{chg}} \cdot \text{charge\_seg}_{t,b,i}
- \Delta t \sum_j \frac{1}{\eta_{b,j}^{\text{dis}}} \cdot \text{discharge\_seg}_{t,b,j}
$$

$\text{soc}_{0,b}$ is fixed to the current measured SOC. Charge efficiency $\eta$ is applied to the power entering the battery; discharge efficiency appears as a divisor because energy leaves the battery faster than the useful output.

---

**Deferrable load power draw** — if load $d$ has profile $[p_0, p_1, \dots, p_{K-1}]$:

$$
\text{draw}_{t,d} = \sum_{s=\max(0, t-K+1)}^{t} y_{s,d} \cdot p_{t-s}
$$

At most one start is permitted:

$$
\sum_t y_{t,d} \leq 1
$$

Start must fall within the allowed window $[t_{\text{earliest}}, t_{\text{latest}} - K + 1]$:

$$
y_{t,d} = 0 \quad \forall\ t \notin [\text{window\_earliest}, \text{window\_latest} - K + 1]
$$

---

**Building thermal model (BTM)** — for space heating heat pumps with `building_thermal` configured:

$$
T_{\text{indoor},t+1} = T_{\text{indoor},t}
+ \frac{\Delta t}{\text{thermal\_capacity}} \left( \text{HP\_output}_t - \text{heat\_loss\_coeff} \cdot (T_{\text{indoor},t} - T_{\text{outdoor},t}) \right)
$$

Comfort bounds enforced at every step:

$$
\text{comfort\_min} \leq T_{\text{indoor},t} \leq \text{comfort\_max}
$$

$T_{\text{indoor},0}$ is fixed to the current measured indoor temperature. $T_{\text{outdoor},t}$ is a parameter (from the outdoor forecast MQTT topic), not a decision variable.

---

**Objective function** — maximise net revenue minus wear cost, weighted by forecast confidence:

$$
\text{maximise} \quad
\sum_t c_t \left( p_t^{\text{exp}} \cdot \text{export}_t - p_t^{\text{imp}} \cdot \text{import}_t \right)
- \sum_{t,b} \text{wear}_b \left( \text{charge}_{t,b} + \text{discharge}_{t,b} \right)
$$

where:
- $c_t \in [0, 1]$ — per-step confidence (minimum across all forecast inputs at step $t$)
- $p_t^{\text{imp}}, p_t^{\text{exp}}$ — electricity prices in EUR/kWh at step $t$
- $\text{wear}_b$ — battery degradation cost in EUR/kWh throughput

Confidence scales the price signal: a step with $c_t = 0.5$ is treated as half as valuable to arbitrage as a fully confident step. Physical constraints (SOC bounds, comfort limits) apply regardless of confidence.

When strategy is `minimize_consumption`, grid import is penalised directly rather than priced. When strategy is `balanced`, the objective is a weighted sum of both terms — see [Configuration](Configuration) for the weight parameters.

---

## 8. Solver backend

mimirheim uses **CBC** (COIN-OR Branch and Cut) via `python-mip`. CBC is bundled inside the `python-mip` package — no external binary installation is required.

The solver is abstracted behind a `SolverBackend` Protocol so any compliant backend can be substituted:

```python
class SolverBackend(Protocol):
    def add_var(self, lb, ub, integer) -> Any: ...
    def add_constraint(self, expr) -> None: ...
    def set_objective_maximize(self, expr) -> None: ...
    def solve(self, time_limit_seconds) -> str: ...  # "optimal" | "feasible" | "infeasible"
    def var_value(self, var) -> float: ...
    def add_sos2(self, variables, weights) -> None: ...
    def objective_value(self) -> float: ...
```

Device classes never import `mip` directly. All solver access is through `ctx.solver`.

**Why CBC over HiGHS?** On the benchmark scenario (`prosumer_ev_48h`: 192 time steps, 768 binary variables), CBC solves in ~1 s while HiGHS takes ~21 s via the Python API. The difference is driven by CBC's aggressive Gomory cut generation, which is highly effective on the temperature-coupled binary chains produced by thermal device constraints. See `SOLVER_REWRITE.md` for the full benchmark.

**SOS2 implementation**: `add_sos2` is emulated with Big-M binary variables rather than relying on a native SOS2 API (which varies across backends):

```
For N weight variables w[0..N-1], create N-1 binary variables b[0..N-2]:
    sum(b) == 1
    w[0] <= b[0]
    w[i] <= b[i-1] + b[i]   (interior)
    w[N-1] <= b[N-2]
```

This is solver-agnostic and portable across any backend that supports binary variables.

**Time limit**: A 59-second cap prevents the solver from blocking the re-solve loop indefinitely. If the limit is hit, CBC returns its best incumbent. A slightly suboptimal schedule is better than no schedule.

---

## 9. MQTT publisher

`MqttPublisher` converts a `SolveResult` into retained MQTT publishes. It has no solve logic and no access to `SolveBundle`.

Published topics per solve:

| Topic | Content | Retain |
|-------|---------|--------|
| `{prefix}/strategy/schedule` | Full 96-step JSON schedule | Yes |
| `{prefix}/strategy/current` | Current-step summary | Yes |
| `{prefix}/device/{name}/setpoint` | Per-device kW for t=0 | Yes |
| `{prefix}/status/last_solve` | Solve status (`ok`/`error`) | Yes |
| `{prefix}/status/dump_available` | Notification that a dump was written | Yes |

The publisher is tested by injecting a mock paho client at construction and asserting that `client.publish()` is called with the correct topic, QoS, retain flag, and JSON payload. No broker is needed for unit tests.

---

## 10. Fault resilience

| Failure mode | mimirheim behaviour |
|-------------|----------------|
| Infeasible solve | Log ERROR; do not publish new schedule; previous retained schedule remains |
| Solver timeout | CBC returns best incumbent; publish that schedule with `solve_status: "feasible"` |
| Exception in `build_and_solve()` | Log ERROR with traceback; continue solve loop; publish error to `last_solve` |
| MQTT disconnect | paho reconnects automatically; republish latest result on reconnect |
| Config load failure | Exit immediately with non-zero code and clear error message |
| Stale inputs | Log WARNING naming the culprit topics; skip the solve; previous schedule retained |

The `mimir/status/last_solve` topic is published after every solve attempt — including failures — so monitoring tools can detect problems without parsing logs.

---

## 11. Testing architecture

### Three layers

| Layer | Scope | Infrastructure | Speed |
|-------|-------|---------------|-------|
| Unit tests | Device constraints, objective, config, MQTT publisher | None (mock paho) | < 5 s |
| Scenario / golden file tests | `build_and_solve()` end-to-end | None (CBC embedded) | 10–60 s |
| Integration tests | Full MQTT round-trip | `amqtt` in-process broker | < 10 s |

All three layers run on `uv run pytest` with no external services.

### Golden file workflow

Each scenario under `tests/scenarios/` has:

```
tests/scenarios/{name}/
  input.json       # serialised SolveBundle
  config.yaml      # MimirheimConfig for this scenario
  golden.json      # expected SolveResult
```

To regenerate golden files after a legitimate solver change:

```bash
uv run pytest --update-golden
```

Review the diff carefully. A golden file change represents a material change to solver behaviour. It must be reviewed as part of every pull request that touches constraints or objective terms.

### Test-driven development

For unit-testable components (device constraint logic, config validation, MQTT publisher), the test must exist and fail before any implementation code is written. For golden file scenarios, write the input files first, then implement, then generate the golden file once the solver passes all unit tests.

See `AGENTS.md` and `IMPLEMENTATION_DETAILS.md §4` for the full TDD workflow.

---

## 12. Module boundaries

```
mimirheim/
  config/
    schema.py        # Pydantic models — no imports from core or io
  core/
    bundle.py        # SolveBundle, SolveResult
    context.py       # ModelContext
    solver_backend.py
    objective.py
    model_builder.py  # build_and_solve()
    confidence.py
    readiness.py
  devices/
    battery.py       # may import from config/schema.py, never from io/
    pv.py
    ev.py
    grid.py
    ...
  io/
    mqtt_client.py
    mqtt_publisher.py
    input_parser.py
  __main__.py
```

**Boundary rules:**

- `devices/` may import from `config/`. They must never import from `io/`.
- `core/` may import from `config/`. It must not import from `io/`.
- `io/` may import from `core/` and `config/`, but `io/` is never imported by `core/` or `devices/`.
- `build_and_solve()` is a pure function with no I/O. No logging, no file writes, no MQTT calls inside it.

These boundaries ensure the solver can be tested without infrastructure and that I/O choices can be changed without touching solver logic.

See `IMPLEMENTATION_DETAILS.md` for the complete rationale behind each boundary decision.
