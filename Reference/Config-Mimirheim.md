# Mimirheim — Full Configuration Reference

This page is auto-generated from `mimirheim/config/schema.py` by `scripts/extract_config_docs.py`. **Do not edit it manually** — edit the source schema and run the script to regenerate.

Each section corresponds to a Pydantic model. Fields marked *(required)* have no default and must be set explicitly. Start with [Configuration](Configuration) for the narrative guide and [Devices](Devices) for conceptual explanations of each device type.

## `MqttConfig`

MQTT broker connection parameters.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | `str` | *(required)* | MQTT broker hostname or IP address. |
| `port` | `int` | `1883` | MQTT broker port. |
| `client_id` | `str | None` | `None` | MQTT client identifier. Defaults to 'mimir' when not set. |
| `topic_prefix` | `str` | `'mimir'` | Topic prefix for all mimirheim topics. |
| `username` | `str | None` | `None` | Broker username. Omit for anonymous access. |
| `password` | `str | None` | `None` | Broker password. |
| `tls` | `bool` | `False` | Enable TLS for the broker connection. Set to true when the broker listens on an encrypted port (typically 8883). |
| `tls_allow_insecure` | `bool` | `False` | Skip broker certificate verification when TLS is enabled. Useful for self-signed certificates on private networks. Has no effect when tls is false. |

## `GridConfig`

Configuration for the grid connection.

There is exactly one grid connection per mimirheim instance (a single grid:
section, not a named map). It defines the physical limits of what can be
imported from or exported to the public grid.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `import_limit_kw` | `float` | *(required)* | Maximum grid import power in kW. |
| `export_limit_kw` | `float` | *(required)* | Maximum grid export power in kW. |

## `BalancedWeightsConfig`

Objective weights used when strategy is 'balanced'.

Controls the relative importance of cost minimisation versus grid
independence. Only the ratio matters — weights are normalised before use.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `cost_weight` | `float` | `1.0` | Weight on cost/revenue terms. |
| `self_sufficiency_weight` | `float` | `1.0` | Weight on grid import penalty terms. |

## `ObjectivesConfig`

Objective function parameters.

The active strategy is read from the MQTT topic mimir/input/strategy at
runtime, not from this config section. This section contains only the
parameters that tune objective behaviour — specifically the weights used
when the balanced strategy is active.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `balanced_weights` | `BalancedWeightsConfig | None` | `None` | Objective weights for the balanced strategy. Null = equal weighting. |
| `min_dispatch_gain_eur` | `float` | `0.0` | Minimum benefit in EUR over the naive baseline required for mimirheim to dispatch storage. The benefit is naive_cost_eur - (optimised_cost_eur - heat_credit_eur): the value of a heat store boost counts, battery soc_credit_eur does not. Below this threshold an idle schedule is published instead, with every heat store boost off. 0.0 (default) disables the check. Applies to minimize_cost and balanced only. |
| `exchange_shaping_weight` | `float` | `0.0` | Weight for the optional secondary exchange-minimisation term lambda * sum_t(import_t + export_t). 0.0 (default) disables the term. Use a value orders of magnitude smaller than typical energy prices (e.g. 1e-4) to break solver indifference without distorting the primary economic objective. |

## `ConstraintsConfig`

Hard constraints on grid power, applied independently of strategy.

These are enforced as inviolable solver constraints, not as penalty terms.
They apply across the full planning horizon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `max_import_kw` | `float | None` | `None` | Hard cap on grid import in kW. |
| `max_export_kw` | `float | None` | `None` | Hard cap on grid export in kW. |

## `SolverConfig`

Solver tuning parameters for the CBC MILP backend.

Controls resource limits and performance characteristics of the solver.
These settings do not affect solution correctness — only how quickly the
solver finds and proves the optimal schedule.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `max_horizon_steps` | `int` | `288` | Hard cap on the solve horizon in 15-minute steps. 96 = 24 h, 192 = 48 h, 288 = 72 h. Bundles longer than this are trimmed before building the model. Minimum 96 (24 h) to ensure the schedule covers at least one full day. |
| `threads` | `int` | `-1` | CBC solver threads. -1 = use all available CPU cores. 1 = single-threaded. |
| `time_limit_seconds` | `float` | `59.0` | Wall-clock budget for one solve cycle, in seconds. On expiry the solver returns its best incumbent instead of a proven optimum. Also the longest a solve can block the next trigger, because the solve loop is single-threaded. The minimize_consumption strategy splits this budget across its two phases. Default 59 s, which fits inside a 60-second cycle. |

## `ReadinessConfig`

Tuning parameters for forecast coverage checks before a solve.

mimirheim does not require 24 hours of forecast data to solve. Instead, it
solves over whatever horizon all forecasts jointly cover. These settings
control when that coverage is deemed sufficient to solve, when to warn,
and what constitutes a gap in the data.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `min_horizon_hours` | `float` | `1.0` | Minimum forecast coverage in hours to attempt a solve. |
| `warn_below_hours` | `float` | `8.0` | Log a warning when available horizon is below this value in hours. |
| `max_gap_hours` | `float` | `2.0` | Log a warning when any gap between consecutive forecast points exceeds this value in hours. The solve proceeds regardless: resampling holds the last known value across the gap. |

## `ControlConfig`

Parameters for the mode-arbitration and enforcer-selection engine.

These values govern how ``assign_control_authority`` selects the single
closed-loop enforcer device for each time step. All fields are optional;
the defaults are conservative values suitable for a typical residential
installation.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `exchange_epsilon_kw` | `float` | `0.05` | Grid exchange below this value in kW is treated as near-zero. Enforcer activation applies only to steps below this threshold. |
| `headroom_margin_kw` | `float` | `0.1` | Minimum absorption headroom in kW for a device to be eligible as enforcer. Devices below this threshold at their current operating point are excluded. |
| `switch_delta` | `float` | `0.05` | Challenger must exceed current enforcer score by this amount to trigger a switch. Prevents oscillation when two devices score similarly. |
| `min_enforcer_dwell_steps` | `int` | `2` | Minimum consecutive steps a device remains enforcer once selected. Device becomes ineligible immediately if it loses availability or headroom. |

## `InputsConfig`

MQTT input topic configuration.

These are the topics on which mimirheim receives data from external tools and
home automation integrations. All topics are retained by publishers so
mimirheim receives the latest value immediately on (re)connect.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `prices` | `list[str]` | `factory: list` | Price topics in priority order. Defaults to a one-element list, '[{mqtt.topic_prefix}/input/prices]', when left empty. Merged per step by highest confidence; earlier entries win ties. |

## `OutputsConfig`

