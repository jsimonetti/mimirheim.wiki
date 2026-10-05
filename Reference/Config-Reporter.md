# reporter — Configuration Reference

Auto-generated from `reporter/config.py`. See [Reporter](Reporter) for the guide.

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
| `household_enabled` | `bool` | `True` | Also write the layperson 'household' view (household.html), a single stable page refreshed each solve. Default on. |

## `ReporterConfig`

Root configuration model for the mimirheim-reporter daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection parameters. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive the default notify_topic. |
| `reporting` | `ReporterReportingSection` | *(required)* | Reporting paths and retention settings. |
