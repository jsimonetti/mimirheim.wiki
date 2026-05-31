# PV Fetcher (forecast.solar)

The pv_fetcher helper fetches solar generation forecasts from the [forecast.solar](https://forecast.solar) API and publishes them in mimirheim's expected JSON format. The free tier does not require an API key.

Full auto-generated field reference: [Config-PV-Fetcher](Config-PV-Fetcher)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions.

---

## What it does

1. Subscribes to `trigger_topic`.
2. On trigger: fetches a multi-day PV generation forecast for each configured array from the forecast.solar API.
3. Applies `confidence_decay` values to label forecast steps by how far ahead they are.
4. Publishes a JSON array of timestamped power steps to each array's `output_topic` (retained).
5. Optionally publishes to `mimir_trigger_topic` to start a mimirheim solve immediately.

The payload format for each array is:

```json
[
  {"ts": "2026-03-30T10:00:00+00:00", "kw": 0.0, "confidence": 0.90},
  {"ts": "2026-03-30T11:00:00+00:00", "kw": 1.8, "confidence": 0.90},
  {"ts": "2026-03-30T12:00:00+00:00", "kw": 4.2, "confidence": 0.75},
  {"ts": "2026-03-30T13:00:00+00:00", "kw": 5.1, "confidence": 0.75}
]
```

Timestamps are UTC. `confidence` is assigned per the `confidence_decay` configuration based on how many hours ahead the step is.

---

## When to run it

Refresh the PV forecast every 1–2 hours. forecast.solar refreshes its internal model at similar intervals, so more frequent fetching provides minimal benefit. The free tier allows 60 requests per hour — a single fetch-and-publish cycle counts as one request per array.

Example scheduler entry:

```yaml
schedules:
  - "5 * * * *": pv_fetcher/trigger   # at :05 past each hour
```

---

## Array configuration

Each entry in `arrays` is keyed by the **same name** as the corresponding device in mimirheim's `pv_arrays` section. The key is used to derive the default output topic.

```yaml
arrays:
  roof_pv:              # matches mimirheim: pv_arrays.roof_pv
    latitude: 52.37
    longitude: 4.89
    declination: 30     # tilt from horizontal: 0=flat, 90=vertical
    azimuth: 0          # deviation from south: 0=south, -90=east, 90=west
    peak_power_kwp: 8.0
```

**Multi-array installations**: add one entry per array. Two arrays on the same roof but with different orientations generate independent forecasts.

```yaml
arrays:
  east_roof:
    latitude: 52.37
    longitude: 4.89
    declination: 25
    azimuth: -45     # east-of-south
    peak_power_kwp: 3.5

  west_roof:
    latitude: 52.37
    longitude: 4.89
    declination: 25
    azimuth: 45      # west-of-south
    peak_power_kwp: 4.5
```

If the array key in this config does not match the mimirheim device name, set `output_topic` explicitly:

```yaml
arrays:
  my_array_name:
    output_topic: mimir/input/pv/roof_pv/forecast   # explicit override
    latitude: 52.37
    longitude: 4.89
    declination: 30
    azimuth: 0
    peak_power_kwp: 8.0
```

---

## Confidence decay

forecast.solar steps further in the future are less reliable. Default confidence values by horizon:

| Band | Default | Meaning |
|------|---------|---------|
| 0–6 hours ahead | `0.90` | Near-term; model is reliable |
| 6–24 hours ahead | `0.75` | Same-day; reasonable accuracy |
| 24–48 hours ahead | `0.55` | Next-day; moderately speculative |
| 48+ hours ahead | `0.35` | Beyond next-day; low reliability |

These can be tuned per installation:

```yaml
confidence_decay:
  hours_0_to_6: 0.90
  hours_6_to_24: 0.70
  hours_24_to_48: 0.50
  hours_48_plus: 0.30
```

Lower confidence values make the solver more conservative in its dispatch decisions for those steps. A step with `confidence: 0.5` contributes 50% of its face-value revenue signal to the objective.

---

## API key

The free tier has a limit of 60 requests per hour and returns a one-day horizon. For longer horizons or higher request rates, provide an API key:

```yaml
forecast_solar:
  api_key: your-api-key-here
```

With an API key and a paid tier, forecast.solar returns up to a 5-day horizon.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-pv-fetcher

mimir_topic_prefix: mimir
trigger_topic: pv_fetcher/trigger

forecast_solar:
  api_key: null    # null = free anonymous tier

arrays:
  roof_pv:
    latitude: 52.37
    longitude: 4.89
    declination: 30
    azimuth: 0
    peak_power_kwp: 8.0

confidence_decay:
  hours_0_to_6: 0.90
  hours_6_to_24: 0.75
  hours_24_to_48: 0.55
  hours_48_plus: 0.35

signal_mimir: true

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM PV Fetcher"

stats_topic: mimirheim-helpers/stats/pv_fetcher
```

---

## Derived topics

With `mimir_topic_prefix: mimir` and array key `roof_pv`:

| Config field | Derived topic |
|-------------|--------------|
| `arrays.roof_pv.output_topic` | `mimir/input/pv/roof_pv/forecast` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

---

## Limitations

- forecast.solar uses the panel geometry and a radiation model to estimate generation. It does not account for shading, soiling, inverter clipping, or local weather microclimates. For better accuracy on a real site, consider [PV ML Learner](PV-ML-Learner) which learns site-specific corrections from measured production.
- The free tier (60 requests/hour) is sufficient for one-hourly refresh with up to 60 arrays. At higher refresh rates or many arrays, a paid API key is required.

---

## Home Assistant forecast sensor

Set `ha_discovery.forecast_sensor: true` to publish a sensor entity that shows the current next-step forecast power and exposes the full array as JSON attributes.

- **State:** `kw` of the first (nearest-future) step, rounded to 3 decimal places
- **Unit:** `kW` / `device_class: power`
- **Attributes:** full forecast array available via `apexcharts-card`
- **Enabled by default:** `true`

```yaml
ha_discovery:
  enabled: true
  forecast_sensor: true
```
