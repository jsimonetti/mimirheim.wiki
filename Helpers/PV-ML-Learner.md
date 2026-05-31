# PV ML Learner

The pv_ml_learner helper trains a site-specific XGBoost model on your installation's measured PV production and uses it to generate high-accuracy PV generation forecasts. Unlike [pv_fetcher](PV-Fetcher), which uses a generic radiation model, the ML learner corrects for local shading, soiling, inverter clipping, and any other site-specific factors that affect actual production.

Full auto-generated field reference: [Config-PV-ML-Learner](Config-PV-ML-Learner)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Config-Editor](Config-Editor) for setup instructions.

---

## How it works

**Training** (triggered on demand, typically monthly):

1. Fetches historical KNMI weather observations for the configured station since the last training date.
2. Reads historical hourly PV production from the Home Assistant recorder database.
3. Trains a separate XGBoost model per PV array using a TimeSeriesSplit cross-validation grid search.
4. Serialises the model and metadata to disk.
5. Immediately runs an inference cycle.

**Inference** (triggered on demand, typically hourly):

1. Fetches a fresh Meteoserver hourly weather forecast.
2. Runs the stored model for each array over the forecast horizon.
3. Publishes the predicted kW values with appropriate confidence values to each array's MQTT topic.
4. Optionally signals mimirheim to re-solve.

---

## Data requirements

At least `min_months_required` (default: 12) distinct calendar months of production data are required to train. This is enforced by the training cycle — if insufficient history is available, training is skipped and the previous model is retained.

During the first year of operation, lower the threshold temporarily while data accumulates:

```yaml
training:
  min_months_required: 3   # lower during initial deployment
```

Restore to 12 after one full year of data.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-pv-ml-learner

mimir_topic_prefix: mimir

knmi:
  station_id: 260     # 260 = De Bilt. Use nearest station with Q, FH, T, RH data.

meteoserver:
  api_key: your-meteoserver-api-key
  latitude: 52.37
  longitude: 4.89
  forecast_horizon_hours: 48

homeassistant:
  db_url: sqlite:////config/home-assistant_v2.db   # SQLAlchemy URL; also supports postgresql+psycopg2:// and mysql+pymysql://

arrays:
  roof_pv:                    # key must match mimirheim pv_arrays key
    peak_power_kwp: 8.0
    sum_entity_ids:
      - sensor.solar_inverter_energy_production    # HA energy sensor (kWh)
    model_path: /data/models/roof_pv_model.joblib
    metadata_path: /data/models/roof_pv_metadata.json
    exclude_limiting_entity_ids: []   # omit or set binary sensor that indicates clipping

storage:
  db_path: /data/pv_learner.db   # shared SQLite for KNMI obs, forecasts, actuals

training:
  train_trigger_topic: pv_ml_learner/train
  inference_trigger_topic: pv_ml_learner/infer
  min_months_required: 12
  n_cv_splits: 5

signal_mimir: true

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM PV Learner"

stats_topic: mimirheim-helpers/stats/pv_ml_learner
```

---

## Scheduling

The train and infer triggers are separate topics, allowing them to be scheduled independently.

Example scheduler configuration (in `scheduler/config.yaml`):

```yaml
schedules:
  # Retrain monthly on the 1st at 02:00 UTC (long-running; do not schedule too frequently)
  - "0 2 1 * *": pv_ml_learner/train

  # Hourly inference at :10 past the hour
  - "10 * * * *": pv_ml_learner/infer
```

Training is CPU-intensive and may take several minutes. Inference is fast (< 1 second per array). Both are run in the foreground by the daemon — if a second train trigger arrives while training is running, it is queued.

---

## Inverter limiting

Some inverters clip production to a power limit (e.g. 70% rule in Germany). Training hours where the inverter was actively limiting production will systematically underestimate clear-sky yield. Use `exclude_limiting_entity_ids` to exclude those hours from the training dataset.

```yaml
arrays:
  roof_pv:
    peak_power_kwp: 8.0
    sum_entity_ids:
      - sensor.solar_energy
    model_path: /data/models/roof_pv.joblib
    metadata_path: /data/models/roof_pv_meta.json
    exclude_limiting_entity_ids:
      - binary_sensor.inverter_throttle_active   # 1 = clipping active
