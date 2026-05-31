# Baseload — Home Assistant API

The baseload_ha helper fetches historical hourly power consumption from the Home Assistant REST API, computes a weighted average per hour-of-day over the configured lookback window, and publishes the result as mimirheim's static load forecast.

Full auto-generated field reference: [Config-Baseload-HA](Config-Baseload-HA)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions. Select "Home Assistant REST API" in the Baseload variant selector.

---

## What it does

1. Subscribes to `trigger_topic`.
2. On trigger: queries the HA history API for each configured entity over the lookback window.
3. Computes the weighted hourly average per hour-of-day:
   - `sum_entities` — summed (positive contribution)
   - `subtract_entities` — subtracted (removes steered loads already controlled by mimirheim)
4. Publishes a JSON array of `horizon_hours` timestamped steps to `output_topic` (retained).
5. Optionally signals mimirheim to re-solve.

---

## When to use it

Use baseload_ha when:

- You have Home Assistant with power consumption sensors.
- You want a load profile derived from actual historical data rather than a static estimate.
- You do not have direct access to the HA recorder database (if you do, see [Baseload HA DB](Baseload-HA-DB) which is more efficient and does not require a Long-Lived Access Token over HTTP).

---

## Entity configuration

### Sensors to include

`sum_entities` lists power sensors whose mean hourly output is summed to form the load profile. Each entry specifies the entity ID and its measuring unit:

```yaml
homeassistant:
  url: http://homeassistant.local:8123
  token: your-long-lived-access-token
  sum_entities:
    - entity_id: sensor.total_house_power
      unit: W       # W or kW
    - entity_id: sensor.office_power
      unit: kW
```

All values are converted to kW internally. Include every power consumer you want mimirheim to plan around.

### Sensors to exclude (subtract)

`subtract_entities` lists sensors for loads that mimirheim already controls. These are subtracted from the profile to avoid double-counting.

**Why subtract?** mimirheim's power balance equation is:

```
grid_import + PV + battery_discharge = grid_export + battery_charge + static_load
```

`static_load` is the forecast from this helper. If you include the battery's own power draw or a heat pump that mimirheim controls in `sum_entities`, mimirheim would plan around that load twice — once in the static load forecast and once as the device's own variable in the model.

```yaml
homeassistant:
  sum_entities:
    - entity_id: sensor.total_house_power
      unit: W                # includes battery, EV charger, heat pump loads
  subtract_entities:
    - entity_id: sensor.battery_power
      unit: W                # remove battery (mimirheim controls it)
    - entity_id: sensor.ev_charger_power
      unit: W                # remove EV charger (mimirheim controls it)
```

---

## Lookback and weighting

```yaml
homeassistant:
  lookback_days: 7      # use the last 7 days of history (default)
  lookback_decay: 3.0   # weight the most recent day 3× more than the oldest
  horizon_hours: 48
```

`lookback_days`: how many days back to fetch. More days provide a more stable average but react more slowly to changes in household behaviour. 7–14 days is typical.

`lookback_decay`: a recency weighting factor. The most recent day is weighted `lookback_decay` times more than the oldest day, with intermediate days interpolated exponentially. The default value of `1.0` applies equal weight to all days (plain average). A value of `3.0` makes the most recent day three times more influential than the oldest.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-baseload-ha

mimir_topic_prefix: mimir
mimir_static_load_name: base_load

trigger_topic: baseload/trigger

homeassistant:
  url: http://homeassistant.local:8123
  token: eyJ...your-long-lived-access-token...
  sum_entities:
    - entity_id: sensor.total_house_power
      unit: W
  subtract_entities:
    - entity_id: sensor.home_battery_power
      unit: W
    - entity_id: sensor.ev_charger_power
      unit: W
  lookback_days: 7
  lookback_decay: 2.0
  horizon_hours: 48

signal_mimir: false

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM Baseload"
```

---

## Generating a Long-Lived Access Token

1. Open Home Assistant.
2. Click your profile picture (bottom-left) → **Security** tab.
3. Scroll to **Long-lived access tokens** → **Create token**.
4. Give it a descriptive name (e.g. "mimirheim baseload helper").
5. Copy the token immediately — it is only shown once.

Store the token in the `config.yaml` file. Protect this file appropriately (file permissions, Docker secrets, or a secrets manager) because the token grants full HA API access.

---

## Derived topics

With `mimir_topic_prefix: mimir` and `mimir_static_load_name: base_load`:

| Config field | Derived topic |
|-------------|--------------|
| `output_topic` | `mimir/input/baseload/base_load/forecast` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

---

## Home Assistant forecast sensor

Set `ha_discovery.forecast_sensor: true` to publish a sensor entity that shows the current next-step baseload power and exposes the full array as JSON attributes.

- **State:** `kw` of the first (nearest-future) step, rounded to 3 decimal places
- **Unit:** `kW` / `device_class: power`
- **Attributes:** full forecast array available via `apexcharts-card`
- **Enabled by default:** `true`

```yaml
ha_discovery:
  enabled: true
  forecast_sensor: true
```
