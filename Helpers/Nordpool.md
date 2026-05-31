# Nordpool — Price Fetcher

The nordpool helper fetches day-ahead electricity prices from the Nordpool market API and publishes them in mimirheim's expected JSON format. It runs on demand (triggered by an MQTT message) rather than on a fixed schedule, so it can be combined with any scheduler.

Full auto-generated field reference: [Config-Nordpool](Config-Nordpool)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions.

---

## What it does

1. Subscribes to `trigger_topic`.
2. On trigger: fetches today's and tomorrow's hourly spot prices for the configured market area.
3. Applies the `import_formula` and `export_formula` to convert raw spot prices to all-in prices.
4. Publishes a JSON array of 24–48 timestamped steps to `output_topic` (retained).
5. Optionally publishes to `mimir_trigger_topic` to start a mimirheim solve immediately.

The payload format is:

```json
[
  {
    "ts": "2026-03-30T13:00:00+00:00",
    "import_eur_per_kwh": 0.2418,
    "export_eur_per_kwh": 0.1952,
    "confidence": 1.0
  }
]
```

All timestamps are UTC. The `confidence` value is always `1.0` for day-ahead prices (they are guaranteed; there is no forecast uncertainty at hourly resolution once the day-ahead auction has closed).

---

## When to run it

Nordpool publishes tomorrow's prices around 12:00–13:00 CET each working day. Schedule the nordpool trigger to fire at 13:30 UTC to reliably catch the fresh data on most days.

Example scheduler entry for this:

```yaml
schedules:
  - "30 13 * * *": nordpool/trigger
```

You may also trigger it on demand — for example, after recovering from a broker outage — by publishing any message to `nordpool/trigger`.

---

## Pricing formulas

The raw Nordpool spot price (`price`, in EUR/kWh) is the base exchange price before grid tariffs, taxes, and supplier margins. For most users the all-in cost includes several additional components.

The `import_formula` and `export_formula` are Python expressions evaluated at runtime for every hourly step. Two variables are available:

- `price` — the raw Nordpool spot price for that step (EUR/kWh)
- `ts` — the step's start UTC datetime as a Python `datetime` object

The formula is evaluated directly as Python. The config file is treated as operator-controlled code (like a shell script); do not load it from untrusted sources.

### Formula examples

**Pass through unchanged** (default):

```yaml
nordpool:
  area: NL
  import_formula: "price"
  export_formula: "price"
```

**Dutch Tibber-style all-in import price** (fixed grid fees + VAT):

```yaml
nordpool:
  area: NL
  import_formula: "((price + 0.09161) * 1.21) + 0.0248"
  export_formula: "price * 0.95"
```

Components of this formula:
- `price + 0.09161` — spot price plus grid tariff (transport + system services), EUR/kWh
- `* 1.21` — add 21% VAT
- `+ 0.0248` — fixed supplier service charge per kWh

**Time-of-use grid tariff** (different capacity fee by hour):

```yaml
nordpool:
  area: SE3
  import_formula: |
    price + (0.08 if 7 <= ts.hour <= 20 else 0.02)
```

The `ts.hour` attribute gives the UTC hour. Adjust for your local timezone if your tariff is hour-of-day based.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-nordpool

nordpool:
  area: NL
  import_formula: "((price + 0.09161) * 1.21) + 0.0248"
  export_formula: "price * 0.95"

mimir_topic_prefix: mimir
trigger_topic: nordpool/trigger

signal_mimir: true
# mimir_trigger_topic defaults to: mimir/input/trigger

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM Nordpool"

stats_topic: mimirheim-helpers/stats/nordpool
```

### Common market area codes

| Country | Area codes |
|---------|-----------|
| Netherlands | `NL` |
| Norway | `NO1`, `NO2`, `NO3`, `NO4`, `NO5` |
| Sweden | `SE1`, `SE2`, `SE3`, `SE4` |
| Denmark | `DK1`, `DK2` |
| Finland | `FI` |
| Germany–Austria–Luxembourg | `DE-LU` |
| Belgium | `BE` |
| France | `FR` |
| Estonia | `EE` |
| Latvia | `LV` |
| Lithuania | `LT` |

---

## Derived topics

With `mimir_topic_prefix: mimir`:

| Config field | Derived topic |
|-------------|--------------|
| `output_topic` | `mimir/input/prices` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

---

## Home Assistant forecast sensor

Set `ha_discovery.forecast_sensor: true` to publish a sensor entity that shows the current next-step import price and exposes the full forecast array as JSON attributes.

The forecast sensor is **enabled by default** when `ha_discovery.enabled: true`. Disable it with `forecast_sensor: false` to suppress the entity.

- **State:** `import_eur_per_kwh` of the first (nearest-future) step, rounded to 4 decimal places
- **Unit:** `EUR/kWh` — no HA `device_class` (non-standard unit)
- **Attributes:** `forecast` key containing the full array. Each step: `import` (EUR/kWh, 4 dp), `export` (EUR/kWh, 4 dp), `c` (confidence, 2 dp), `ts`.
- **Enabled by default:** `true`

Example `apexcharts-card` transform to plot import price over time:

```yaml
- entity: sensor.nordpool_prices_forecast
  attribute: forecast
  transform: "return x.map(s => [new Date(s.ts).getTime(), s.import])"
```