```

Any binary or numeric sensor that is truthy when limiting is active can be listed here. All matching hours are stripped from the training window.

---

## Multi-array installations

Each array has its own model, training dataset, and output topic. They share the KNMI observations and Meteoserver forecast database.

```yaml
arrays:
  east_roof:
    peak_power_kwp: 3.5
    sum_entity_ids:
      - sensor.east_inverter_energy
    model_path: /data/models/east_model.joblib
    metadata_path: /data/models/east_meta.json

  west_roof:
    peak_power_kwp: 4.5
    sum_entity_ids:
      - sensor.west_inverter_energy
    model_path: /data/models/west_model.joblib
    metadata_path: /data/models/west_meta.json
```

Array keys must match the keys in mimirheim's `pv_arrays` configuration.

---

## Hyperparameter tuning

The default XGBoost hyperparameter grid works well for most installations. Advanced users can expand the grid to search more combinations:

```yaml
training:
  train_trigger_topic: pv_ml_learner/train
  inference_trigger_topic: pv_ml_learner/infer
  hyperparams:
    n_estimators: [100, 200, 400]
    max_depth: [4, 5, 6]
    learning_rate: [0.05, 0.08, 0.10]
    subsample: [0.8, 0.9, 1.0]
    min_child_weight: [1, 3]
  n_cv_splits: 5
```

A larger grid significantly increases training time. The default single-value grid takes seconds; the above example would take minutes.

---

## Derived topics

With `mimir_topic_prefix: mimir` and array key `roof_pv`:

| Config field | Derived topic |
|-------------|--------------|
| Array `output_topic` (if not set) | `mimir/input/pv/roof_pv/forecast` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

---

## Home Assistant discovery

When `ha_discovery.enabled: true`, the daemon publishes MQTT discovery for a **single HA device** with two trigger buttons:

| Entity | Action |
|--------|--------|
| `{device_name} Train` | Full training cycle (CPU-intensive, takes minutes) |
| `{device_name} Infer` | Inference-only cycle (< 1 second per array) |

Both buttons share the same device card in HA, identified by `pv_ml_learner`. Each button's entity path uses its own `tool_name` (`pv_ml_learner_train` / `pv_ml_learner_infer`), so they remain independently addressable.

```yaml
ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM PV Learner"   # shown as the device card name
```

Stats sensors (last run timestamp, duration, horizon, exit message) are published per-button when `stats_topic` is set — train and infer each get their own set of four diagnostic entities under the shared device.

---

## Home Assistant forecast sensors

Set `ha_discovery.forecast_sensor: true` to publish one forecast sensor entity per configured array. Each sensor shows the current next-step forecast power for that array and exposes the full forecast array as JSON attributes.

- **Entity name:** `{array_key_title_cased} Forecast` (one entity per array, grouped under the shared pv_ml_learner device card)
- **State:** `kw` of the first (nearest-future) step, rounded to 3 decimal places
- **Unit:** `kW` / `device_class: power`
- **State topic / attributes topic:** each array's `output_topic`
- **Attribute key:** `forecast` — the full array wrapped as `{"forecast": [...]}`
- **Enabled by default:** `true`

For example, an array keyed `dak` produces an entity named **"Dak Forecast"** on the **"{device_name}"** device card. Reference the full forecast in `apexcharts-card`:

```yaml
- entity: sensor.mimirheim_pv_learner_dak_forecast
  attribute: forecast
  transform: "return x.map(s => s.kw)"
```

```yaml
ha_discovery:
  enabled: true
  forecast_sensor: true
```

**Note:** If an array is later removed from config, its HA discovery topic remains on the broker as a stale entry until manually deleted with an MQTT client.
