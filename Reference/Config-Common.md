# Shared Helper Configuration — Reference

Auto-generated from `helper_common/config.py`. These models are shared by all mimirheim helper tools.

See [Helpers/Common](../Helpers/Common) for the narrative guide.

## `MqttConfig`

MQTT broker connection parameters, shared by all mimirheim input helper daemons.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | `str` | *(required)* | Broker hostname or IP address. |
| `port` | `int` | `1883` | Broker TCP port. |
| `client_id` | `str` | *(required)* | MQTT client identifier. |
| `username` | `str | None` | `None` | Broker username. |
| `password` | `str | None` | `None` | Broker password. |
| `tls_allow_insecure` | `bool` | `False` | Enable TLS without verifying the broker certificate. |

## `HomeAssistantConfig`

Home Assistant MQTT discovery settings for a helper tool.

When ``enabled`` is True, the daemon publishes a retained discovery payload
to ``{discovery_prefix}/button/{tool_name}/config`` on every broker connect
and whenever HA's birth message (``homeassistant/status = online``) is
received. This creates a button entity in HA that triggers the tool on press.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` | Enable HA MQTT discovery. |
| `discovery_prefix` | `str` | `'homeassistant'` | HA MQTT discovery topic prefix. |
| `device_name` | `str` | `''` | Display name for the HA device. Defaults to tool name. |
