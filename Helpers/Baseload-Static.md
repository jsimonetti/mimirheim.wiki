# Baseload — Static Profile

The baseload_static helper publishes a fixed repeating load profile as mimirheim's static load forecast. It is the simplest baseload source: the profile is defined directly in the config file as a list of power values in kW.

Full auto-generated field reference: [Config-Baseload-Static](Config-Baseload-Static)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions. Select "Static profile" in the Baseload variant selector.

---

## What it does

1. Subscribes to `trigger_topic`.
2. On trigger: generates a forecast by repeating the configured profile for `horizon_hours` hours, starting from the current UTC wall-clock hour.
3. Publishes a JSON array of timestamped power steps to `output_topic` (retained).
4. Optionally signals mimirheim to re-solve.

---

## When to use it

Use baseload_static when:

- You do not have a Home Assistant instance with historical power data, or
- Your household load is predictable enough that a fixed profile is accurate, or
- You are just getting started and want a simple baseline you can refine later.

For more accurate load forecasts derived from your actual consumption history, use [Baseload HA](Baseload-HA) or [Baseload HA DB](Baseload-HA-DB).

---

## Profile definition

### 24-value hourly profile

The most common configuration is 24 values — one per hour-of-day — applied cyclically. The index corresponds to the UTC hour (00:00 = index 0, 23:00 = index 23):

```yaml
baseload:
  profile_kw:
    - 0.35   # 00:00 UTC
    - 0.30   # 01:00 UTC
    - 0.28   # 02:00 UTC
    - 0.28   # 03:00 UTC
    - 0.30   # 04:00 UTC
    - 0.38   # 05:00 UTC
    - 0.55   # 06:00 UTC
    - 0.80   # 07:00 UTC
    - 0.72   # 08:00 UTC
    - 0.62   # 09:00 UTC
    - 0.58   # 10:00 UTC
    - 0.55   # 11:00 UTC
    - 0.60   # 12:00 UTC
    - 0.58   # 13:00 UTC
    - 0.55   # 14:00 UTC
    - 0.60   # 15:00 UTC
    - 0.68   # 16:00 UTC
    - 0.82   # 17:00 UTC
    - 0.90   # 18:00 UTC
    - 0.85   # 19:00 UTC
    - 0.75   # 20:00 UTC
    - 0.65   # 21:00 UTC
    - 0.55   # 22:00 UTC
    - 0.42   # 23:00 UTC
  horizon_hours: 48
```

The profile repeats cyclically: if the current time is 14:00 UTC and `horizon_hours: 48`, the forecast covers UTC hours 14, 15, 16, ..., 23, 0, 1, ..., 13, 14, ..., 13.

**Note**: profiles are indexed by UTC hour, not local time. If your household uses local time patterns, adjust the values to account for the UTC offset. For example, for the Netherlands (UTC+1 in winter, UTC+2 in summer), the morning peak occurs at index 5–6 (UTC) in winter.

### Per-weekday overrides

For profiles that differ by day of week, add `weekly_profiles_kw`:

```yaml
baseload:
  profile_kw:
    # Default weekday profile (24 values)
    - 0.35
    # ... (23 more values)

  weekly_profiles_kw:
    5:    # Saturday (5=Saturday, 6=Sunday, 0=Monday)
      - 0.40
      # ... (23 more values)
    6:    # Sunday
      - 0.45
      # ... (23 more values)

  horizon_hours: 48
```

When a step's weekday matches an entry in `weekly_profiles_kw`, that profile takes precedence. The default `profile_kw` is used for all other days. If `weekly_profiles_kw` covers all 7 days, `profile_kw` may be omitted.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-baseload-static

mimir_topic_prefix: mimir
mimir_static_load_name: base_load   # matches mimirheim static_loads key

trigger_topic: baseload/trigger

baseload:
  profile_kw:
    - 0.35  # ... (24 values)
  horizon_hours: 48

signal_mimir: false    # let the scheduler manage the trigger cycle

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM Baseload"
```

---

## Derived topics

With `mimir_topic_prefix: mimir` and `mimir_static_load_name: base_load`:

| Config field | Derived topic |
|-------------|--------------|
| `output_topic` | `mimir/input/baseload/base_load/forecast` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

The `output_topic` derivation uses both the topic prefix and the static load name, so they must match the corresponding keys in mimirheim's `static_loads` section.

---

## Home Assistant forecast sensor

Set `ha_discovery.forecast_sensor: true` to publish a sensor entity that shows the current next-step baseload power and exposes the full array as JSON attributes.

- **State:** `kw` of the first (nearest-future) step, rounded to 3 decimal places
- **Unit:** `kW` / `device_class: power`
- **Attributes:** full forecast array available via `apexcharts-card`
- **Enabled by default:** `true`

```yaml
ha_discovery:
  enabled: true
  forecast_sensor: true
```
