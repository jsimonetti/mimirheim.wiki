# baseload_static — Configuration Reference

Auto-generated from `baseload_static/config.py`. See [Baseload-Static](Baseload-Static) for the guide.

## `StaticBaseloadConfig`

Parameters that define the static load profile.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `profile_kw` | `list[float] | None` | `None` |  |
| `weekly_profiles_kw` | `dict[int, list[float]] | None` | `None` |  |
| `horizon_hours` | `int` | `48` |  |

## `BaseloadConfig`

Root configuration for the static baseload daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `mimir_static_load_name` | `str` | `'base_load'` | mimirheim static_loads device name. Used to derive the default output_topic. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a publish cycle. Defaults to '{mimir_topic_prefix}/input/tools/baseload/trigger'. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained baseload forecast payload. Defaults to '{mimir_topic_prefix}/input/baseload/{mimir_static_load_name}/forecast'. |
| `baseload` | `StaticBaseloadConfig` | *(required)* | Static load profile and horizon configuration. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after publishing the forecast. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Derives from mimir_topic_prefix when not set. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
