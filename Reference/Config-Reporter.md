# reporter — Configuration Reference

Auto-generated from `reporter/config.py`. See [Helpers/Reporter](../Helpers/Reporter) for the guide.

## `ChartPublishingConfig`

Configuration for MQTT chart data publishing.

Controls whether the reporter publishes apex-charts-compatible series
data and summary statistics after each report render. Both topics are
independent; either or both may be set.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `chart_topic` | `str | None` | `None` | MQTT topic for the time-series chart data payload. |
| `summary_topic` | `str | None` | `None` | MQTT topic for the scalar economic summary payload. |
| `max_payload_bytes` | `int` | `65536` | Maximum serialised payload size in bytes. 0 = unlimited. |

## `ReporterDiscoveryConfig`

HA MQTT discovery settings for the reporter daemon.

When enabled, discovery payloads are published using the HA MQTT device
JSON format (homeassistant/device/{device_id}/config). Requires HA 2024.2
or later.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `False` |  |
| `discovery_prefix` | `str` | `'homeassistant'` |  |
| `device_id` | `str | None` | `None` |  |
| `device_name` | `str` | `'mimirheim Reporter'` |  |

## `ReporterReportingSection`

Reporting-specific paths and retention settings for the reporter daemon.

This section points the reporter to the dump directory shared with mimirheim
and to the directory where HTML reports are written.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `dump_dir` | `Path` | *(required)* | Shared dump directory (read by reporter). |
| `output_dir` | `Path` | *(required)* | Directory to write HTML reports into. |
| `max_reports` | `int` | `100` | Maximum retained HTML reports. 0 = unlimited. |
| `notify_topic` | `str | None` | `None` | MQTT topic to subscribe to for dump-available notifications. |

## `ReporterConfig`

Root configuration model for the mimirheim-reporter daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection parameters. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive the default notify_topic. |
| `reporting` | `ReporterReportingSection` | *(required)* | Reporting paths and retention settings. |
| `chart_publishing` | `ChartPublishingConfig` | `factory: ChartPublishingConfig` | MQTT publishing of apex-charts-compatible chart and summary data. |
| `ha_discovery` | `ReporterDiscoveryConfig | None` | `None` | HA MQTT discovery for chart and summary sensors. |