MQTT output topic configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `schedule` | `str | None` | `None` | Topic for the full horizon schedule. Defaults to '{mqtt.topic_prefix}/strategy/schedule'. |
| `current` | `str | None` | `None` | Topic for the current-step strategy summary. Defaults to '{mqtt.topic_prefix}/strategy/current'. |
| `last_solve` | `str | None` | `None` | Topic for the retained solve-status message. Defaults to '{mqtt.topic_prefix}/status/last_solve'. |
| `availability` | `str | None` | `None` | Topic for birth ('online') and last-will ('offline') messages. Defaults to '{mqtt.topic_prefix}/status/availability'. |

## `HomeAssistantConfig`

Configuration for Home Assistant MQTT discovery.

When enabled, mimirheim publishes MQTT discovery payloads to the configured
discovery prefix on every broker connection. Home Assistant picks these up
automatically and creates entities for the schedule outputs and per-device
setpoints without any manual YAML configuration in HA.

See: https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` | Enable HA MQTT discovery. Default: false. |
| `discovery_prefix` | `str` | `'homeassistant'` | Topic prefix used by HA for discovery. Default: 'homeassistant'. |
| `device_name` | `str` | `'mimir'` | Human-readable device name shown in HA. |
| `device_id` | `str | None` | `None` | Stable device identifier for the HA device registry. Defaults to mqtt.client_id. |

## `DebugConfig`

Debug and diagnostic configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` | Enable DEBUG logging and solve dumps. |
| `dump_dir` | `Path | None` | `None` | Directory for solve dumps. Null = disabled. |
| `max_dumps` | `int` | `50` | Maximum retained dump pairs. |

## `ReportingConfig`

Configuration for the standalone mimirheim-reporter daemon.

This section is independent of ``debug``. Setting ``debug.enabled = false``
does not suppress reporting; the two systems serve different purposes.

``debug`` controls log verbosity and ad-hoc developer dumps. ``reporting``
controls the production-grade report archive consumed by mimirheim-reporter.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` | Enable production dump writing and MQTT notification. |
| `dump_dir` | `Path | None` | `None` | Directory for solve dumps shared with mimirheim-reporter. Null = disabled. |
| `max_dumps` | `int` | `200` | Maximum retained dump pairs. 0 = unlimited. |
| `notify_topic` | `str | None` | `None` | MQTT topic for dump-available notifications. Defaults to '{mqtt.topic_prefix}/status/dump_available' when not set. |

## `SocTopicConfig`

MQTT topic configuration for a state-of-charge sensor reading.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic` | `str | None` | `None` | MQTT topic publishing the SOC value. Defaults to the device-specific path derived from mqtt.topic_prefix when not set. |
| `unit` | `Literal['kwh', 'percent']` | `'percent'` | Unit of the published value. 'percent' (default) when the sensor publishes a 0–100 percentage; mimirheim converts to kWh using the device capacity. 'kwh' when the sensor publishes an absolute energy value. Most residential inverters report SOC as a percentage. Prefer 'kwh' if your inverter supports it: the conversion from percent introduces a small systematic error if capacity_kwh in config drifts from the cell's actual usable capacity as the battery ages. Always set this field explicitly — do not rely on the default. |

## `EfficiencySegment`

One segment of a piecewise-linear efficiency curve.

A battery or EV charger does not have a single fixed efficiency — it
varies with the power level. Representing this as a list of segments
keeps the solver model fully linear while approximating the real curve.

Each segment covers a power range from 0 up to power_max_kw. To model
the full charge direction, list segments in order; the solver fills the
lowest-efficiency segment first when the curve is concave.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_max_kw` | `float` | *(required)* | Maximum power through this segment in kW. |
| `efficiency` | `float` | *(required)* | Round-trip efficiency fraction [0, 1]. |

## `EfficiencyBreakpoint`

A single point on a piecewise-linear battery efficiency curve.

Used with the SOS2 efficiency model (see ``BatteryConfig.charge_efficiency_curve``).
The solver interpolates efficiency linearly between adjacent breakpoints using
a SOS2 (Special Ordered Set type 2) constraint, which enforces that the operating
point lies on exactly one linear segment of the curve at any time step.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_kw` | `float` | *(required)* | AC power in kW at this breakpoint. |
| `efficiency` | `float` | *(required)* | Round-trip efficiency fraction. |

## `BatteryInputsConfig`

MQTT input topic configuration for a battery device.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `soc` | `SocTopicConfig` | `factory: SocTopicConfig` | Battery state-of-charge MQTT topic configuration. Defaults to derived topic with percent unit. |

## `BatteryCapabilitiesConfig`

Hardware capability flags for a battery inverter.

These fields describe what the physical hardware can do. They are used to
configure how mimirheim communicates the schedule to the device, not to change
the solver model.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `staged_power` | `bool` | `False` | Hardware accepts only discrete power stages, not continuous values. |
| `zero_exchange` | `bool` | `False` | Battery inverter supports a closed-loop zero-exchange firmware mode. When True, the inverter autonomously holds grid exchange near zero using local CT measurements. |

## `BatteryOutputsConfig`

MQTT output topic configuration for a battery device.

Each field is optional. A ``None`` value means mimirheim will not publish that
particular output. The corresponding capability flag in
``BatteryCapabilitiesConfig`` must also be True for the topic to be active.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `exchange_mode` | `str | None` | `None` | MQTT topic for the closed-loop zero-exchange mode boolean flag. Defaults to '{mqtt.topic_prefix}/output/battery/{name}/exchange_mode' when not set. |
| `soc_ratchet` | `str | None` | `None` | MQTT topic for the full-charge policy status, published retained and read back on startup. Defaults to '{mqtt.topic_prefix}/status/battery/{name}/soc_ratchet' when not set. |

## `SocRatchetConfig`

Periodic full-charge policy for a lithium battery.

A lithium pack whose cells are never brought to the top of their range stops
balancing: the BMS has no opportunity to equalise, the weakest cell drifts,
and usable capacity falls away without anything reporting a fault. The cure
is a full charge every so often, and the question is only how to make the
optimiser pay for it in the cheapest hours rather than at an arbitrary
moment.

The mechanism is a ratchet with a deadline and a hold. A dynamic minimum SOC
climbs by a step for every interval that passes without a measured full
charge, up to a cap; once the due time falls inside the horizon the SOC is
constrained to reach the target and to stay there. Three design choices,
each because this is a planner with a horizon rather than a controller
reacting to live SOC:

- The climb is driven by **time since the last observed full charge**, not
  by depth of discharge. Elapsed time without balancing is the quantity that
  matters. A trigger keyed to hitting the floor never fires for a battery
  that cycles shallowly forever, and that is precisely the pack whose cells
  drift unnoticed.
- A success resets the floor to zero rather than unwinding it stepwise. A
  floor that decays gradually is hysteresis for a trigger that fires per
  discharge episode; with a time-based trigger, reaching the threshold means
  the goal was met and the next interval starts clean.
