# epexpredictor_prices — Configuration Reference

Auto-generated from `epexpredictor_prices/config.py`. See [EpexPredictor](EpexPredictor) for the guide.

## `EpexPredictorApiConfig`

EpexPredictor-specific fetch and pricing parameters.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `area` | `_AREA_CODES` | `...` |  |
| `base_url` | `str` | `'https://epexpredictor.batzill.com'` | API base URL. Change for a self-hosted EpexPredictor instance. |
| `horizon_hours` | `int` | `_DEFAULT_HORIZON_HOURS` |  |
| `import_formula` | `str` | `_DEFAULT_IMPORT_FORMULA` |  |
| `export_formula` | `str` | `_DEFAULT_EXPORT_FORMULA` |  |
| `price_interval` | `Literal['hourly', 'quarter_hourly']` | `_DEFAULT_PRICE_INTERVAL` |  |

## `ConfidenceDecayConfig`

Confidence values assigned to forecast steps by how far ahead they are.

The four band fields have identical shape and identical starting
defaults to the open-meteo PV helper's ``ConfidenceDecayConfig``, per
explicit instruction: these numbers describe how much a
day-or-more-ahead forecast can generally be trusted, not anything
specific to weather or price. Anchored to fetch time, not to the API's
own ``knownUntil`` real/predicted boundary (see the plan's Purpose
section for the reasoning). ``known_until_confidence`` is an addition
specific to this helper, with no PV equivalent, layered on top of that
base mechanism.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hours_0_to_6` | `float` | `0.9` |  |
| `hours_6_to_24` | `float` | `0.75` |  |
| `hours_24_to_48` | `float` | `0.55` |  |
| `hours_48_plus` | `float` | `0.35` |  |
| `known_until_confidence` | `float | None` | `None` | Overrides the confidence of every step at or before the API's knownUntil timestamp with this fixed value. Null (default) applies the decay bands uniformly, including to real data. |

## `EpexPredictorPricesConfig`

Root configuration for the epexpredictor_prices daemon.

Mirrors NordpoolConfig in every structural respect so HelperDaemon's
autodiscovery and stats machinery works unchanged.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* |  |
| `mimir_topic_prefix` | `str` | `'mimir'` |  |
| `trigger_topic` | `str | None` | `None` |  |
| `output_topic` | `str | None` | `None` |  |
| `epexpredictor` | `EpexPredictorApiConfig` | *(required)* |  |
| `confidence_decay` | `ConfidenceDecayConfig` | `factory: ConfidenceDecayConfig` |  |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` |  |
| `stats_topic` | `str | None` | `None` |  |
| `signal_mimir` | `bool` | `False` |  |
| `mimir_trigger_topic` | `str | None` | `None` |  |
