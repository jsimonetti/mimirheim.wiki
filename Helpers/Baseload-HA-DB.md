# Baseload — Home Assistant Database

The baseload_ha_db helper is functionally identical to [Baseload HA](Baseload-HA) but fetches historical power data directly from the Home Assistant SQLAlchemy recorder database rather than via the HA REST API. It is more efficient for large lookback windows and does not require a Long-Lived Access Token.

Full auto-generated field reference: [Config-Baseload-HA-DB](Config-Baseload-HA-DB)

You can configure and enable this helper from the browser UI instead of editing YAML directly — see [Helpers/Config-Editor](Config-Editor) for setup instructions. Select "Home Assistant database" in the Baseload variant selector.

---

## When to use it instead of Baseload HA

| Criterion | Baseload HA (API) | Baseload HA DB (direct) |
|-----------|------------------|------------------------|
| Requires Long-Lived Access Token | Yes | No |
| Requires database access | No | Yes |
| Performance for large lookbacks | Slower (HTTP paging) | Fast (SQL aggregate query) |
| Supported databases | HA recorder (SQLite, Postgres, MariaDB) | Same |
| Configuration complexity | Low | Low–medium (need DB URL) |

Prefer baseload_ha_db when:
- You run mimirheim in the same Docker network as Home Assistant and can mount the SQLite database file as a Docker volume.
- You want 14+ days of lookback without significant HTTP overhead.
- You prefer not to create a Long-Lived Access Token.

Prefer baseload_ha (API) when:
- Direct database access is not possible (e.g. remote HA installation).
- You do not want to mount the database file outside the HA container.

---

## Database URL

The `db_url` is a SQLAlchemy database URL. Three database backends are supported:

### SQLite (default for most Raspberry Pi / NUC installations)

```yaml
homeassistant:
  db_url: "sqlite:////config/home-assistant_v2.db"
```

Note the four slashes: three for the protocol (`sqlite:///`) and one for the absolute path.

The HA SQLite database is typically at `/config/home-assistant_v2.db` inside the HA container (or `/homeassistant/home-assistant_v2.db` on some Supervised setups). Mount it read-only as a Docker volume:

```yaml
# docker-compose.yaml
services:
  baseload_ha_db:
    volumes:
      - /path/to/ha/config/home-assistant_v2.db:/ha_db.db:ro
```

Then set:

```yaml
homeassistant:
  db_url: "sqlite:////ha_db.db"
```

**Important**: SQLite allows multiple readers but only one writer. Mounting the file read-only prevents accidental writes.

### PostgreSQL

```yaml
homeassistant:
  db_url: "postgresql+psycopg2://user:password@db-host/homeassistant"
```

Requires `psycopg2-binary` installed in the helper container.

### MariaDB / MySQL

```yaml
homeassistant:
  db_url: "mysql+pymysql://user:password@db-host/homeassistant"
```

Requires `pymysql` installed in the helper container.

---

## Entity configuration

Identical to [Baseload HA](Baseload-HA#entity-configuration):

```yaml
homeassistant:
  db_url: "sqlite:////ha_db.db"
  sum_entities:
    - entity_id: sensor.total_house_power
      unit: W
  subtract_entities:
    - entity_id: sensor.home_battery_power
      unit: W
  lookback_days: 14
  lookback_decay: 2.0
  horizon_hours: 48
```

See [Baseload HA — Entity configuration](Baseload-HA#entity-configuration) for a full explanation of why `subtract_entities` matters.

---

## Configuration example

```yaml
mqtt:
  host: localhost
  port: 1883
  client_id: mimir-baseload-ha-db

mimir_topic_prefix: mimir
mimir_static_load_name: base_load

trigger_topic: baseload/trigger

homeassistant:
  db_url: "sqlite:////ha_db.db"
  sum_entities:
    - entity_id: sensor.total_house_power
      unit: W
  subtract_entities:
    - entity_id: sensor.home_battery_power
      unit: W
    - entity_id: sensor.ev_charger_power
      unit: W
  lookback_days: 14
  lookback_decay: 2.0
  horizon_hours: 48

signal_mimir: false

ha_discovery:
  enabled: true
  device_name: "MIMIRHEIM Baseload DB"
```

---

## Derived topics

With `mimir_topic_prefix: mimir` and `mimir_static_load_name: base_load`:

| Config field | Derived topic |
|-------------|--------------|
| `output_topic` | `mimir/input/baseload/base_load/forecast` |
| `mimir_trigger_topic` | `mimir/input/trigger` |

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