- The charge is **held** at the top, and it is planned to ``target_pct``
  rather than to the reset threshold. Passive balancing bleeds the highest
  cells at tens of milliamps, and only while they sit in the upper voltage
  knee; the BMS recalibrates its SOC estimate only once the charge current
  has tapered at the voltage limit. Both need dwell time at the top. That
  dwell does not happen by itself when a planner dictates the SOC
  trajectory, so the plan asks for it explicitly: ``soc[t] >= target`` on
  enough consecutive step boundaries to cover ``hold_hours``. A single
  quarter-hour at 97% gives neither, which is why the target is 100% and
  the reset threshold is not.

The rising floor alone cannot guarantee a full charge - it is capped well
below 100%, and it only squeezes the usable window. So once the deadline
enters the solve horizon, the SOC is constrained to reach ``target_pct``
and stay there for ``hold_hours``. That is a constraint on the state at a
time, not an instruction to charge at a time: the solver still chooses
which quarter-hours to buy the energy in, which is the whole reason for
doing this inside the optimiser instead of leaving it to the inverter.

A hard constraint rather than a priced preference, for the same reason the
EV departure target is one: a partially completed balance charge is not a
balance charge. It is also the only shape that works under every strategy.
``minimize_consumption`` fixes the total import volume in a first phase that
sees only constraints, so a penalty term would be invisible to it at any
magnitude; under ``balanced`` a penalty competes with the configured
weights. A constraint is respected by both, and it needs no tuning knob
whose right value depends on the price curve.

