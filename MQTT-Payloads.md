# MQTT Payload Formats

This page documents the exact JSON payload structure for every MQTT topic mimirheim reads and writes. For the list of topic paths, see [MQTT-Topics](MQTT-Topics). For configuration, see [Configuration](Configuration).

All output topics are published with `retain=True` unless noted.

---

## Input payloads (mimirheim subscribes)

### Prices — `{prefix}/input/prices`

A JSON array of timestamped price steps, published retained. At least one step covering the current time is required.

```json
[
  {
    "ts": "2026-03-30T13:00:00+00:00",
    "import_eur_per_kwh": 0.22,
    "export_eur_per_kwh": 0.18,
    "confidence": 1.0
  },
  {
    "ts": "2026-03-30T14:00:00+00:00",
    "import_eur_per_kwh": 0.21,
    "export_eur_per_kwh": 0.17
  }
]
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ts` | ISO 8601 UTC string | Yes | Start of this price period. |
| `import_eur_per_kwh` | float | Yes | Grid import price in EUR/kWh. |
| `export_eur_per_kwh` | float | Yes | Grid export price in EUR/kWh. |
| `confidence` | float 0–1 | No | Forecast certainty. Defaults to `1.0`. Scales the price signal in the objective — lower confidence makes the solver more conservative but does not affect physical constraints. |

Steps can be at any resolution (typically hourly from day-ahead markets). mimirheim resamples to the 15-minute solver grid using a step function: the price for a given `ts` applies until the next timestamp in the array.

---

### PV forecast — `{prefix}/input/pv/{name}/forecast`

A JSON array of timestamped power values, published retained. Required for each configured `pv_arrays` entry.

```json
[
  {"ts": "2026-03-30T13:00:00+00:00", "kw": 0.0, "confidence": 1.0},
  {"ts": "2026-03-30T14:00:00+00:00", "kw": 2.4, "confidence": 0.9},
  {"ts": "2026-03-30T15:00:00+00:00", "kw": 4.1, "confidence": 0.85}
]
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ts` | ISO 8601 UTC string | Yes | Start of this forecast step. |
| `kw` | float ≥ 0 | Yes | Forecast output power in kilowatts. |
| `confidence` | float 0–1 | No | Defaults to `1.0`. |

mimirheim resamples to the 15-minute solver grid using a **step (hold-previous) function**: `kw` is the average power over the interval starting at `ts`, so every 15-minute slot inside that interval takes the same value.

---

### Static load forecast — `{prefix}/input/baseload/{name}/forecast`

Same format as the PV forecast. Required for each configured `static_loads` entry.

```json
[
  {"ts": "2026-03-30T13:00:00+00:00", "kw": 0.45},
  {"ts": "2026-03-30T14:00:00+00:00", "kw": 0.42}
]
```

`confidence` is optional and rarely used for load forecasts — it defaults to `1.0`.

---

### Trigger — `{prefix}/input/trigger`

**Not retained.** Any payload (including an empty string) causes mimirheim to attempt a solve. Publish this topic only after all forecast and sensor data have been refreshed for the current cycle.

```
(empty payload)
```

> **Important:** Do not publish the trigger with `retain=True`. A retained trigger would re-fire on every broker reconnect and drive a solve loop on stale data.

---

### Battery SOC — `{prefix}/input/battery/{name}/soc`

A plain numeric string. Published retained.

```
5.2
```

Unit is determined by `batteries.{name}.inputs.soc.unit` in config:

| Unit config | Expected value | Example |
|-------------|---------------|---------|
| `kwh` | State of charge in kWh | `5.2` |
| `percent` | State of charge 0–100 | `38.5` |

mimirheim converts percentages using `capacity_kwh` from config.

---

### EV state — `{prefix}/input/ev/{name}/soc`

Published retained. Two formats are accepted:

**Plain SOC** (minimal):
```
20.0
```

