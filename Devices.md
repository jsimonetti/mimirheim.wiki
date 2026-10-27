# Device Reference

This page describes every device type mimirheim can optimise, its configuration section, the inputs it needs, and the outputs it produces. For the full list of config fields and their types, see [Config-Mimirheim](Config-Mimirheim).

---

## Device overview

| Device type | Config section | Maturity | Notes |
|-------------|---------------|----------|-------|
| Battery | `batteries` | Stable | Supports piecewise efficiency, zero-export mode, staged power |
| PV array | `pv_arrays` | Stable | Supports power limit, zero-export mode, on/off control |
| Static load | `static_loads` | Stable | Forecast-only, no actuator output |
| Deferrable load | `deferrable_loads` | Stable | Binary start scheduling; respects committed start |
| EV charger | `ev_chargers` | Stable | Supports V2H discharge, departure targets, zero-export mode |
| Hybrid inverter | `hybrid_inverters` | Stable | Combined battery+PV device; single SOC, single PV forecast |
| Thermal boiler | `thermal_boilers` | Stable | On/off element; SOC-style tank model |
| Space heating HP | `space_heating_hps` | Beta | On/off or SOS2 modulation; optional BTM |
| Combi heat pump | `combi_heat_pumps` | Beta | DHW + space heating; optional BTM |

---

## Battery — `batteries`

### What it does

The battery stores electrical energy and releases it at a different time to exploit price differences. mimirheim schedules charge and discharge power per 15-minute step to maximise revenue after deducting battery wear.

**Piecewise efficiency** — a single efficiency coefficient cannot accurately model a real battery across its full power range. mimirheim uses ordered *segments*: each segment specifies a power cap and an efficiency fraction. Declare multiple segments to model declining efficiency at high power levels.

**Staged power** — some hybrid inverters only accept discrete charge power values (e.g. 0, 500, 1000 W). When `capabilities.staged_power: true`, mimirheim selects from the discrete levels defined by segment boundaries. This requires integer variables in the solver.

**Zero-export mode** — when `capabilities.zero_export_mode: true`, mimirheim publishes a boolean flag once per solve cycle. The hardware enforces zero export in real time using CT clamp measurements. mimirheim schedules assuming zero export; the hardware handles the physical enforcement.

### Configuration excerpt

```yaml
batteries:
  home_battery:
    capacity_kwh: 10.0
    min_soc_kwh: 1.0
    charge_segments:
      - power_max_kw: 5.0
        efficiency: 0.96
    discharge_segments:
      - power_max_kw: 5.0
        efficiency: 0.96
    wear_cost_eur_per_kwh: 0.005
    inputs:
      soc:
        unit: kwh
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/battery/{name}/soc` | Plain float (kWh or %) | Yes |

### Outputs

| MQTT topic | Payload | Condition |
|------------|---------|-----------|
| `{prefix}/device/{name}/setpoint` | `{"kw": -2.4, "type": "battery"}` | Always |
| `{prefix}/output/battery/{name}/exchange_mode` | `"charge"` / `"discharge"` / `"idle"` | Always |
| `{prefix}/output/battery/{name}/zero_export_mode` | `"true"` / `"false"` | `capabilities.zero_export_mode: true` |

---

## PV array — `pv_arrays`

### What it does

A PV array contributes generation to the power balance. Without any capability flags, the solver treats PV as a fixed contribution per step (equal to the forecast). Optional capabilities allow mimirheim to curtail or disable generation.

**Power limit** — when `capabilities.power_limit: true`, mimirheim adds a continuous variable capping the inverter output. This allows the solver to curtail generation below the forecast to, for example, avoid saturating a battery that cannot export.

**On/off mode** — when `capabilities.on_off: true`, mimirheim treats PV as binary per step: either full forecast output or zero. Mutually exclusive with `power_limit`.

**Zero-export mode** — when `capabilities.zero_export_mode: true`, mimirheim publishes a boolean to a dedicated topic. The inverter enforces zero export autonomously using local CT measurements. This is independent of the power limit capability.

### Configuration excerpt

```yaml
pv_arrays:
  roof_pv:
    max_power_kw: 8.0
    capabilities:
      power_limit: true
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/pv/{name}/forecast` | `[{"ts", "kw", "confidence"}]` | Yes |

### Outputs

| MQTT topic | Payload | Condition |
|------------|---------|-----------|
| `{prefix}/device/{name}/setpoint` | `{"kw": 4.1, "type": "pv"}` | Always |
| `{prefix}/output/pv/{name}/power_limit_kw` | Plain float | `capabilities.power_limit: true` |
| `{prefix}/output/pv/{name}/zero_export_mode` | `"true"` / `"false"` | `capabilities.zero_export_mode: true` |
| `{prefix}/output/pv/{name}/on_off_mode` | `"true"` / `"false"` | `capabilities.on_off: true` |

---

## Static load — `static_loads`

### What it does