Which step the target is pinned to is decided by the solver, not by this
configuration - see ``model_builder._probe_care_targets``.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` | Enable the periodic full-charge policy. Off by default. |
| `target_interval_days` | `float` | `7.0` | Days the battery may go without a full charge before the floor climbs. |
| `full_threshold_pct` | `float` | `97.0` | Observed SOC, in percent of capacity, that counts as a full charge. |
| `step_pct` | `float` | `5.0` | Percentage points of capacity added to the floor per missed interval. |
| `cap_pct` | `float` | `80.0` | Ceiling on the dynamic floor, in percent of capacity. |
| `target_pct` | `float` | `100.0` | SOC, in percent of capacity, the plan is asked to reach and hold. |
| `hold_hours` | `float` | `2.0` | Hours the SOC must stay at or above the target once reached. 0 = a single touch. |

## `BatteryConfig`

Configuration for a DC-coupled residential battery.

Two efficiency models are supported:

**Stacked-segment model** (``charge_segments``): Each segment is an independent LP
variable bounded by a flat efficiency. Use this when the efficiency curve is
approximated by a small number of steps. This was the original model.

**SOS2 piecewise-linear model** (``charge_efficiency_curve``): Uses a SOS2
constraint to interpolate efficiency linearly between breakpoints. Use this when
you have manufacturer-measured efficiency at several power levels and need accurate
continuous interpolation.

Exactly one of ``charge_segments`` or ``charge_efficiency_curve`` must be
provided for each direction. Providing both, or neither, raises a
``ValidationError``.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `capacity_kwh` | `float` | *(required)* | Usable capacity in kWh. |
| `min_soc_kwh` | `float` | `0.0` | Minimum SOC in kWh. |
| `charge_segments` | `list[EfficiencySegment] | None` | `None` | Stacked-segment efficiency model for charging. Mutually exclusive with charge_efficiency_curve. Exactly one must be provided. |
| `discharge_segments` | `list[EfficiencySegment] | None` | `None` | Stacked-segment efficiency model for discharging. Mutually exclusive with discharge_efficiency_curve. Exactly one must be provided. |
| `charge_efficiency_curve` | `list[EfficiencyBreakpoint] | None` | `None` | SOS2 piecewise-linear efficiency curve for charging. First breakpoint must be at power_kw=0.0. Mutually exclusive with charge_segments. |
| `discharge_efficiency_curve` | `list[EfficiencyBreakpoint] | None` | `None` | SOS2 piecewise-linear efficiency curve for discharging. First breakpoint must be at power_kw=0.0. Mutually exclusive with discharge_segments. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Battery degradation cost per kWh of energy throughput (charge + discharge), in EUR. The solver subtracts this cost from every kWh cycled, so it will not dispatch the battery for a price spread smaller than this value. Set to 0.0 (default) to optimise purely on energy prices without modelling wear. To estimate a representative value: divide the battery replacement cost by the expected lifetime throughput. Example: a 10 kWh battery costing €3,000 with 3,000 expected full cycles has €3,000 / (3,000 × 10 kWh) = €0.10/kWh of throughput. Typical residential LFP values fall in the €0.03–€0.12/kWh range. |
| `optimal_lower_soc_kwh` | `float` | `0.0` | Preferred minimum state of charge in kWh. When the SOC falls below this level, the solver accrues a penalty proportional to the deficit. Acts as a soft lower bound: the solver may still dispatch below this level when the price spread justifies it. Must be >= min_soc_kwh and <= capacity_kwh. |
| `soc_low_penalty_eur_per_kwh_h` | `float` | `0.0` | Penalty rate for SOC below optimal_lower_soc_kwh, in EUR per kWh of deficit per hour. Set to 0.0 (default) to disable. A value of 0.10 adds a 0.10 EUR × kWh-deficit × hours cost per step, discouraging dispatch below the optimal level for any price spread smaller than this rate. |
| `reduce_charge_above_soc_kwh` | `float | None` | `None` | SOC level in kWh above which max charge power begins to decrease linearly to reduce_charge_min_kw at capacity_kwh. Must be strictly between min_soc_kwh and capacity_kwh. Must be set together with reduce_charge_min_kw. |
| `reduce_charge_min_kw` | `float | None` | `None` | Max charge power in kW at full capacity (capacity_kwh). The charge power limit decreases linearly from max_charge_kw at reduce_charge_above_soc_kwh to this value at capacity_kwh. Must be strictly greater than 0 and strictly less than the sum of charge segment power_max_kw values. Must be set together with reduce_charge_above_soc_kwh. |
| `reduce_discharge_below_soc_kwh` | `float | None` | `None` | SOC level in kWh below which max discharge power begins to decrease linearly to reduce_discharge_min_kw at min_soc_kwh. Must be strictly between min_soc_kwh and capacity_kwh. Must be set together with reduce_discharge_min_kw. |
| `reduce_discharge_min_kw` | `float | None` | `None` | Max discharge power in kW at minimum SOC (min_soc_kwh). The discharge power limit decreases linearly from max_discharge_kw at reduce_discharge_below_soc_kwh to this value at min_soc_kwh. Must be strictly greater than 0 and strictly less than the sum of discharge segment power_max_kw values. Must be set together with reduce_discharge_below_soc_kwh. |
| `capabilities` | `BatteryCapabilitiesConfig` | `factory: BatteryCapabilitiesConfig` | Hardware capability flags. |
| `inputs` | `BatteryInputsConfig | None` | `factory: BatteryInputsConfig` | MQTT input topic configuration for battery state readings. Defaults to an empty model so topics are derived with percent unit. Set to null to opt out of MQTT inputs entirely. |
| `outputs` | `BatteryOutputsConfig` | `factory: BatteryOutputsConfig` | MQTT output topic configuration for battery control signals. |
| `soc_ratchet` | `SocRatchetConfig` | `factory: SocRatchetConfig` | Periodic full-charge policy. Disabled by default. |
| `min_charge_kw` | `float | None` | `None` | Minimum charge power in kW when the battery is actively charging. The battery either charges at this power or above, or stays idle (0 kW); intermediate charge powers are excluded from the solution space. Safe to combine with min_discharge_kw: the solver models idle as a distinct state, so setting both floors does not force the battery to cycle. Default None = no floor applied. |
| `min_discharge_kw` | `float | None` | `None` | Minimum discharge power in kW when the battery is actively discharging. The battery either discharges at this power or above, or stays idle (0 kW); intermediate discharge powers are excluded from the solution space. Safe to combine with min_charge_kw. Default None = no floor applied. |

## `EvInputsConfig`

MQTT input topic configuration for an EV charger device.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `soc` | `SocTopicConfig` | `factory: SocTopicConfig` | Vehicle SOC MQTT topic configuration. Defaults to derived topic with percent unit. |
| `plugged_in_topic` | `str | None` | `None` | MQTT topic for the EV plug state. Defaults to '{mqtt.topic_prefix}/input/ev/{name}/plugged_in' when not set. |

## `EvCapabilitiesConfig`

Hardware capability flags for an EV charger.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `staged_power` | `bool` | `False` | Hardware accepts only discrete power stages, not continuous values. |
| `zero_exchange` | `bool` | `False` | EVSE supports a closed-loop zero-exchange firmware mode. Requires v2h=True. The charger autonomously holds grid exchange near zero using local CT measurements. |
| `v2h` | `bool` | `False` | Hardware supports vehicle-to-home discharge (bidirectional power flow). Required when zero_exchange=True. |
| `loadbalance` | `bool` | `False` | EVSE firmware supports autonomous charge-only excess-PV following mode. When asserted, the EVSE self-regulates to available PV surplus. |

## `EvOutputsConfig`

MQTT output topic configuration for an EV charger.

Each field is optional. A ``None`` value means mimirheim will not publish that
particular output. Capabilities must also be enabled (see
``EvCapabilitiesConfig``) for the corresponding topic to be published.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `exchange_mode` | `str | None` | `None` | MQTT topic for the closed-loop zero-exchange mode boolean flag. Defaults to '{mqtt.topic_prefix}/output/ev/{name}/exchange_mode' when not set. |
| `loadbalance_cmd` | `str | None` | `None` | MQTT topic for the load-balance mode enable boolean flag. Defaults to '{mqtt.topic_prefix}/output/ev/{name}/loadbalance' when not set. |

## `EvConfig`

Configuration for an EV charger with optional vehicle-to-home (V2H) discharge.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `capacity_kwh` | `float` | *(required)* | Vehicle battery capacity in kWh. |
| `min_soc_kwh` | `float` | `0.0` | Minimum SOC in kWh. |
| `charge_segments` | `list[EfficiencySegment]` | *(required)* | Piecewise efficiency segments for charging. |
| `discharge_segments` | `list[EfficiencySegment]` | `factory: list` | Piecewise efficiency segments for V2H discharge. Empty = no V2H. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Vehicle battery degradation cost per kWh of energy throughput, in EUR. The solver subtracts this cost from every kWh charged or discharged (V2H), so it will not cycle the vehicle battery for a price spread smaller than this value. Set to 0.0 (default) to optimise purely on energy prices. To estimate: divide the expected battery replacement cost by the expected lifetime throughput. Example: a 60 kWh vehicle battery with a €8,000 pack and 1,500 full cycles gives €8,000 / (1,500 × 60 kWh) = €0.089/kWh. |
| `capabilities` | `EvCapabilitiesConfig` | `factory: EvCapabilitiesConfig` | Hardware capability flags. |
| `min_charge_kw` | `float | None` | `None` | Minimum charge power in kW when the EVSE is actively charging. IEC 61851 mandates ≥ 6 A per phase; single-phase 230 V = 1.38 kW, three-phase = 4.14 kW. The charger either charges at this power or above, or draws nothing; intermediate charge powers are excluded from the solution space. Applies to both V2H and charge-only chargers. Default None = no floor applied. |
| `min_discharge_kw` | `float | None` | `None` | Minimum V2H discharge power in kW when the EVSE is actively discharging. The charger either discharges at this power or above, or stays idle; intermediate discharge powers are excluded from the solution space. Safe to combine with min_charge_kw. Has no effect when discharge_segments is empty, because a charge-only charger cannot discharge at all. Default None = no floor applied. |
| `outputs` | `EvOutputsConfig` | `factory: EvOutputsConfig` | MQTT output topic configuration. |
| `inputs` | `EvInputsConfig | None` | `factory: EvInputsConfig` | MQTT input topic configuration for EV state readings. Defaults to an empty model so topics are derived with percent unit. Set to null to opt out of MQTT inputs entirely. |

## `PvCapabilitiesConfig`

Hardware capability flags for a PV array.

These flags declare what control outputs the inverter accepts. Enabling a
capability causes mimirheim to publish a corresponding output topic each solve
cycle. Capabilities that are False are never published, even if an output
topic is configured.

PV arrays support four mutually exclusive (or partially exclusive) control modes:

1. **Fixed** (no capabilities, no ``production_stages``): mimirheim treats the
   per-step forecast as a constant. No output topics are published. All other
   dispatchable devices schedule around the fixed PV output.

2. **Continuous power limit** (``power_limit: true``): mimirheim adds a
   continuous decision variable per step, bounded by the forecast. The solver
   may curtail to any value in ``[0, forecast_kw]``. The chosen setpoint is
   published as a kW value each cycle.

3. **On/off** (``on_off: true``): mimirheim adds a binary per step. The array
   either produces the full forecast or is switched off completely. Mutually
   exclusive with ``power_limit``. Both may be combined: ``pv_kw[t]`` is then
   bounded by ``forecast[t] * pv_on[t]``.

4. **Staged** (``production_stages`` list in ``PvConfig``): the inverter only
   accepts specific discrete power levels. mimirheim adds one binary variable
   per step per stage; exactly one stage is active at a time. The chosen stage
   register value is published as the ``power_limit_kw`` setpoint. This mode
   is configured entirely via ``PvConfig.production_stages`` — there is no
   corresponding capability flag here. It is mutually exclusive with
   ``power_limit`` and ``on_off``.

5. **Zero-export** (``zero_export: true``): orthogonal to all modes above.
   When selected by the arbitration engine as the closed-loop enforcer for a
   step, mimirheim publishes ``true`` to the inverter's zero-export register.
   The inverter firmware then uses local CT measurements to prevent grid export
   in real time. mimirheim decides *whether* the mode should be active per
   step; the inverter performs the real-time enforcement autonomously.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_limit` | `bool` | `False` | Inverter accepts a continuous production limit setpoint in kW. |
