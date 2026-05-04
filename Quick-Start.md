# Quick Start: PV Array + Home Battery

This guide walks through setting up mimirheim from scratch for the most common residential scenario: a rooftop PV array combined with a home battery. By the end you will have:

- mimirheim running and producing an optimal dispatch schedule every 15 minutes
- A price helper (nordpool) publishing day-ahead electricity prices
- A PV forecast helper (pv-fetcher) fetching solar generation forecasts
- A baseload helper publishing your typical household load profile
- A scheduler automating the trigger cycle

This guide assumes you have Docker available and an MQTT broker already running (for example, the Mosquitto add-on in Home Assistant).

> **Running Home Assistant?** If you are using Home Assistant OS or Home Assistant Supervised, install mimirheim as a native Homeassistant App instead of following this guide. The Homeassistant App detects your Mosquitto credentials automatically, exposes the config editor through HA ingress, and removes the need to manage a container yourself. See [Hassio-App](Hassio-App) for installation and first-setup instructions.

---

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| MQTT broker | Hostname and port. Mosquitto defaults: `localhost:1883`. |
| Electricity market area | e.g. `NL`, `NO2`, `SE3`, `DK1` — your Nordpool area code |
| Home location | Latitude and longitude for the PV forecast |
| PV array parameters | Peak power (kWp), tilt (0–90°), azimuth (−90=east, 0=south, 90=west) |
| Battery parameters | Capacity (kWh), min SOC, max charge/discharge power, efficiency |

---

## How the container works

