# MQTT Topics Reference

This page lists every MQTT topic mimirheim uses — both inputs it subscribes to and outputs it publishes. All topics use the `mqtt.topic_prefix` configured in `config.yaml` (default: `mimirheim`).

In the tables below, `{p}` denotes `mqtt.topic_prefix` and `{name}` denotes the device name as configured in the relevant config section. All output topics are published as **retained** unless noted.

For payload formats, see [Helper-API](Helper-API). For configuration, see [Configuration](Configuration).

---

## Input topics (mimirheim subscribes)

### Required for all configurations

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/prices` | Yes | Timestamped price array. `[{"ts", "import_eur_per_kwh", "export_eur_per_kwh", "confidence"}]`. `inputs.prices` accepts a list of topics in priority order (default is this one topic); mimirheim resamples each independently and merges per step by highest confidence, with earlier list entries winning ties. |
| `{p}/input/trigger` | **No** | Any message triggers a solve attempt. Must not be published retained. |
| `{p}/input/strategy` | Yes | Optional. Strategy name: `minimize_cost`, `minimize_consumption`, `balanced`. Defaults to `minimize_cost` if absent. |

### Battery inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/battery/{name}/soc` | Yes | Battery state of charge. Plain numeric string, unit per config. |

### EV charger inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/ev/{name}/soc` | Yes | EV SOC. Plain numeric string or JSON with `target_soc_kwh` and `window_latest`. |
| `{p}/input/ev/{name}/plugged_in` | Yes | Plug state. Boolean-like: `true`/`false`, `on`/`off`, `1`/`0`. |

### Hybrid inverter inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/hybrid/{name}/soc` | Yes | Battery SOC. Plain numeric string, unit per config. |
| `{p}/input/hybrid/{name}/pv_forecast` | Yes | PV generation forecast. `[{"ts", "kw", "confidence"}]` |

### PV array inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/pv/{name}/forecast` | Yes | PV generation forecast. `[{"ts", "kw", "confidence"}]` |

### Static load inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/baseload/{name}/forecast` | Yes | Load forecast. `[{"ts", "kw"}]` |

### Deferrable load inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/deferrable/{name}/window_earliest` | Yes | Earliest permitted start time. ISO 8601 UTC string. |
| `{p}/input/deferrable/{name}/window_latest` | Yes | Latest permitted end time. ISO 8601 UTC string. |
| `{p}/input/deferrable/{name}/committed_start` | Yes | Actual start time published by automation when device starts. ISO 8601 UTC string. Optional. |

### Thermal boiler inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/thermal_boiler/{name}/temp_c` | Yes | Current DHW tank temperature. Plain float, °C. |

### Heat store inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/heat_store/{name}/temp_c` | Yes | Current store temperature. Plain float or JSON number, °C. Required: the solve waits until it has published once. |

### Space heating heat pump inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/space_heating/{name}/heat_needed_kwh` | Yes | Heat demand over horizon. Plain float, kWh. Not used with BTM. |
| `{p}/input/space_heating/{name}/heat_produced_today_kwh` | Yes | Informational. Not read by the solver. |
| `{p}/input/space_heating/{name}/btm/indoor_temp_c` | Yes | Current indoor temperature for BTM. Plain float or `{"temp_c": float}`, °C. |
| `{p}/input/space_heating/{name}/btm/outdoor_forecast_c` | Yes | Outdoor temperature forecast for BTM. JSON array of floats, °C, one per 15-minute step. |

### Combi heat pump inputs

| Topic | Retained | Description |
|-------|----------|-------------|
| `{p}/input/combi_hp/{name}/temp_c` | Yes | Current DHW tank temperature. Plain float, °C. |
| `{p}/input/combi_hp/{name}/sh_heat_needed_kwh` | Yes | SH heat demand over horizon. Plain float, kWh. Not used with BTM. |
| `{p}/input/combi_hp/{name}/btm/indoor_temp_c` | Yes | Current indoor temperature for BTM. |
| `{p}/input/combi_hp/{name}/btm/outdoor_forecast_c` | Yes | Outdoor temperature forecast for BTM. Same format as space heating HP. |

---

## Output topics (mimirheim publishes, all retained)

### Schedule and status

| Topic | Description |
|-------|-------------|
| `{p}/strategy/schedule` | Full dispatch schedule JSON. `{"strategy", "objective_value", "solve_status", "schedule": [...]}` |
| `{p}/strategy/current` | Current-step summary. `{"t", "grid_import_kw", "grid_export_kw", "strategy", "solve_status"}` |
| `{p}/status/last_solve` | Solve result. `{"status": "ok"\|"error", "solve_status", "generated_at"}` |
| `{p}/status/availability` | `"online"` on connect; `"offline"` on clean shutdown and as MQTT last will. |
| `{p}/status/dump_available` | Published when a debug dump pair has been written. Signals the reporter. |