| `zero_export` | `bool` | `False` | Inverter has a boolean zero-export mode register. When True, the inverter autonomously prevents grid export using local CT measurements. |
| `on_off` | `bool` | `False` | Inverter supports discrete on/off control. When True, mimirheim treats PV as a binary decision variable: the array either produces the full forecast or is switched off. Mutually exclusive with power_limit. |

## `PvOutputsConfig`

MQTT output topic names for PV array control commands.

All fields are optional. A topic is only published if the corresponding
capability flag is True and the topic is not None.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_limit_kw` | `str | None` | `None` | MQTT topic for the production limit setpoint in kW. Defaults to '{mqtt.topic_prefix}/output/pv/{name}/power_limit_kw' when not set. |
| `zero_export_mode` | `str | None` | `None` | MQTT topic for the zero-export mode boolean command. Defaults to '{mqtt.topic_prefix}/output/pv/{name}/zero_export_mode' when not set. |
| `on_off_mode` | `str | None` | `None` | MQTT topic for the on/off command. Published once per solve cycle. Payload "true" means the inverter should be ON (producing); payload "false" means the inverter should be OFF (curtailed by mimirheim). Only relevant when capabilities.on_off is True. Defaults to '{mqtt.topic_prefix}/output/pv/{name}/on_off_mode' when not set. |
| `is_curtailed` | `str | None` | `None` | MQTT topic for the curtailment status boolean. Published once per solve cycle. Payload "true" means mimirheim is actively limiting PV output below the forecast; "false" means the inverter is free to produce at full capacity. Valid for staged, power_limit, and on_off modes. None for fixed-mode arrays. Defaults to '{mqtt.topic_prefix}/output/pv/{name}/is_curtailed' when not set. |

## `PvConfig`

Configuration for a PV array.

Four control modes are available. See ``PvCapabilitiesConfig`` for the full
description of each mode and their mutual exclusivity rules.

**Fixed** (no capabilities, no ``production_stages``): the per-step forecast
is treated as a constant. No output topics are published.

**Continuous power limit** (``capabilities.power_limit: true``): a continuous
decision variable per step bounded by the forecast. The solver may curtail to
any value in ``[0, forecast_kw]``.

**On/off** (``capabilities.on_off: true``): a binary per step. The array
either produces the full forecast or is switched off. May be combined with
``power_limit``.

**Staged** (``production_stages``): the inverter only accepts discrete power
register values. The solver selects exactly one stage per step. This is the
only mode that is configured here rather than in ``capabilities``, because the
stage values are the configuration — the presence of the list is the declaration
that staged mode is active. Mutually exclusive with ``power_limit`` and ``on_off``.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `max_power_kw` | `float` | *(required)* | Array peak output in kW. |
| `topic_forecast` | `str | None` | `None` | MQTT topic for the per-step PV power forecast in kW. Defaults to '{mqtt.topic_prefix}/input/pv/{name}/forecast' when not set. |
| `production_stages` | `list[float] | None` | `None` | Discrete power levels the inverter accepts, in ascending order, starting with 0.0. When set, the solver selects exactly one stage per step. Mutually exclusive with capabilities.power_limit and capabilities.on_off. |
| `capabilities` | `PvCapabilitiesConfig` | `factory: PvCapabilitiesConfig` | Hardware capability flags. |
| `outputs` | `PvOutputsConfig` | `factory: PvOutputsConfig` | MQTT output topic names for PV control commands. |

## `HybridInverterCapabilitiesConfig`

Hardware capability flags for a hybrid inverter.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `zero_exchange` | `bool` | `False` | Inverter supports a closed-loop zero-exchange firmware mode. When True, the inverter autonomously holds grid exchange near zero using local CT measurements. |

## `HybridInverterOutputsConfig`

MQTT output topic configuration for a hybrid inverter.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `exchange_mode` | `str | None` | `None` | MQTT topic for the closed-loop zero-exchange mode boolean flag. Defaults to '{mqtt.topic_prefix}/output/hybrid/{name}/exchange_mode' when not set. |

## `HybridInverterConfig`

Configuration for a DC-coupled hybrid inverter.

A hybrid inverter integrates a PV MPPT input, a battery DC bus, and an AC
grid connection into a single unit. Use this device class when PV and
battery share a DC bus inside the inverter. Use separate ``PvConfig`` and
``BatteryConfig`` for AC-coupled systems where each device has its own
dedicated inverter.

The key difference from AC-coupled systems is the DC bus power balance:
PV can charge the battery directly without going through AC conversion, and
the inverter applies a single conversion efficiency for both import and
export directions.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `capacity_kwh` | `float` | *(required)* | Usable battery capacity in kWh. |
| `min_soc_kwh` | `float` | `0.0` | Minimum SOC in kWh. |
| `max_charge_kw` | `float` | *(required)* | Maximum DC charge power to battery cells in kW. |
| `max_discharge_kw` | `float` | *(required)* | Maximum DC discharge power from battery cells in kW. |
| `battery_charge_efficiency` | `float` | `0.95` | Efficiency of battery charge process (DC bus to cell storage). |
| `battery_discharge_efficiency` | `float` | `0.95` | Efficiency of battery discharge process (cell to DC bus). |
| `inverter_efficiency` | `float` | `0.97` | AC-to-DC and DC-to-AC inverter conversion efficiency. |
| `max_pv_kw` | `float` | *(required)* | Peak PV power at MPPT input in kW. Used to clip forecasts. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Battery degradation cost per kWh of DC throughput (charge + discharge), in EUR. Applied to the DC-side energy flow, before inverter conversion losses. Set to 0.0 (default) to optimise purely on energy prices. To estimate: divide the battery replacement cost by the expected lifetime DC throughput. Example: a 10 kWh battery costing €3,000 with 3,000 full cycles gives €3,000 / (3,000 × 10 kWh) = €0.10/kWh. |
| `topic_pv_forecast` | `str | None` | `None` | MQTT topic for per-step PV DC power forecast in kW. Defaults to '{mqtt.topic_prefix}/input/hybrid/{name}/pv_forecast' when not set. |
| `inputs` | `BatteryInputsConfig | None` | `factory: BatteryInputsConfig` | MQTT input topic configuration for live battery SOC readings. Defaults to an empty model so topics are derived with percent unit. Set to null to opt out of MQTT inputs entirely. |
| `optimal_lower_soc_kwh` | `float` | `0.0` | Preferred minimum state of charge in kWh. When the SOC falls below this level, the solver accrues a penalty proportional to the deficit. Acts as a soft lower bound: the solver may still dispatch below this level when the price spread justifies it. Must be >= min_soc_kwh and <= capacity_kwh. |
| `soc_low_penalty_eur_per_kwh_h` | `float` | `0.0` | Penalty rate for SOC below optimal_lower_soc_kwh, in EUR per kWh of deficit per hour. Set to 0.0 (default) to disable. |
| `reduce_charge_above_soc_kwh` | `float | None` | `None` | SOC level in kWh above which max charge power begins to decrease linearly to reduce_charge_min_kw at capacity_kwh. Must be strictly between min_soc_kwh and capacity_kwh. Must be set together with reduce_charge_min_kw. |
| `reduce_charge_min_kw` | `float | None` | `None` | Max charge power in kW at full capacity (capacity_kwh). The charge power limit decreases linearly from max_charge_kw at reduce_charge_above_soc_kwh to this value at capacity_kwh. Must be set together with reduce_charge_above_soc_kwh. |
| `reduce_discharge_below_soc_kwh` | `float | None` | `None` | SOC level in kWh below which max discharge power begins to decrease linearly to reduce_discharge_min_kw at min_soc_kwh. Must be strictly between min_soc_kwh and capacity_kwh. Must be set together with reduce_discharge_min_kw. |
| `reduce_discharge_min_kw` | `float | None` | `None` | Max discharge power in kW at minimum SOC (min_soc_kwh). The discharge power limit decreases linearly from max_discharge_kw at reduce_discharge_below_soc_kwh to this value at min_soc_kwh. Must be set together with reduce_discharge_below_soc_kwh. |
| `min_charge_kw` | `float | None` | `None` | Minimum DC charge power in kW when the inverter is actively charging. The inverter either charges at this power or above, or stays idle; intermediate charge powers are excluded from the solution space. Safe to combine with min_discharge_kw: the solver models idle as a distinct state, so setting both floors does not force the battery to cycle. Default None = no floor applied. |
| `min_discharge_kw` | `float | None` | `None` | Minimum DC discharge power in kW when the inverter is actively discharging. The inverter either discharges at this power or above, or stays idle; intermediate discharge powers are excluded from the solution space. Safe to combine with min_charge_kw. Default None = no floor applied. |
| `capabilities` | `HybridInverterCapabilitiesConfig` | `factory: HybridInverterCapabilitiesConfig` | Hardware capability flags. |
| `outputs` | `HybridInverterOutputsConfig` | `factory: HybridInverterOutputsConfig` | MQTT output topic configuration for hybrid inverter control signals. |

## `DeferrableLoadConfig`

Configuration for a deferrable load (e.g. washing machine, dishwasher).

A deferrable load runs through a fixed power profile — an ordered sequence
of per-step power levels — within a window supplied at runtime via MQTT.
The solver chooses the optimal start time within the window to minimise
total cost. The run takes exactly ``len(power_profile)`` consecutive steps.

Using a per-step profile rather than a flat ``power_kw`` allows irregular
consumption patterns to be represented accurately. A washing machine, for
example, draws high power during the heating phase, low power during the
wash cycle, and high power again during the spin cycle.

Once the load physically starts, the external automation publishes the
actual start datetime to ``topic_committed_start_time`` (retained). From that point
mimirheim treats the remaining profile steps as fixed draws — no binary variable
is needed and the window topics are ignored.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_profile` | `list[float]` | *(required)* | Per-step power draw in kW, one entry per step of the run cycle. All values must be positive. The array length defines the run duration. |
| `topic_window_earliest` | `str | None` | `None` | MQTT topic for earliest start datetime. Defaults to '{mqtt.topic_prefix}/input/deferrable/{name}/window_earliest' when not set. |
| `topic_window_latest` | `str | None` | `None` | MQTT topic for latest end datetime. Defaults to '{mqtt.topic_prefix}/input/deferrable/{name}/window_latest' when not set. |
| `topic_committed_start_time` | `str | None` | `None` | Optional MQTT topic for the actual start datetime published by the automation when the load physically begins. Retained. When present and current, mimirheim treats the load as a fixed draw for the remaining profile steps. |
| `topic_recommended_start_time` | `str | None` | `None` | Optional MQTT topic to which mimirheim publishes the solver-recommended start datetime (ISO 8601 UTC, retained) after each solve. The value is the UTC datetime of the first nonzero-setpoint step for this load. Only published when the load is in binary scheduling state (not running/committed). |

