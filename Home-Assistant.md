# Home Assistant Integration

This page covers how to connect mimirheim to Home Assistant: enabling MQTT autodiscovery, what HA entities are created automatically, and how to write automations that feed data into mimirheim and act on its output.

---

## MQTT autodiscovery

mimirheim can publish [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery) payloads so that HA creates entities automatically, without any manual YAML configuration in HA.

### Enable in config

```yaml
homeassistant:
  enabled: true
  discovery_prefix: homeassistant   # default; change only if HA uses a custom prefix
  device_name: mimirheim            # displayed in the HA device registry
  # device_id: my-mimirheim         # optional; defaults to mqtt.client_id
```

Discovery payloads are published retained on every broker connection. When mimirheim reconnects after a restart, HA immediately picks up the latest entity definitions without any manual intervention.

### Entities created

| Entity | HA entity type | State topic | Value field |
|--------|---------------|-------------|-------------|
| `{device_name} Grid Import` | sensor (power, kW) | `outputs.current` | `grid_import_kw` |
| `{device_name} Grid Export` | sensor (power, kW) | `outputs.current` | `grid_export_kw` |
| `{device_name} Solve Status` | sensor | `outputs.last_solve` | `status` |
| `{device_name} {name} Setpoint` | sensor (power, kW) | `{prefix}/device/{name}/setpoint` | `kw` |

The last row is repeated for every configured device across all device sections (`batteries`, `pv_arrays`, `ev_chargers`, etc.).

All entities use `outputs.availability` as their `availability_topic`. They appear as **unavailable** in the HA dashboard when mimirheim is offline or disconnected.

### Strategy selector

When autodiscovery is enabled, mimirheim also publishes an MQTT `select` entity for the active strategy:

| Entity | HA entity type | Command topic | State topic |
|--------|---------------|--------------|-------------|
| `{device_name} Strategy` | select | `{prefix}/input/strategy` | `{prefix}/input/strategy` |

The select entity publishes strategy changes as JSON (`{"strategy": "minimize_cost"}`), which mimirheim's strategy input parser handles directly.

---

### Helper forecast sensors

Input helpers (nordpool, zonneplan, PV fetcher, baseload helpers, PV ML Learner) can each publish an additional HA sensor entity that exposes the helper's forecast output. Enable it with `ha_discovery.forecast_sensor: true` in the helper's config.

| Helper | Entity name | State value | Unit |
|--------|-------------|-------------|------|
| Nordpool / Zonneplan | `{label} Forecast` | `import_eur_per_kwh` of first step | EUR/kWh |
| PV Fetcher | `{label} Forecast` | `kw` of first step | kW |
| Baseload helpers | `{label} Forecast` | `kw` of first step | kW |
| PV ML Learner | `{label} {array} Forecast` | `kw` of first step (per array) | kW |

All forecast sensors are `enabled_by_default: true`. Disable them with `forecast_sensor: false` if you do not want the entities created, or adjust your HA recorder settings to exclude them from history.

Each forecast sensor carries a `forecast` JSON attribute containing the full array sourced from the helper's output topic. The attribute is accessible in `apexcharts-card` via `json_attributes_path: $.forecast`.

For **price helpers** (Nordpool, Zonneplan) each step in the attribute contains `import`, `export` (EUR/kWh, 4 dp), `c` (confidence, 2 dp), and `ts`. For **power helpers** (PV, baseload) each step contains `kw` (3 dp), `c` (confidence, 2 dp), and `ts`.

```yaml
- entity: sensor.nordpool_prices_forecast
  attribute: forecast
  transform: "return x.map(s => [new Date(s.ts).getTime(), s.import])"
```

The state value shows only the first step; the attribute exposes the entire horizon.

Enable for a single helper:

```yaml
ha_discovery:
  enabled: true
  forecast_sensor: true
```

**Note for PV ML Learner:** one forecast sensor is published per configured array. If an array is later removed from config, its stale discovery topic will remain on the broker until manually cleared.

---

## Publishing sensor data from HA to mimirheim

### Battery state of charge

The simplest approach is an HA automation triggered by a sensor state change. The automation publishes the SOC value to the MQTT topic mimirheim subscribes to.

```yaml
automation:
  alias: "Publish battery SOC to mimirheim"
  trigger:
    - platform: state
      entity_id: sensor.battery_soc_kwh
  action:
    - service: mqtt.publish
      data:
        topic: mimir/input/bat/soc
        retain: true
        payload: "{{ states('sensor.battery_soc_kwh') | float }}"
```

If your SOC sensor reports a percentage (0–100) rather than kWh, set `inputs.soc.unit: percent` in the battery config section and publish the percentage value directly.

