# scheduler — Configuration Reference

Auto-generated from `scheduler/config.py`. See [Helpers/Scheduler](../Helpers/Scheduler) for the guide.

## `SchedulerConfig`

Top-level configuration for the mimirheim scheduler daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection parameters. |
| `schedules` | `list[dict[str, str]]` | *(required)* | List of schedule entries. Each entry is a single-key dict: {cron_expression: mqtt_topic}. |
