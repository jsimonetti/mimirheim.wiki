# baseload_ha — Configuration Reference

Auto-generated from `baseload_ha/config.py`. See [Baseload-HA](Baseload-HA) for the guide.

## `EntityConfig`

A single power sensor entity and the unit it reports in.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `entity_id` | `str` | *(required)* | Home Assistant entity ID. |
| `unit` | `Literal['W', 'kW']` | *(required)* | Power unit reported by this entity. |

## `HaConfig`

Home Assistant connection and entity configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | `str` | *(required)* | Base URL of the HA instance including scheme and port. |
| `token` | `str` | *(required)* | Long-Lived Access Token generated in HA. |
| `sum_entities` | `list[EntityConfig]` | *(required)* |  |
| `subtract_entities` | `list[EntityConfig]` | `factory: list` |  |
| `lookback_days` | `int` | `7` |  |
| `lookback_decay` | `float` | `1.0` |  |
| `horizon_hours` | `int` | `48` |  |

## `BaseloadConfig`

Root configuration for the homeassistant baseload daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `mimir_static_load_name` | `str` | `'base_load'` | mimirheim static_loads device name. Used to derive the default output_topic. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/baseload/trigger'. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained baseload forecast payload. Defaults to '{mimir_topic_prefix}/input/baseload/{mimir_static_load_name}/forecast'. |
| `homeassistant` | `HaConfig` | *(required)* | HA connection and entity configuration. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after publishing the forecast. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Derives from mimir_topic_prefix when not set. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