### EV state with departure target

When a departure is scheduled, publish the full JSON payload including `target_soc_kwh` and `window_latest`:

```yaml
automation:
  alias: "Publish EV state to mimirheim"
  trigger:
    - platform: state
      entity_id: sensor.ev_soc_kwh
  action:
    - service: mqtt.publish
      data:
        topic: mimir/input/ev/car/soc
        retain: true
        payload: >-
          {
            "soc_kwh": {{ states('sensor.ev_soc_kwh') | float }},
            "target_soc_kwh": {{ states('input_number.ev_target_soc') | float }},
            "window_latest": "{{ states('input_datetime.ev_departure') | as_datetime | as_timestamp | timestamp_utc }}"
          }
```

When no departure is planned, publish the SOC as a plain number — omit `target_soc_kwh` and `window_latest`:

```yaml
payload: "{{ states('sensor.ev_soc_kwh') | float }}"
```

### EV plug state

```yaml
automation:
  alias: "Publish EV plug state to mimirheim"
  trigger:
    - platform: state
      entity_id: binary_sensor.ev_plugged_in
  action:
    - service: mqtt.publish
      data:
        topic: mimir/input/ev/car/plugged_in
        retain: true
        payload: "{{ states('binary_sensor.ev_plugged_in') }}"
```

The payload can be `on`, `off`, `true`, `false`, `1`, or `0` — all are understood.

### PV generation forecast

PV and load forecasts must be published as a JSON array of timestamped steps. See [MQTT-Payloads](MQTT-Payloads) for the exact format. In practice this is handled by the [PV-Fetcher](PV-Fetcher) or [PV-ML-Learner](PV-ML-Learner) helper rather than a direct HA automation.

---

## Triggering a solve from HA

mimirheim solves only when a message arrives on the trigger topic. Publish the trigger **after** all forecast and sensor data have been refreshed for the cycle:

```yaml
automation:
  alias: "Trigger mimirheim solve"
  trigger:
    - platform: time_pattern
      minutes: "/15"   # every 15 minutes
  action:
    - service: mqtt.publish
      data:
        topic: mimir/input/trigger
        retain: false   # critical — trigger must NOT be retained
        payload: ""
```

> **Do not set `retain: true` on the trigger topic.** A retained trigger causes mimirheim to re-trigger immediately on every broker reconnect, driving stale solves before fresh data is available.

If multiple data sources update asynchronously (e.g. PV forecast takes a few seconds), add a short delay before the trigger action, or use the [Scheduler](Scheduler) helper which coordinates the publication order.

---

## Acting on mimirheim output from HA

### Sending a battery setpoint

Subscribe to the per-device setpoint topic and forward it to the inverter:

```yaml
automation:
  alias: "Send battery setpoint from mimirheim"
  trigger:
    - platform: mqtt
      topic: mimir/device/home_battery/setpoint
  action:
    - service: number.set_value
      target:
        entity_id: number.battery_charge_setpoint
      data:
        value: "{{ trigger.payload_json.kw | abs }}"
```

The `kw` field follows the convention: negative = charging, positive = discharging. Most inverter entities expect an unsigned value and a separate charge/discharge mode register — adapt the automation accordingly.

### Deferrable load: committing an actual start

When the deferrable load physically starts, publish the committed start time so mimirheim treats it as a fixed draw:

```yaml
automation:
  alias: "Commit washing machine start"
  trigger:
    - platform: state
      entity_id: switch.washing_machine
      to: "on"
  action:
    - service: mqtt.publish
      data:
        topic: mimir/input/deferrable/washing_machine/committed_start
        retain: true
        payload: "{{ now().isoformat() }}"
```

### Deferrable load: acting on the recommended start time

mimirheim publishes the solver-optimal start time to the deferrable output topic. Use this to schedule the device in HA:

```yaml
automation:
  alias: "Start washing machine at recommended time"
  trigger:
    - platform: mqtt
      topic: mimir/output/deferrable/washing_machine/recommended_start
  action:
    - delay: >-
        {{ (as_datetime(trigger.payload) - now()).total_seconds() | int }}
    - service: switch.turn_on
      target:
        entity_id: switch.washing_machine
```

This is illustrative — a production automation should also guard against the delay being negative (i.e. a recommended time that has already passed).

---

## Retaining messages

All sensor and forecast topics consumed by mimirheim must be published with `retain: true`. This ensures mimirheim receives the last known value immediately on startup or reconnect, rather than waiting for the next update cycle.

The trigger topic is the only exception: it must **never** be retained.