A static load (base load) represents a consumer whose demand is forecast but not controllable. It enters the power balance as a fixed draw. mimirheim does not publish any setpoint for it — the entry only exists to provide accurate power balance accounting.

A static load forecast is required. If a base load is not forecast, mimirheim cannot accurately calculate the net import/export position.

### Configuration excerpt

```yaml
static_loads:
  base_load: {}
```

The empty map `{}` causes all config fields to take their defaults. The only required field is the derived forecast topic — no additional configuration is needed for a minimal static load.

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/baseload/{name}/forecast` | `[{"ts", "kw"}]` | Yes |

---

## Deferrable load — `deferrable_loads`

### What it does

A deferrable load (dishwasher, washing machine, EV smart charge session, etc.) must run once within a given time window. The solver determines the cheapest start time and publishes a recommended start. The load is modelled as a binary integer variable: start at step `s` or not. Once started, the full power profile runs to completion.

**Power profile** defines the shape of the load across its run duration. A 4-step profile (1 hour) with varying values models a realistic wash cycle:

```yaml
power_profile: [2.0, 0.8, 0.8, 2.5]
```

**Committed start** — when an HA automation publishes the actual start time to the `committed_start` topic, the load transitions from *optimisation variable* to *fixed draw*. mimirheim then accounts for its remaining steps as a known consumption rather than re-scheduling it. This prevents the solver from treating a running load as if it had not started.

### Configuration excerpt

```yaml
deferrable_loads:
  washing_machine:
    power_profile: [2.0, 0.8, 0.8, 2.5]
    # All topic fields default to derived values
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/deferrable/{name}/window_earliest` | ISO 8601 UTC string | Yes (to schedule) |
| `{prefix}/input/deferrable/{name}/window_latest` | ISO 8601 UTC string | Yes (to schedule) |
| `{prefix}/input/deferrable/{name}/committed_start` | ISO 8601 UTC string | No |

If either window topic is absent, the load is excluded from the solve.

### Outputs

| MQTT topic | Payload | Condition |
|------------|---------|-----------|
| `{prefix}/output/deferrable/{name}/recommended_start` | ISO 8601 UTC string | Window active, not yet started |

---

## EV charger — `ev_chargers`

### What it does

An EV charger behaves like a battery with an optional departure constraint. The solver charges the vehicle battery within the available window. If a departure target is provided at runtime, reaching `target_soc_kwh` by `window_latest` becomes a hard constraint.

**V2H discharge** — if `discharge_segments` is non-empty, the EV can discharge back into the home (vehicle-to-home). The solver may draw from the vehicle battery at high prices. V2H is only active when the vehicle is plugged in.

**Zero-export mode** — same semantics as battery zero-export mode. The charger handles enforcement locally.

When the plug state topic is absent or the vehicle is reported as unplugged, the EV device is excluded from the solve and the setpoint is published as `0 kW`.

### Configuration excerpt

```yaml
ev_chargers:
  car:
    capacity_kwh: 60.0
    min_soc_kwh: 10.0
    charge_segments:
      - power_max_kw: 11.0
        efficiency: 0.92
    discharge_segments: []   # empty = no V2H
    wear_cost_eur_per_kwh: 0.01
    inputs:
      soc:
        unit: kwh
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/ev/{name}/soc` | Float or JSON with `target_soc_kwh`, `window_latest` | Yes |
| `{prefix}/input/ev/{name}/plugged_in` | Boolean-like string | Yes |

### Outputs

| MQTT topic | Payload | Condition |
|------------|---------|-----------|
| `{prefix}/device/{name}/setpoint` | `{"kw": -7.0, "type": "ev"}` | Always |
| `{prefix}/output/ev/{name}/exchange_mode` | `"charge"` / `"discharge"` / `"idle"` | Always |
| `{prefix}/output/ev/{name}/zero_export_mode` | `"true"` / `"false"` | `capabilities.zero_export_mode: true` |

---

## Hybrid inverter — `hybrid_inverters`

### What it does

A hybrid inverter is a single physical unit that combines a battery, a PV input, and a grid connection. It is modelled as a combined device with its own SOC and its own PV forecast, rather than as separate battery + PV devices.

Use `hybrid_inverters` when the battery and PV share a single inverter and you receive a combined power flow from the inverter (not separate battery and PV measurements). If you have separate battery and PV devices, configure them under `batteries` and `pv_arrays` instead.

### Configuration excerpt

```yaml
hybrid_inverters:
  hybrid:
    capacity_kwh: 10.0
    min_soc_kwh: 1.0
    charge_segments:
      - power_max_kw: 5.0
        efficiency: 0.95
    discharge_segments:
      - power_max_kw: 5.0
        efficiency: 0.95
    wear_cost_eur_per_kwh: 0.005
    max_pv_kw: 6.0
    inputs:
      soc:
        unit: kwh
