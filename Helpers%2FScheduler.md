# Scheduler

The scheduler helper publishes empty MQTT trigger messages on a cron schedule. It is purpose-built for orchestrating mimirheim's data refresh and solve cycles, replacing the need for a system-level cron job or complex HA automations.

Full auto-generated field reference: [Reference/Config-Scheduler](../Reference/Config-Scheduler)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions.

---

## What it does

1. Reads the `schedules` list from config.
2. On startup: connects to MQTT.
3. Fires each cron expression on its schedule (UTC timezone): publishes an empty message to the configured topic.
4. Runs until SIGTERM or SIGINT.

The cron expressions use the standard five-field POSIX format: `minute hour day-of-month month day-of-week`. All times are UTC.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-scheduler

schedules:
  # Fetch fresh prices at 13:30 UTC every day (Nordpool publishes tomorrow's prices ~13:00 CET)
  - "30 13 * * *": nordpool/trigger

  # Refresh PV forecast every hour at :05
  - "5 * * * *": pv_fetcher/trigger

  # Refresh baseload forecast every 6 hours
  - "0 */6 * * *": baseload/trigger

  # Trigger mimirheim to solve every 15 minutes
  - "*/15 * * * *": mimir/input/trigger
```

---

## Schedule format

Each entry in `schedules` is a single-key dict: the key is the cron expression, the value is the MQTT topic.

```yaml
schedules:
  - "cron_expression": mqtt_topic
```

The cron expression must be a valid five-field POSIX expression. Invalid expressions are rejected at startup with a clear error message.

### Common patterns

| Expression | Fires |
|-----------|-------|
| `*/15 * * * *` | Every 15 minutes |
| `0 * * * *` | Every hour on the hour |
| `5 * * * *` | Every hour at :05 |
| `30 13 * * *` | Daily at 13:30 UTC |
| `0 2 * * 1` | Every Monday at 02:00 UTC |
| `0 2 1 * *` | First day of each month at 02:00 UTC |

### Multiple topics at the same schedule

To publish to multiple topics at the same time, add two entries with the same cron expression:

```yaml
schedules:
  - "0 * * * *": nordpool/trigger
  - "0 * * * *": pv_fetcher/trigger
```

---

## Ordering and signal_mimir

The scheduler fires triggers independently. When multiple helpers have `signal_mimir: true` configured, each helper that completes a successful publish will itself trigger mimirheim. This provides "immediate" mimirheim solves after each data refresh without needing to manually sequence the scheduler.

The mimirheim trigger in `schedules` is a safety net — it ensures mimirheim solves even on cycles where no helper data changed.

### Recommended timing

The scheduler fires in order. A typical safe sequence for a 15-minute cycle:

1. `:00` — helpers refresh data (if scheduled)
2. `:05` — pv_fetcher fires (takes ~1–2 seconds to fetch and publish)
3. `:10` — mimirheim trigger fires (with fresh data now available)

Or combine with `signal_mimir: true` on each helper and only schedule a trailing mimirheim trigger as a fallback.

---

## Limitations

- The scheduler sends an empty retained message (no payload). The receiving daemon triggers on any message, regardless of content, so this is always sufficient.
- All schedules share one MQTT connection. There is no per-schedule connection configuration.
- The scheduler does not retry on connection failure. The standard `restart: unless-stopped` Docker restart policy ensures it reconnects when the broker becomes available.