## `StaticLoadConfig`

Configuration for a static (inflexible) load.

Static loads represent household consumption that cannot be shifted or
controlled — lighting, fridge, TV, cooking, etc. Their power draw is
provided as a per-step forecast from MQTT. The solver treats these values
as fixed parameters in the power balance.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_forecast` | `str | None` | `None` | MQTT topic for the per-step base load forecast in kW. Defaults to '{mqtt.topic_prefix}/input/baseload/{name}/forecast' when not set. |

## `BuildingThermalInputsConfig`

MQTT input topic configuration for the building thermal model.

Both topics are required when the BTM is active. They provide the initial
condition (current indoor temperature) and the per-step driving parameter
(outdoor temperature forecast) for the building heat balance equation.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_current_indoor_temp_c` | `str | None` | `None` | MQTT topic for current indoor temperature in °C, retained. Defaults to a path derived from mqtt.topic_prefix and device name. |
| `topic_outdoor_temp_forecast_c` | `str | None` | `None` | MQTT topic for per-step outdoor temperature forecast, JSON array of floats, retained. Defaults to a path derived from mqtt.topic_prefix and device name. |

## `BuildingThermalConfig`

Static parameters for the building thermal model.

These parameters describe the thermal behaviour of the building zone being
controlled. They must be calibrated or estimated from the building's
construction, insulation, and historical heating data.

The building is modelled as a single lumped thermal mass (a single-node
model). This is a first-order approximation suitable for well-mixed spaces
such as open-plan living areas or underfloor-heated buildings where the
temperature is reasonably uniform.

The dynamics equation for each 15-minute step t is:

    T_indoor[t] = alpha * T_prev
                + (dt / C) * P_heat[t]
                + beta_outdoor * T_outdoor[t]

where:
    alpha        = 1 - dt * L / C
    beta_outdoor = dt * L / C
    T_prev       = current_indoor_temp_c for t=0; T_indoor[t-1] for t>0
    P_heat[t]    = thermal power the HP delivers at step t (kW)

