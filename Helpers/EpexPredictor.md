# EpexPredictor — Day-Ahead Price Prediction Fetcher

The epexpredictor_prices helper fetches EPEX day-ahead spot price predictions from the [EpexPredictor API](https://epexpredictor.batzill.com) and publishes them in mimirheim's expected JSON format. It runs on demand (triggered by an MQTT message) rather than on a fixed schedule, so it can be combined with any scheduler.

Full auto-generated field reference: [Config-EpexPredictor](Config-EpexPredictor)

---

## This is a modeled source — combine it with a real day-ahead source

EpexPredictor is explicitly a modeled forecast, not a guaranteed source. Its own documentation states there are no guarantees on the availability or correctness of the data. Its response carries a `knownUntil` timestamp marking where real EPEX auction results (relayed from energy-charts.info / ENTSO-E) end and the model's own predicted tail — currently about a week — begins.

Use this helper to **extend** the mimirheim price horizon past what your real day-ahead source (Nordpool, a supplier feed) already covers, not to replace that source. mimirheim's `inputs.prices` accepts a list of topics and merges them per step by whichever source reports the highest confidence for that step — pairing EpexPredictor with Nordpool is exactly the scenario this list was built for.

Its default `output_topic` is the same canonical `mimir/input/prices` topic Nordpool defaults to. **If you run both helpers together, set one of the two `output_topic` values explicitly** so they land on separate entries of `inputs.prices`.

---

## What it does

1. Subscribes to `trigger_topic`.
2. On trigger: fetches the current EPEX day-ahead prediction for the configured area.
3. Applies `import_formula` and `export_formula` to convert raw predicted prices to all-in prices.
4. Assigns a confidence value to every step based on the fetch-time decay bands (see below).
5. Publishes a JSON array of timestamped steps to `output_topic` (retained).
6. Optionally publishes to `mimir_trigger_topic` to start a mimirheim solve immediately.

The payload format is identical to the Nordpool helper's:

```json
[
  {
    "ts": "2026-09-10T09:00:00+00:00",
    "import_eur_per_kwh": 0.213450,
    "export_eur_per_kwh": 0.213450,
    "confidence": 0.90
  }
]
```

All timestamps are UTC. Unlike Nordpool, `confidence` is not always `1.0` — see the design below.

---

## Confidence decay is anchored to fetch time

Every step's confidence depends on how many hours ahead of the fetch it lies, using the same envelope as the open-meteo PV helper:

| Horizon | Default confidence |
|---|---|
| 0-6 h ahead | 0.90 |
| 6-24 h ahead | 0.75 |
| 24-48 h ahead | 0.55 |
| 48+ h ahead | 0.35 |

This is deliberate and applies uniformly, **regardless** of whether a step falls inside the API's `knownUntil` window (real auction data) or its predicted tail. The consequence: a step within `knownUntil` gets the same confidence penalty as a step in the predicted tail at the same horizon distance, even though the former is factually as reliable as Nordpool's own output at that step.

### Treating the real portion as confirmed: `known_until_confidence`

`confidence_decay.known_until_confidence` addresses this without abandoning the fetch-time anchor. When set, it overrides the decay-band result for any step **at or before** `knownUntil` with a single fixed value. Steps after `knownUntil` always use the normal bands, unaffected.

Left at its default `null`, behaviour is exactly the fetch-time-only design above — the bands apply uniformly, including to real data.

Set it to `1.0` to match Nordpool's constant `confidence: 1.0` for confirmed day-ahead prices, so this helper's real steps compete on equal footing with Nordpool in the multi-source merge instead of being structurally outranked on every step where both sources report a price.

```yaml
confidence_decay:
  hours_0_to_6: 0.90
  hours_6_to_24: 0.75
  hours_24_to_48: 0.55
  hours_48_plus: 0.35
  known_until_confidence: 1.0   # trust the real portion of this feed like Nordpool
```

---

## Area codes

EpexPredictor supports a fixed set of bidding zones:

| Country/zone | Code |
|---|---|
| Germany/Austria/Luxembourg | `DE` |
| Austria | `AT` |
| Belgium | `BE` |
| Netherlands | `NL` |
| Sweden | `SE1`, `SE2`, `SE3`, `SE4` |
| Denmark | `DK1`, `DK2` |
| Spain | `ES` |
| Portugal | `PT` |

An area outside this set is rejected at config load time rather than surfacing as an API error at the first fetch.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-epexpredictor

trigger_topic: epexpredictor/trigger
output_topic: mimir/input/prices/epexpredictor   # distinct from Nordpool's

epexpredictor:
  area: NL
  horizon_hours: 72
  import_formula: "price"
  export_formula: "price"

confidence_decay:
  known_until_confidence: 1.0

mimir_topic_prefix: mimir
signal_mimir: true
# mimir_trigger_topic defaults to: mimir/input/trigger

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM EpexPredictor"

stats_topic: mimirheim-helpers/stats/epexpredictor
```

---

## Pricing formulas

Same mechanism as the Nordpool helper: `import_formula` and `export_formula` are Python expressions evaluated per step, with two variables available — `price` (predicted EUR/kWh) and `ts` (UTC datetime). See [Helpers/Nordpool](Nordpool) for formula examples; they apply unchanged here.

---

## When to run it

Because EpexPredictor's predicted tail changes as new model runs come in, triggering a few times a day (e.g. alongside your Nordpool schedule) keeps the extended horizon reasonably fresh. There is no fixed publication time to align with, unlike Nordpool's day-ahead auction close.

---

## Self-hosting

EpexPredictor is open source and its own documentation invites self-hosting. Set `epexpredictor.base_url` to point at your own instance instead of the public `https://epexpredictor.batzill.com`.