**JSON with departure target** (when a trip is planned):
```json
{
  "soc_kwh": 20.0,
  "target_soc_kwh": 60.0,
  "window_latest": "2026-03-30T17:00:00+00:00"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `soc_kwh` (or plain value) | float ≥ 0 | Yes | Current EV battery SOC. Use `unit: percent` in config to publish a percentage. |
| `target_soc_kwh` | float ≥ 0 | No | Required SOC at departure. When present, becomes a hard constraint on the EV schedule. |
| `window_latest` | ISO 8601 UTC string | No | Departure deadline. The solver must reach `target_soc_kwh` by this time. |

### EV plug state — `{prefix}/input/ev/{name}/plugged_in`

Published retained. Boolean-like string — any of these values is accepted:

```
true   false   on   off   1   0
```

When the value is falsy, the EV device is excluded from the current solve entirely.

---

### Hybrid inverter SOC — `{prefix}/input/hybrid/{name}/soc`

Same format as battery SOC. Plain numeric string, unit per config.

---

### Hybrid inverter PV forecast — `{prefix}/input/hybrid/{name}/pv_forecast`

Same format as PV forecast (`[{"ts", "kw", "confidence"}]`).

---

### Strategy — `{prefix}/input/strategy`

Published retained. Optional — defaults to `minimize_cost` when absent. Two formats are accepted:

**Plain text** (for `mosquitto_pub` or automations):
```
minimize_cost
```

**JSON object** (published by the HA MQTT select entity via autodiscovery):
```json
{"strategy": "minimize_cost"}
```

Valid values: `minimize_cost`, `minimize_consumption`, `balanced`.

---

### Deferrable load window — `{prefix}/input/deferrable/{name}/window_earliest` and `window_latest`

Published retained. Plain ISO 8601 datetime string. Timezone offset is optional — a string without an offset is interpreted as UTC.

```
2026-03-30T15:00:00Z
```

Both `window_earliest` and `window_latest` must be present for the deferrable load to enter binary scheduling. If either is absent, the load is excluded from the current solve.

---

### Deferrable committed start — `{prefix}/input/deferrable/{name}/committed_start`

Published retained **by the HA automation** when the device physically starts — not by mimirheim. Same ISO 8601 format.

```
2026-03-30T15:00:00Z
```

When present and the start time is within the current solve window, mimirheim treats the load as a **fixed power draw** for its remaining steps rather than an optimisation variable. This prevents the load from disappearing from the power balance mid-run.

---

### Thermal boiler temperature — `{prefix}/input/thermal_boiler/{name}/temp_c`

Published retained. Plain numeric string in degrees Celsius.

```
58.3
```

---

### Space heating demand — `{prefix}/input/space_heating/{name}/heat_needed_kwh`

Published retained. Plain numeric string — total heat energy demand for the horizon in kWh. Not required when `building_thermal` is configured (the BTM model tracks indoor temperature directly).

```
12.4
```

---

### BTM indoor temperature — `{prefix}/input/space_heating/{name}/btm/indoor_temp_c`

Published retained. Either a plain float or a JSON object:

```
20.5
```
```json
{"temp_c": 20.5}
```

---

### BTM outdoor temperature forecast — `{prefix}/input/space_heating/{name}/btm/outdoor_forecast_c`

Published retained. JSON array of outdoor temperature values in °C, one value per 15-minute step starting from the current solve time. Must cover at least the active horizon length.

```json
[5.2, 5.0, 4.8, 4.7, 4.5, 4.3, 4.1, 4.0]
```

---

## Output payloads (mimirheim publishes)

### Schedule — `{prefix}/strategy/schedule`

Published retained after every successful solve. Contains the complete dispatch schedule for all configured time steps.

```json
{
  "strategy": "minimize_cost",
  "objective_value": 1.24,
  "solve_status": "optimal",
  "schedule": [
    {
      "t": 0,
      "grid_import_kw": 0.0,
      "grid_export_kw": 0.0,
      "devices": {
        "home_battery": {"kw": -2.4, "type": "battery"},
        "roof_pv":      {"kw":  3.1, "type": "pv"},
        "base_load":    {"kw":  0.42, "type": "static_load"}
      }
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `strategy` | Active strategy name. |
| `objective_value` | Solver objective value (EUR saved/earned). |
| `solve_status` | `"optimal"`, `"feasible"` (time-limited), or `"infeasible"`. |
| `schedule[].t` | Step index (0 = current 15-minute period). |
| `schedule[].grid_import_kw` | Grid import power at this step. |
| `schedule[].grid_export_kw` | Grid export power at this step. |
| `schedule[].devices` | Per-device power at this step. |

**Device `kw` sign convention:** positive = producing / discharging, negative = consuming / charging.

When `solve_status` is `"infeasible"`, the schedule array is empty and the previous retained schedule on the broker remains unchanged.

---

### Current step summary — `{prefix}/strategy/current`

Published retained alongside the schedule. Intended for HA automations that only need the current step without parsing the full schedule.

```json
{
  "t": 0,
  "grid_import_kw": 0.0,
  "grid_export_kw": 0.0,
  "strategy": "minimize_cost",
  "solve_status": "optimal"
}
```

---

### Per-device setpoint — `{prefix}/device/{name}/setpoint`

Published retained for each device, representing the optimal power at `t=0`.

```json
{"kw": -2.4, "type": "battery"}
```

HA automations can subscribe to `mimir/device/home_battery/setpoint` directly rather than parsing the full schedule.

---

### Deferrable recommended start — `{prefix}/output/deferrable/{name}/recommended_start`

Published retained after each solve where the load is in binary scheduling state (window active, not yet physically started). Plain ISO 8601 UTC datetime string — the solver-optimal start time.

```
2026-03-30T15:00:00Z
```

---

### Solve status — `{prefix}/status/last_solve`

Published retained after every solve attempt, including failures. Allows monitoring tools to detect problems without reading logs.

**On success:**
```json
{
  "status": "ok",
  "solve_status": "optimal",
  "generated_at": "2026-03-30T14:15:00+00:00"
}
```

**On failure:**
```json
{
  "status": "error",
  "detail": "Solve returned infeasible — check device configuration.",
  "generated_at": "2026-03-30T14:15:00+00:00"
}
```

---

### Availability — `{prefix}/status/availability`

Published retained. `"online"` on broker connect (birth message). `"offline"` on clean shutdown. Configured as MQTT last-will on unclean disconnect — the broker publishes `"offline"` automatically if the connection drops.

Used by HA as `availability_topic` for all mimirheim entities.
