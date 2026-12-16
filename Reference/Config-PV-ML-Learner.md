# pv_ml_learner — Configuration Reference

Auto-generated from `pv_ml_learner/config.py`. See [PV-ML-Learner](PV-ML-Learner) for the guide.

## `OpenMeteoConfig`

Open-Meteo API parameters for weather history and forecasts.

Field names and semantics mirror ``pv_openmeteo``'s ``OpenMeteoApiConfig``
where the two overlap. Training reads archived model runs from the
Historical Forecast API at ``historical_base_url``; inference reads the
current forecast from ``base_url``.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | `str | None` | `None` | Open-Meteo API key. Null = the free public endpoint. |
| `base_url` | `str` | `'https://api.open-meteo.com'` | API base URL. Change for a commercial or self-hosted endpoint. |
| `historical_base_url` | `str` | `'https://historical-forecast-api.open-meteo.com'` | Historical Forecast API base URL, used for training data. |
| `weather_model` | `str | None` | `None` | Open-Meteo weather model name. Null lets Open-Meteo choose per location. |
| `forecast_horizon_hours` | `int` | `48` | Number of hourly forecast steps to use (1-384). |

## `SiteConfig`

Geographic location of the installation.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `latitude` | `float` | *(required)* | Site latitude in decimal degrees. |
| `longitude` | `float` | *(required)* | Site longitude in decimal degrees. |

## `HomeAssistantConfig`

Home Assistant database reader configuration.

Per-array entity IDs and limiting sensor lists are configured on each
ArrayConfig entry, not here. This model only holds the shared database
connection details.


        SQLite (most common for local HA installs):
            sqlite:////config/home-assistant_v2.db

        PostgreSQL (external HA database):
            postgresql+psycopg2://user:pass@host/homeassistant

        MariaDB / MySQL:
            mysql+pymysql://user:pass@host/homeassistant

        Note: bare filesystem paths (``/config/...``) are not accepted.
        The ``sqlite:///`` scheme prefix is required even for local files.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `db_url` | `str` | *(required)* | SQLAlchemy connection URL for the HA recorder database. Examples: sqlite:////config/home-assistant_v2.db, postgresql+psycopg2://user:pass@host/homeassistant, mysql+pymysql://user:pass@host/homeassistant. |

## `ArrayConfig`

Configuration for a single PV array.

Each array has its own production sensors, forecast output topic, and
model storage paths. Multiple arrays can be configured when the
installation has more than one inverter or independently metered array.

The entry key in the ``arrays`` map is the array identifier. It is used
in log messages, to key actuals rows in the database, and to derive the
default output topic matching the mimirheim ``pv_arrays`` device name.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `peak_power_kwp` | `float` | *(required)* | Installed PV peak power in kWp. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained forecast payload. Defaults to '{mimir_topic_prefix}/input/pv/{array_key}/forecast' when not set. |
| `sum_entity_ids` | `list[str]` | *(required)* | Entity IDs to sum for hourly PV production. |
| `model_path` | `str` | *(required)* | joblib model file path. |
| `metadata_path` | `str` | *(required)* | JSON metadata file path. |
| `exclude_limiting_entity_ids` | `list[str]` | `factory: list` | Binary/numeric sensors indicating active inverter limiting. Matching training hours are excluded from the dataset. |

## `StorageConfig`

Path for the shared persistent SQLite database.

Model and metadata paths are configured per-array in ArrayConfig.
The SQLite database (Open-Meteo weather history, forecast snapshots, and
all PV actuals keyed by array name) is shared across all arrays.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `db_path` | `str` | *(required)* | SQLite database path. |

## `HyperparamConfig`

XGBoost hyperparameter search grid.

Each field is a list of values to try in the TimeSeriesSplit grid search.
Remove the field (or omit the entire ``hyperparams`` block) to use the
default single-value grid.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `n_estimators` | `list[int]` | `[200]` |  |
| `max_depth` | `list[int]` | `[5]` |  |
| `learning_rate` | `list[float]` | `[0.08]` |  |
| `subsample` | `list[float]` | `[0.9]` |  |
| `min_child_weight` | `list[int]` | `[1]` |  |

## `TrainingConfig`

Model training and inference trigger configuration.

Training and inference are triggered by publishing any message to the
respective MQTT topics. Scheduling is the responsibility of the caller
(Home Assistant automation, external cron, Node-RED, etc.).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `train_trigger_topic` | `str | None` | `None` | MQTT topic that triggers a training run. Defaults to '{mimir_topic_prefix}/input/tools/pv_ml_learner/train'. |
| `inference_trigger_topic` | `str | None` | `None` | MQTT topic that triggers an inference run. Defaults to '{mimir_topic_prefix}/input/tools/pv_ml_learner/infer'. |
| `min_months_required` | `int` | `12` | Minimum distinct calendar months required to train. |
| `hyperparams` | `HyperparamConfig` | `factory: HyperparamConfig` | XGBoost grid search configuration. |
| `n_cv_splits` | `int` | `5` | Number of TimeSeriesSplit CV folds. |

## `PvLearnerConfig`

Top-level configuration for the pv_ml_learner daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default array output and trigger topics. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after each forecast cycle. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Defaults to '{mimir_topic_prefix}/input/trigger'. |
| `open_meteo` | `OpenMeteoConfig` | `factory: OpenMeteoConfig` | Open-Meteo API configuration for weather history and forecasts. |
| `site` | `SiteConfig` | *(required)* | Geographic location of the installation. |
| `homeassistant` | `HomeAssistantConfig` | *(required)* | Home Assistant database configuration. |
| `arrays` | `dict[str, ArrayConfig]` | *(required)* | Named map of PV array configurations. The key is used as the array identifier and mimirheim device name. |
| `storage` | `StorageConfig` | *(required)* | Shared SQLite storage configuration. |
| `training` | `TrainingConfig` | *(required)* | Training and inference trigger configuration. |
| `ha_discovery` | `HaDiscoveryConfig` | `factory: HaDiscoveryConfig` |  |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