All terms are linear in the solver variables.

``alpha`` is the share of the indoor-to-outdoor temperature difference the
building still holds after one step, so it must lie strictly between 0 and
1. That makes ``thermal_capacity_kwh_per_k`` and ``heat_loss_coeff_kw_per_k``
jointly constrained rather than independent, and the pair is checked by
``_validate_thermal_stability``.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `thermal_capacity_kwh_per_k` | `float` | *(required)* | Building thermal mass in kWh/K. |
| `heat_loss_coeff_kw_per_k` | `float` | *(required)* | Building heat loss coefficient in kW/K. |
| `comfort_min_c` | `float` | `19.0` | Minimum acceptable indoor temperature in °C. |
| `comfort_max_c` | `float` | `24.0` | Maximum acceptable indoor temperature in °C. |
| `inputs` | `BuildingThermalInputsConfig | None` | `factory: BuildingThermalInputsConfig` | MQTT input topics. Defaults to an empty model so topics are derived. Set to null to opt out of MQTT inputs entirely. |

## `ThermalBoilerInputsConfig`

MQTT input topic configuration for a thermal boiler device.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_current_temp` | `str | None` | `None` | MQTT topic publishing the current water temperature in °C, retained. Defaults to '{mqtt.topic_prefix}/input/thermal_boiler/{name}/temp_c' when not set. |

## `ThermalBoilerConfig`

Configuration for a thermal boiler: electric immersion heater or heat pump DHW.

A resistive immersion heater and a heat pump DHW boiler share the same MILP
model. The only difference is the coefficient on the electrical input: for a
resistive element ``cop=1.0`` (1 kWh electric = 1 kWh thermal); for a heat pump
``cop >= 2.0`` (1 kWh electric produces 2+ kWh of heat). Use ``min_run_steps``
to prevent heat pump compressor short-cycling; set it to 0 for resistive elements.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `volume_liters` | `float` | *(required)* | Water volume of the tank in litres. |
| `elec_power_kw` | `float` | *(required)* | Rated electrical power of the heating element in kW. |
| `cop` | `float` | `1.0` | Coefficient of performance. 1.0 = resistive; 2+ = heat pump. |
| `setpoint_c` | `float` | *(required)* | Target hot water temperature in °C. |
| `min_temp_c` | `float` | `40.0` | Minimum allowable water temperature in °C. |
| `cooling_rate_k_per_hour` | `float` | *(required)* | Tank temperature decay rate in K/hour when the heater is off. |
| `min_run_steps` | `int` | `0` | Minimum consecutive active steps once started. 0 = free cycling. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Cycling cost per kWh of electrical consumption, in EUR. Adds a small penalty to each kWh consumed, discouraging unnecessary cycling beyond what the minimum run constraint already enforces. Meaningful only for heat pump compressors where short-cycling causes wear; set to 0.0 (default) for resistive immersion elements. |
| `inputs` | `ThermalBoilerInputsConfig | None` | `factory: ThermalBoilerInputsConfig` | MQTT input topic configuration for live water temperature readings. Defaults to an empty model so topics are derived. Set to null to opt out of MQTT temperature input entirely. |

## `HeatStoreBoostConfig`

Boost hardware of a heat store: the element or heat pump mode mimirheim may request.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `power_kw` | `float` | *(required)* | Electrical power of the boost in kW. |
| `max_temp_c` | `float` | *(required)* | Boost maximum temperature in °C. |
| `cop` | `float` | `1.0` | Coefficient of performance of the boost. 1.0 = resistive; above 1 = heat pump. |
| `on_threshold_pct` | `float` | `50.0` | Planned boost power, in percent of power_kw, at or above which the on/off flag is true. Must be greater than 0 and at most 100. |

## `HeatStoreInputsConfig`

MQTT input topic configuration for a heat store device.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_current_temp` | `str | None` | `None` | MQTT topic publishing the current store temperature in °C, retained. Defaults to '{mqtt.topic_prefix}/input/heat_store/{name}/temp_c' when not set. |

## `HeatStoreOutputsConfig`

MQTT output topic configuration for a heat store device.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `on_off` | `str | None` | `None` | MQTT topic for the boost on/off boolean flag, retained. Defaults to '{mqtt.topic_prefix}/output/heat_store/{name}/on' when not set. |

## `HeatStoreConfig`

Configuration for a heat store: a water store that mimirheim can only boost.

A heat store (DHW tank, pool, hot tub) keeps its own normal program, which
heats it to the normal setpoint without mimirheim. Mimirheim plans only the
boost: extra heating on top of the normal program, up to
``boost.max_temp_c``, when electricity is cheap. Unlike
``ThermalBoilerConfig``, which replaces the heating program, a heat store
never takes it over.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `volume_liters` | `float` | *(required)* | Water volume of the store in litres. |
| `normal_cop` | `float` | *(required)* | Coefficient of performance of the normal program. |
| `normal_setpoint_c` | `float` | *(required)* | Temperature in °C to which the normal program heats the store. |
| `ambient_c` | `float` | *(required)* | Temperature around the store in °C. |
| `drift_k_per_hour` | `float` | *(required)* | Idle cooldown in K/hour at the normal setpoint, standby loss only (no draws). |
| `boost` | `HeatStoreBoostConfig` | *(required)* | Boost hardware parameters. |
| `inputs` | `HeatStoreInputsConfig` | `factory: HeatStoreInputsConfig` | MQTT input topic configuration for the live store temperature. Required: the solve waits for the first temperature message. |
| `outputs` | `HeatStoreOutputsConfig` | `factory: HeatStoreOutputsConfig` | MQTT output topic configuration for the boost on/off flag. |

## `HeatingStage`

A single operating point on a heat pump's electrical-to-thermal power curve.

Used in the SOS2 power-stage model for space heating heat pumps. Each stage
corresponds to a compressor operating mode (off, minimum, half, or full power).

The first stage in any list of HeatingStage objects must have ``elec_kw=0.0``
and ``cop=0.0``. This zero-power sentinel allows the SOS2 weight variables to
represent the heat pump being completely off — without it, the convex combination
constraint would force some power flow at every step.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `elec_kw` | `float` | *(required)* | Electrical power at this stage in kW. |
| `cop` | `float` | *(required)* | COP at this stage. |

## `SpaceHeatingInputsConfig`

