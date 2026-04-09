# baseload_ha — Configuration Reference

Auto-generated from `baseload_ha/config.py`. See [Helpers/Baseload-HA](../Helpers/Baseload-HA) for the guide.

## `EntityConfig`

A single power sensor entity and the unit it reports in.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `entity_id` | `str` | *(required)* |  |
| `unit` | `Literal['W', 'kW']` | *(required)* |  |

## `HaConfig`

Home Assistant connection and entity configuration.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | `str` | *(required)* |  |
| `token` | `str` | *(required)* |  |
| `sum_entities` | `list[EntityConfig]` | *(required)* |  |
| `subtract_entities` | `list[EntityConfig]` | `factory: list` |  |
| `lookback_days` | `int` | `7` |  |
| `lookback_decay` | `float` | `1.0` |  |
| `horizon_hours` | `int` | `48` |  |

## `BaseloadConfig`

Root configuration for the homeassistant baseload daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* |  |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `mimir_static_load_name` | `str` | `'base_load'` | mimirheim static_loads device name. Used to derive the default output_topic. |
| `trigger_topic` | `str` | *(required)* |  |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained baseload forecast payload. Defaults to '{mimir_topic_prefix}/input/baseload/{mimir_static_load_name}/forecast'. |
| `homeassistant` | `HaConfig` | *(required)* |  |
| `signal_mimir` | `bool` | `False` |  |
| `mimir_trigger_topic` | `str | None` | `None` |  |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` |  |
| `stats_topic` | `str | None` | `None` |  |