```

---

## Thermal boiler — `thermal_boilers`

### What it does

An electric thermal boiler (immersion heater, heat pump water heater) is modelled as a tank whose temperature the solver tracks step by step. The solver switches the heater on or off each step to keep the tank temperature within `[min_temp_c, setpoint_c]` while minimising electricity cost.

The tank model accounts for:

- Heat input while on: `elec_power_kw × cop`
- A constant temperature drop of `cooling_rate_k_per_hour`, covering both standby losses and expected hot water draws

When `min_run_steps > 0`, the element must remain on for at least that many consecutive steps once switched on. This reflects real boiler behaviour where short bursts waste energy on standby losses.

### Configuration excerpt

```yaml
thermal_boilers:
  hot_water:
    volume_liters: 200.0
    elec_power_kw: 2.4
    cop: 1.0
    setpoint_c: 65.0
    min_temp_c: 55.0
    cooling_rate_k_per_hour: 1.5
    min_run_steps: 2
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/thermal_boiler/{name}/temp_c` | Plain float (°C) | Yes |

---

## Space heating heat pump — `space_heating_hps`

### What it does

A space heating heat pump warms a building or zone. Two dispatch modes are available:

**on/off mode** (set `elec_power_kw` and `cop`) — the HP is either running at full `elec_power_kw` or off. The solver uses binary variables per step. `min_run_steps` prevents short cycling.

**Power-stage (SOS2) mode** (set `stages`) — the HP modulates along a piecewise linear curve through the configured operating points, each with `elec_kw` and `cop`. The first stage must be the off point (`elec_kw: 0.0`, `cop: 0.0`). The solver uses special ordered set variables to select a point between two adjacent stages. Use this when the HP has an inverter compressor. `min_run_steps` applies in this mode too.

### Demand model: degree-days vs BTM

Without `building_thermal`, the solver receives a single scalar `heat_needed_kwh` per horizon and ensures the HP produces at least that much total heat across all steps. This is a simple demand-matching model — it does not know when the building is warm or cold.

With `building_thermal` enabled, the solver uses a first-order building thermal model (BTM). The BTM tracks indoor temperature step by step using:

```
T_indoor[t+1] = T_indoor[t]
              + Δt × (HP_output[t] − heat_loss_coeff × (T_indoor[t] − T_outdoor[t]))
                    / thermal_capacity
```

The solver must keep `T_indoor` within `[comfort_min_c, comfort_max_c]` at every step. This formulation allows the solver to pre-heat before peak prices and coast during expensive periods — a much more realistic representation than a single demand scalar.

### Configuration excerpt

```yaml
space_heating_hps:
  heating:
    stages:
      - {elec_kw: 0.0, cop: 0.0}   # off
      - {elec_kw: 1.8, cop: 4.0}   # minimum modulation
      - {elec_kw: 6.0, cop: 3.5}   # full power
    building_thermal:
      thermal_capacity_kwh_per_k: 50.0
      heat_loss_coeff_kw_per_k: 0.8
      comfort_min_c: 20.0
      comfort_max_c: 23.0
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/space_heating/{name}/heat_needed_kwh` | Plain float | Only without `building_thermal` |
| `{prefix}/input/space_heating/{name}/btm/indoor_temp_c` | Float or `{"temp_c": float}` | Only with `building_thermal` |
| `{prefix}/input/space_heating/{name}/btm/outdoor_forecast_c` | JSON float array | Only with `building_thermal` |

---

## Combi heat pump — `combi_heat_pumps`

### What it does

A combi heat pump produces both domestic hot water (DHW) and space heating (SH) from a single unit. Because DHW and SH are mutually exclusive operating modes, the solver uses binary variables to ensure the pump is in at most one mode per step.

The DHW side models a storage tank with the same thermodynamic model as `thermal_boilers`. The SH side supports the optional BTM model from `space_heating_hps`.

DHW is typically treated as a higher priority than SH: the solver must keep the tank between `min_temp_c` and `setpoint_c`. `min_run_steps` applies across both modes combined.

### Configuration excerpt

```yaml
combi_heat_pumps:
  combi:
    volume_liters: 180.0
    setpoint_c: 60.0
    min_temp_c: 52.0
    cooling_rate_k_per_hour: 1.5
    elec_power_kw: 4.0
    cop_dhw: 2.8
    cop_sh: 3.2
    min_run_steps: 1
```

### Inputs

| MQTT topic | Payload | Required |
|------------|---------|----------|
| `{prefix}/input/combi_hp/{name}/temp_c` | Plain float (°C) | Yes |
| `{prefix}/input/combi_hp/{name}/sh_heat_needed_kwh` | Plain float | Only without `building_thermal` |
| `{prefix}/input/combi_hp/{name}/btm/indoor_temp_c` | Float or `{"temp_c": float}` | Only with `building_thermal` |
| `{prefix}/input/combi_hp/{name}/btm/outdoor_forecast_c` | JSON float array | Only with `building_thermal` |