MQTT input topic configuration for a space heating heat pump.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_heat_needed_kwh` | `str | None` | `None` | MQTT topic publishing remaining heat needed this horizon in kWh, retained. Defaults to a path derived from mqtt.topic_prefix and device name. |
| `topic_heat_produced_today_kwh` | `str | None` | `None` | Optional informational topic for accumulated heat produced today in kWh. |

## `SpaceHeatingConfig`

Configuration for a space heating heat pump.

Two control modes are supported. Exactly one must be configured:

**On/off mode**: Provide ``elec_power_kw`` and ``cop``. The solver uses a
single binary variable per step — the HP either runs at full rated power
or is completely off. Suitable for fixed-speed compressors.

**Power-stage (SOS2) mode**: Provide ``stages`` — a list of ``HeatingStage``
objects. Stage 0 must be the zero-power off sentinel. The solver uses SOS2
weight variables per step to model partial-load operation between any two
adjacent operating points. Suitable for inverter-driven (variable-speed)
compressors.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `elec_power_kw` | `float | None` | `None` | Rated electrical power for on/off mode in kW. |
| `cop` | `float | None` | `None` | COP for on/off mode. |
| `stages` | `list[HeatingStage] | None` | `None` | Operating points for SOS2 power-stage mode. |
| `min_run_steps` | `int` | `4` | Minimum consecutive active steps once started. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Cycling cost per kWh of electrical consumption, in EUR. Adds a small penalty to each kWh consumed, discouraging unnecessary cycling beyond what the minimum run constraint already enforces. Set to 0.0 (default) for minimal cycling cost modelling. |
| `inputs` | `SpaceHeatingInputsConfig | None` | `factory: SpaceHeatingInputsConfig` | MQTT input topic configuration. Defaults to an empty model so topics are derived. Set to null to opt out of MQTT inputs entirely. |
| `building_thermal` | `BuildingThermalConfig | None` | `None` | Optional building thermal model. When set, the solver tracks indoor temperature as a per-step state variable and enforces a comfort band instead of the degree-days total-heat lower bound. |

## `CombiHeatPumpInputsConfig`

MQTT input topics for live combined DHW and space heating heat pump state.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `topic_current_temp` | `str | None` | `None` | MQTT topic for DHW water temperature in °C, retained. Defaults to a path derived from mqtt.topic_prefix and device name. |
| `topic_heat_needed_kwh` | `str | None` | `None` | MQTT topic for space heating demand in kWh this horizon, retained. Defaults to a path derived from mqtt.topic_prefix and device name. |

## `CombiHeatPumpConfig`

Configuration for a combined DHW and space heating heat pump.

A combi heat pump has a single compressor that can operate in two mutually
exclusive modes each time step: DHW mode heats the hot water storage tank;
SH mode delivers heat to the space heating circuit (e.g. underfloor heating
or radiators). The device cannot run in both modes simultaneously.

DHW mode typically has a lower COP than SH mode because heating water to a
high setpoint (55 °C or above) requires a larger temperature lift than
heating a low-temperature floor circuit (35 °C). The separate ``cop_dhw``
and ``cop_sh`` parameters capture this asymmetry and influence which mode
the solver prefers at each price step.

The tank model (temperature dynamics, hard bounds) is identical to
``ThermalBoilerDevice``. The space heating model (degree-days demand,
minimum run) is identical to ``SpaceHeatingDevice`` in on/off mode. The
unique constraint in this device is the mutual exclusion between the two
modes.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `elec_power_kw` | `float` | *(required)* | Rated electrical power in kW. |
| `cop_dhw` | `float` | *(required)* | COP in DHW mode. |
| `cop_sh` | `float` | *(required)* | COP in space heating mode. |
| `volume_liters` | `float` | *(required)* | DHW tank volume in litres. |
| `setpoint_c` | `float` | *(required)* | DHW target temperature in °C. |
| `min_temp_c` | `float` | `40.0` | DHW minimum temperature in °C. |
| `cooling_rate_k_per_hour` | `float` | *(required)* | Tank cooling rate in K/h. |
| `min_run_steps` | `int` | `4` | Minimum consecutive active steps. |
| `wear_cost_eur_per_kwh` | `float` | `0.0` | Cycling cost per kWh of electrical consumption, in EUR. Adds a small penalty to each kWh consumed, discouraging unnecessary cycling beyond what the minimum run constraint already enforces. Set to 0.0 (default) for minimal cycling cost modelling. |
| `inputs` | `CombiHeatPumpInputsConfig | None` | `factory: CombiHeatPumpInputsConfig` | MQTT input topic configuration. Defaults to an empty model so topics are derived. Set to null to opt out of MQTT inputs entirely. |
| `building_thermal` | `BuildingThermalConfig | None` | `None` | Optional building thermal model for the SH mode. When set, the solver tracks indoor temperature as a per-step state variable and enforces a comfort band instead of the degree-days total-heat lower bound for SH. DHW mode is unaffected. |

## `MimirheimConfig`

Root configuration model for mimirheim.

All named device sections (batteries, pv_arrays, ev_chargers,
deferrable_loads, static_loads) are keyed by a user-chosen device name.
That name becomes the key in MQTT output payloads and must be unique
across all device sections — enforced by the device_names_unique validator.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `batteries` | `dict[str, BatteryConfig]` | `factory: dict` |  |
| `pv_arrays` | `dict[str, PvConfig]` | `factory: dict` |  |
| `ev_chargers` | `dict[str, EvConfig]` | `factory: dict` |  |
| `deferrable_loads` | `dict[str, DeferrableLoadConfig]` | `factory: dict` |  |
| `static_loads` | `dict[str, StaticLoadConfig]` | `factory: dict` |  |
| `hybrid_inverters` | `dict[str, HybridInverterConfig]` | `factory: dict` |  |
| `thermal_boilers` | `dict[str, ThermalBoilerConfig]` | `factory: dict` |  |
| `heat_stores` | `dict[str, HeatStoreConfig]` | `factory: dict` |  |
| `space_heating_hps` | `dict[str, SpaceHeatingConfig]` | `factory: dict` |  |
| `combi_heat_pumps` | `dict[str, CombiHeatPumpConfig]` | `factory: dict` |  |
| `grid` | `GridConfig` | *(required)* |  |
| `objectives` | `ObjectivesConfig` | `factory: ObjectivesConfig` |  |
| `constraints` | `ConstraintsConfig` | `factory: ConstraintsConfig` |  |
| `solver` | `SolverConfig` | `factory: SolverConfig` |  |
| `readiness` | `ReadinessConfig` | `factory: ReadinessConfig` |  |
| `mqtt` | `MqttConfig` | *(required)* |  |
| `outputs` | `OutputsConfig` | `factory: OutputsConfig` |  |
| `inputs` | `InputsConfig` | `factory: InputsConfig` |  |
| `homeassistant` | `HomeAssistantConfig` | `factory: HomeAssistantConfig` |  |
| `debug` | `DebugConfig` | `factory: DebugConfig` |  |
| `control` | `ControlConfig` | `factory: ControlConfig` |  |
| `reporting` | `ReportingConfig` | `factory: ReportingConfig` |  |
