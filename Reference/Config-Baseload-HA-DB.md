# baseload_ha_db — Configuration Reference

Auto-generated from `baseload_ha_db/config.py`. See [Baseload-HA-DB](Baseload-HA-DB) for the guide.

## `EntityConfig`

A single sensor entity with optional unit override and outlier detection settings.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `entity_id` | `str` | *(required)* | Home Assistant entity ID. |
| `unit` | `Optional[Literal['W', 'kW', 'MW', 'GW', 'Wh', 'kWh', 'MWh']]` | `None` | Unit override. When set, this value is used instead of the unit recorded in statistics_meta. Omit to auto-detect from the database. |
| `outlier_factor` | `float` | `10.0` | Threshold multiplier for P99-based outlier detection. Readings exceeding P99_effective * outlier_factor are dropped. Default 10.0 gives an order-of-magnitude margin for residential sensors. |

## `HaConfig`

Home Assistant recorder database connection and entity configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `db_url` | `str` | *(required)* | SQLAlchemy database URL pointing to the HA recorder database. |
| `sum_entities` | `list[EntityConfig]` | *(required)* |  |
| `subtract_entities` | `list[EntityConfig]` | `factory: list` |  |
| `lookback_days` | `int` | `7` |  |
| `lookback_decay` | `float` | `1.0` |  |
| `horizon_hours` | `int` | `48` |  |

## `BaseloadConfig`

Root configuration for the homeassistant_db baseload daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `mimir_static_load_name` | `str` | `'base_load'` | mimirheim static_loads device name. Used to derive the default output_topic. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/baseload/trigger'. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained baseload forecast payload. Defaults to '{mimir_topic_prefix}/input/baseload/{mimir_static_load_name}/forecast'. |
| `homeassistant` | `HaConfig` | *(required)* | HA recorder database connection and entity configuration. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after publishing the forecast. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Derives from mimir_topic_prefix when not set. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