The mimirheim image is **all-in-one**: it runs the solver and every helper service inside a single container under [s6-overlay](https://github.com/just-containers/s6-overlay). You bind-mount a single `/config` directory containing one YAML file per service. Any file that is absent causes that service to idle harmlessly — only `mimirheim.yaml` is required to start solving.

Example configs for every service are baked into the image at `/app/examples/`. Copy them to your config directory as a starting point:

```sh
docker run --rm -v /path/to/configs:/out mimirheim \
    sh -c "cp /app/examples/* /out/"
```

---

## Step 1: Create the directory layout

```
my-mimirheim/
  config/
    mimirheim.yaml
    nordpool.yaml
    pv-fetcher.yaml
    baseload-static.yaml
    scheduler.yaml
```

All five files live in the same flat `config/` directory. The file names must match exactly — that is what the container's service scripts expect.

> **Tip — Config Editor:** You can use the built-in browser UI to create and edit these files without touching YAML directly. Add an empty `config-editor.yaml` to your config directory, start the container, and open `http://<host>:8099` in a browser. See [Config-Editor](Config-Editor) for details.

---

## Step 2: Write `config/mimirheim.yaml`

Replace the values in angle brackets with your site parameters.

```yaml
mqtt:
  host: <broker-ip>
  port: 1883
  client_id: mimir
  topic_prefix: mimir

grid:
  import_limit_kw: 25.0      # your physical connection limit
  export_limit_kw: 25.0

batteries:
  home_battery:
    capacity_kwh: 13.5        # usable capacity
    min_soc_kwh: 1.4          # 10% reserve
    charge_segments:
      - power_max_kw: 5.0
        efficiency: 0.95
    discharge_segments:
      - power_max_kw: 5.0
        efficiency: 0.95
    wear_cost_eur_per_kwh: 0.005
    inputs:
      soc:
        unit: percent         # your inverter likely reports 0–100%
        # topic defaults to: mimir/input/battery/home_battery/soc

pv_arrays:
  roof_pv:
    max_power_kw: 8.0         # clamp on forecast kW values
    # forecast topic defaults to: mimir/input/pv/roof_pv/forecast

static_loads:
  base_load: {}
  # forecast topic defaults to: mimir/input/baseload/base_load/forecast
```

**What the defaults derive:**

| Config path | Derived topic |
|-------------|--------------|
| `batteries.home_battery.inputs.soc` | `mimir/input/battery/home_battery/soc` |
| `pv_arrays.roof_pv` forecast input | `mimir/input/pv/roof_pv/forecast` |
| `static_loads.base_load` forecast input | `mimir/input/baseload/base_load/forecast` |
| Prices | `mimir/input/prices` |
| Trigger | `mimir/input/trigger` |

> **Battery SOC publishing**: your home automation (HA, Node-RED) must publish the battery's current state of charge to `mimir/input/battery/home_battery/soc` as a plain number (e.g. `72.5` for 72.5%). Set `unit: percent` and mimirheim will convert using `capacity_kwh`. If your inverter publishes the SOC in kWh natively, use `unit: kwh` instead — this is more accurate because it avoids the small capacity-drift error that accumulates as the battery ages.

---

## Step 3: Write `config/nordpool.yaml`

The nordpool helper fetches day-ahead prices from the Nordpool API and publishes them in mimirheim's expected format.

```yaml
mqtt:
  host: <broker-ip>
  port: 1883
  client_id: nordpool-prices

trigger_topic: mimir/input/tools/prices/trigger
output_topic: mimir/input/prices

nordpool:
  area: NL                   # your market area, e.g. NL, NO2, SE3, DK1
  # Optional: apply your supplier's pricing formula to the raw spot price.
  # 'price' is the raw EUR/kWh spot price; 'ts' is the step datetime (UTC).
  # This Dutch example adds grid fees, VAT, and a fixed service charge:
  import_formula: "((price + 0.09161) * 1.21) + 0.0248"
  export_formula: "price"    # raw spot price for feed-in compensation

# Signal mimirheim to re-solve immediately after new prices are published:
signal_mimir: true
mimir_trigger_topic: mimir/input/trigger
```

---

## Step 4: Write `config/pv-fetcher.yaml`

The pv-fetcher helper fetches a PV generation forecast from [forecast.solar](https://forecast.solar). The free tier does not require an API key.

```yaml
mqtt:
  host: <broker-ip>
  port: 1883
  client_id: forecast-solar-pv

trigger_topic: mimir/input/tools/pv/trigger

forecast_solar:
  api_key: null              # null = free anonymous tier

arrays:
  roof_pv:                   # must match the pv_arrays key in mimirheim.yaml
    latitude: 52.37          # site latitude
    longitude: 4.89          # site longitude
    declination: 30          # tilt from horizontal (0=flat, 90=vertical)
    azimuth: 0               # degrees from south (0=south, -90=east, 90=west)
    peak_power_kwp: 8.0      # array peak power in kWp

# Signal mimirheim after publishing:
signal_mimir: true
mimir_trigger_topic: mimir/input/trigger
```

The forecast is published retained to `mimir/input/pv/roof_pv/forecast` (derived from `mimir_topic_prefix` + array key).

---

## Step 5: Write `config/baseload-static.yaml`

The static baseload helper publishes a fixed repeating hourly load profile. Use actual metering data if you have it; this example uses a typical household profile.

```yaml
mqtt:
  host: <broker-ip>
  port: 1883
  client_id: baseload-static-daemon

trigger_topic: mimir/input/tools/baseload/trigger

baseload:
  horizon_hours: 48
  profile_kw:
    # 24 values for 00:00–23:00 UTC. Replace with your actual hourly average.
    - 0.30   # 00:00
    - 0.28   # 01:00
    - 0.27   # 02:00
    - 0.26   # 03:00
    - 0.27   # 04:00
    - 0.32   # 05:00
    - 0.55   # 06:00
    - 0.85   # 07:00
    - 0.90   # 08:00
    - 0.70   # 09:00
    - 0.60   # 10:00
    - 0.55   # 11:00
    - 0.60   # 12:00
    - 0.55   # 13:00
    - 0.50   # 14:00
    - 0.48   # 15:00
    - 0.52   # 16:00
    - 0.70   # 17:00
    - 0.95   # 18:00
    - 0.90   # 19:00
    - 0.80   # 20:00
    - 0.65   # 21:00
    - 0.50   # 22:00
    - 0.38   # 23:00

signal_mimir: false   # let the scheduler handle the trigger
```

The profile is published retained to `mimir/input/baseload/base_load/forecast`.

**Getting better load data**: use [Baseload HA](Baseload-HA) or [Baseload HA DB](Baseload-HA-DB) to compute averages from your actual Home Assistant sensor history instead of a static profile.

---

## Step 6: Write `config/scheduler.yaml`

The scheduler fires trigger topics on a cron schedule so all helpers and mimirheim run in sequence. All times are UTC.

```yaml
mqtt:
  host: <broker-ip>
  port: 1883
  client_id: mimir-scheduler

schedules:
  # Fetch new prices at midnight (horizon rollover) and at 12:00 UTC
  # (when Nordpool publishes tomorrow's day-ahead prices at ~11:42 UTC).
  - "5 0 * * *":   mimir/input/tools/prices/trigger
  - "0 12 * * *":  mimir/input/tools/prices/trigger

  # Re-fetch PV forecast every 4 hours.
  - "0 */4 * * *": mimir/input/tools/pv/trigger

  # Re-publish baseload once a day just before midnight.
  - "50 23 * * *": mimir/input/tools/baseload/trigger

  # Trigger mimirheim every 15 minutes.
  - "*/15 * * * *": mimir/input/trigger
```

The trigger topics here must match the `trigger_topic` values in each helper's config exactly.

---

## Step 7: Run the container

```sh
docker run -d \
  --name mimirheim \
  --restart unless-stopped \
  -v /path/to/your/config:/config:ro \
  -e TZ=Europe/Amsterdam \
  mimirheim
```

All services start automatically. Any config file that is absent causes that service to idle — only `mimirheim.yaml` is required. Add the others incrementally.

---

## Step 8: First run and verification

**What to expect in order:**

1. All services connect to MQTT and log `connected to broker`.
2. The `nordpool` helper fires on its next scheduled trigger and publishes the price payload to `mimir/input/prices`.
3. The `pv-fetcher` fires and publishes to `mimir/input/pv/roof_pv/forecast`.
4. The `baseload-static` fires and publishes to `mimir/input/baseload/base_load/forecast`.
5. The scheduler fires `mimir/input/trigger` at `*/15`.
6. mimirheim logs `readiness check passed` then `solve: optimal`.
7. The schedule appears on `mimir/strategy/schedule`.

**Verifying the output:**

Use `mosquitto_sub` or an MQTT client in HA to watch the topics:

```bash
mosquitto_sub -h <broker-ip> -t "mimir/#" -v
```

Check that `mimir/status/last_solve` contains `"status": "ok"`. If it shows `"status": "error"`, check `mimir/status/availability` and the mimirheim container logs for a readiness warning naming the missing topic.

---

## Step 9: Connect the schedule to Home Assistant

Each battery/device has its own per-step setpoint topic:

```
mimir/device/home_battery/setpoint  →  {"kw": -2.4, "type": "battery"}
```

`kw` sign convention: **positive = discharging** (battery supplying power), **negative = charging**.

A minimal HA automation example:

```yaml
alias: Apply mimirheim battery setpoint
triggers:
  - trigger: mqtt
    topic: mimir/device/home_battery/setpoint
actions:
  - action: number.set_value
    target:
      entity_id: number.battery_charge_power_setpoint
    data:
      value: "{{ (trigger.payload_json.kw | float) * -1 }}"
      # Inverter expects positive = charge, negative = discharge.
      # Adjust the sign and unit to match your inverter's register.
```

mimirheim also publishes `mimir/strategy/current` for a current-step summary and `mimir/strategy/schedule` for the full forward schedule.

---

## Troubleshooting

### mimirheim logs "not ready: 0 horizon steps available"

At least one required forecast topic has no valid data. Check `mimir/status/last_solve` — mimirheim names the missing topics in the log. Common causes:

- The relevant helper has not yet run (wait for the scheduled trigger, or publish to the trigger topic manually).
- The MQTT broker is not retaining the forecast message — check the broker `retain` setting.
- The topic name in the helper config does not match the topic mimirheim is subscribing to (check `mimir_topic_prefix` and device key names).

### Prices are not reaching mimirheim

Check that the nordpool helper logged `published prices to mimir/input/prices`. If not, verify the `area` code in `nordpool/config.yaml`. Also check that the Nordpool API is reachable from the helper container (requires outbound HTTPS).

### Battery SOC is not being read

Publish a test value:

```bash
mosquitto_pub -h <broker-ip> -t mimir/input/battery/home_battery/soc -m "72.5" -r
```

If mimirheim reads it, the problem is with your HA automation not publishing to the topic. If mimirheim still does not see it, check the topic name and the `unit` field in config.

### Schedule is always "infeasible"

Usually indicates a logical inconsistency in the battery configuration, such as `min_soc_kwh` exceeding the initial SOC reported by the battery. Check that:

- `capacity_kwh` matches the actual installed capacity
- `min_soc_kwh` is less than the current reported SOC
- At least one charge and one discharge segment is defined

---

## Next steps

| Topic | Guide |
|-------|-------|
| Replace the static load with HA-derived averages | [Baseload-HA](Baseload-HA) |
| Use a locally trained ML model for PV forecasts | [PV-ML-Learner](PV-ML-Learner) |
| Enable HTML report generation | [Reporter](Reporter) |
| Add an EV charger or deferrable load | [Configuration](Configuration) |
| Understand the complete config schema | [Config-Mimirheim](Config-Mimirheim) |
| Build your own helper | [Helper-API](Helper-API) |