### Per-device setpoints (published for t=0)

| Topic | Description |
|-------|-------------|
| `{p}/device/{name}/setpoint` | `{"kw": float, "type": string}`. `kw` is positive for discharge/production, negative for charge/consumption. Heat stores add `on` (bool) and `planned_temp_c` (float, °C). |

This topic is published for every device that appears in the schedule: batteries, EV chargers, hybrid inverters, PV arrays (when curtailment is enabled), static loads, deferrable loads, thermal devices.

When HA MQTT discovery is enabled, the corresponding HA sensor entity also carries a `forecast` JSON attribute sourced from `outputs.schedule`. The attribute contains one entry per solver step with per-device power in `kw` (and `soc_kwh` for storage devices, `planned_temp_c` for heat stores). It is not part of the MQTT topic payload itself — it is derived by HA from the schedule topic via the discovery `json_attributes_template`.

### Battery output commands

| Topic | Published when | Description |
|-------|---------------|-------------|
| `{p}/output/battery/{name}/exchange_mode` | `capabilities.zero_exchange: true` | `"true"`/`"false"`. Assert closed-loop zero-exchange mode on the inverter. |

### EV charger output commands

| Topic | Published when | Description |
|-------|---------------|-------------|
| `{p}/output/ev/{name}/exchange_mode` | `capabilities.zero_exchange: true` | `"true"`/`"false"`. Assert zero-exchange mode on the charger. |
| `{p}/output/ev/{name}/loadbalance` | `capabilities.loadbalance: true` | Load balancing command. |

### PV array output commands

| Topic | Published when | Description |
|-------|---------------|-------------|
| `{p}/output/pv/{name}/power_limit_kw` | `capabilities.power_limit: true` | Continuous production limit setpoint in kW. |
| `{p}/output/pv/{name}/zero_export_mode` | `capabilities.zero_export_mode: true` | `"true"`/`"false"`. Zero-export mode flag. |
| `{p}/output/pv/{name}/on_off_mode` | `capabilities.on_off: true` | `"true"` = inverter on; `"false"` = inverter off (mimirheim-curtailed). |

### Heat store output commands

| Topic | Published when | Description |
|-------|---------------|-------------|
| `{p}/output/heat_store/{name}/on` | Always | `"true"`/`"false"`. Boost on/off flag for a relay-switched element: true when the planned boost power is at least `boost.on_threshold_pct` percent of `boost.power_kw`. |

A power diverter follows `kw` in the setpoint instead. `kw` is negative for a boost, so a 2 kW boost publishes `-2.0`.

### Deferrable load output

| Topic | Description |
|-------|-------------|
| `{p}/output/deferrable/{name}/recommended_start` | Solver-recommended start time. ISO 8601 UTC string. Published only when load is in binary scheduling state. |

---

## Input helper topics

These topics are used by the built-in helper daemons, not by mimirheim itself.

### nordpool helper

| Topic | Direction | Description |
|-------|-----------|-------------|
| `nordpool/trigger` | Subscribe | Any message triggers a fetch-and-publish cycle. |
| `mimir/input/prices` | Publish | Price payload (same as price input above). |

### pv_fetcher helper

| Topic | Direction | Description |
|-------|-----------|-------------|
| `pv_fetcher/trigger` | Subscribe | Triggers a fetch from forecast.solar. |
| `{p}/input/pv/{name}/forecast` | Publish | PV forecast per configured array. |

### baseload_static / baseload_ha / baseload_ha_db helpers

| Topic | Direction | Description |
|-------|-----------|-------------|
| `baseload/trigger` | Subscribe | Triggers a profile computation or HA fetch. |
| `{p}/input/baseload/{name}/forecast` | Publish | Load forecast. |

### scheduler helper

| Topic | Direction | Description |
|-------|-----------|-------------|
| *(any configured topic)* | Publish | Empty message on cron schedule. |

### reporter helper

| Topic | Direction | Description |
|-------|-----------|-------------|
| `{p}/status/dump_available` | Subscribe | Notification from mimirheim that a new dump pair is ready. |
| `mimirheim/reports/chart_data` | Publish (optional) | Apex Charts series data. |
| `mimirheim/reports/summary` | Publish (optional) | Scalar economic summary. |

---

## Topic override pattern

Any topic that has a derived default in the table above can be overridden explicitly in `config.yaml`. This is necessary when:

- A sensor is published by a third-party integration under a different topic name
- Multiple mimirheim instances share a broker and need dedicated namespaces
- A helper's topic key does not match the mimirheim device name

Example: override a battery SOC topic to read from a Growatt MQTT integration:

```yaml
batteries:
  home_battery:
    inputs:
      soc:
        topic: "growatt/battery/soc"   # override the derived topic
        unit: percent
```

The derived topic `{p}/input/battery/home_battery/soc` is ignored and mimirheim subscribes to `growatt/battery/soc` instead.
