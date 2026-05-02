# Running mimirheim as a Home Assistant Add-on

mimirheim is available as a native Home Assistant add-on. Running it this way has three main advantages over a standalone Docker container:

- **MQTT credentials are detected automatically** from the Mosquitto broker integration — no credentials in your YAML files.
- **Helpers are enabled and disabled from the HA add-on options panel** — no container management needed.
- **The config editor is served directly through HA ingress** — accessible from the HA sidebar without opening any extra ports.

---

## Installation

mimirheim is distributed as a custom add-on repository. To install it:

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Click the three-dot menu (top right) and choose **Repositories**.
3. Add the mimirheim repository URL and click **Add**.
4. Search for **mimirheim** in the store and click **Install**.

Two variants are available:

| Variant | Tag | When to use |
|---------|-----|-------------|
| **mimirheim** | Latest stable release | Production use |
| **mimirheim (edge)** | Built from `main` on every commit | Testing unreleased features |

---

## Requirements

The add-on declares a dependency on the **Mosquitto broker** integration (`mqtt:need`). HA will warn you if the integration is not active before you start the add-on. The Mosquitto broker add-on satisfies this requirement automatically.

---

## MQTT autodetection

When running as an add-on, you do **not** need to put MQTT credentials in your `mimirheim.yaml`. The add-on reads the broker host, port, username, password, and TLS setting directly from the HA Supervisor on startup and injects them as environment variables.

The environment variables (`MQTT_HOST`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_SSL`) override any values present in `mimirheim.yaml`. If you do specify MQTT fields in your YAML, they are ignored in favour of the Supervisor-provided values.

This means the `mqtt:` section of `mimirheim.yaml` can be as minimal as:

```yaml
mqtt:
  client_id: mimirheim
  topic_prefix: mimir
```

Host, port, and credentials are filled in automatically.

> If you run mimirheim against a broker other than the one registered with the HA Supervisor, set the MQTT fields explicitly in `mimirheim.yaml`. The environment override only applies when the Supervisor provides values.

---

## Enabling and disabling helpers

Each helper daemon has a toggle in the add-on **Configuration** tab. By default, only the config editor is enabled:

| Option | Default | Description |
|--------|---------|-------------|
| Enable Nordpool | off | Day-ahead price fetcher. Requires `nordpool.yaml`. |
| Enable PV Fetcher | off | Cloud PV forecast fetcher. Requires `pv-fetcher.yaml`. |
| Enable PV ML Learner | off | ML-based PV forecast trainer. Requires `pv-ml-learner.yaml`. |
| Enable Baseload (HA) | off | HA entity-based load forecast. Requires `baseload-ha.yaml`. |
| Enable Baseload (HA DB) | off | HA SQLite-based load forecast. Requires `baseload-ha-db.yaml`. |
| Enable Baseload (Static) | off | Static load forecast file. Requires `baseload-static.yaml`. |
| Enable Scheduler | off | Publishes the solve trigger on a schedule. Requires `scheduler.yaml`. |
| Enable Reporter | off | Publishes HTML energy reports. Requires `reporter.yaml`. |
| Enable Config Editor | **on** | Web-based YAML editor served via HA ingress. Starts without a config file — this is intentional for bootstrapping. |

When a toggle is turned off, the corresponding service inside the add-on is disabled immediately on the next restart. When turned on, the service starts — but only if the corresponding config file also exists. A missing config file is reported in the add-on log as `{helper}: /config/{helper}.yaml not found — service disabled`.

The config editor is the only exception: it starts without a config file. This is deliberate — it exists precisely to help you create those files in a bootstrap situation where nothing is configured yet.

---

## Configuration files

All YAML configuration files live in the add-on configuration directory, which HA mounts at `/config/` inside the container. This directory is accessible from outside the add-on:

- Via the **File Editor** or **Studio Code Server** add-on (browse to `addon_configs/mimirheim/`)
- Via Samba if you have the Samba share add-on installed

| File | Purpose |
|------|---------|
| `mimirheim.yaml` | Main solver config (required) |
| `nordpool.yaml` | Nordpool helper config |
| `pv-fetcher.yaml` | PV Fetcher helper config |
| `pv-ml-learner.yaml` | PV ML Learner helper config |
| `baseload-ha.yaml` | Baseload HA helper config |
| `baseload-ha-db.yaml` | Baseload HA DB helper config |
| `baseload-static.yaml` | Baseload Static helper config |
| `scheduler.yaml` | Scheduler helper config |
| `reporter.yaml` | Reporter helper config |
| `config-editor.yaml` | Config Editor helper config (optional — editor starts without it) |

The add-on ships example config files for every helper. On first start, check the add-on log — it names any missing required config files.

---

## Config editor (ingress)

When `Enable Config Editor` is on, the config editor is accessible directly from the HA sidebar or the **Open Web UI** button on the add-on page. It runs on port 8099 inside the container and is proxied through HA ingress — no extra ports are opened on your network, and authentication is handled by your HA session.

The config editor is restricted to the ingress proxy IP; it cannot be reached directly by LAN clients.

See [Config-Editor](Config-Editor) for details on using the editor.

---

## Direct access to the HA database (Baseload HA DB)

The `baseload-ha-db` helper reads historical energy consumption data directly from the HA SQLite database. This works because the add-on mounts the HA configuration directory read-only at `/homeassistant/` — no data export, no API calls, no separate integration.

This approach is unavailable when running mimirheim as a standalone container. In that case, use `baseload-ha` (which reads entity state history via the HA API) instead.

---

## Debug dumps

When `debug.dump_dir` is configured in `mimirheim.yaml`, solver input/output dumps are written to `/share/mimirheim/dumps/`. This maps to the HA shared directory, accessible via Samba at `\\<ha-ip>\share\mimirheim\dumps\`. No SSH access is needed to retrieve dumps.

Similarly, Reporter HTML output lands in `/share/mimirheim/reports/` and can be browsed over Samba.

---

## First-run sequence

On the very first start, `mimirheim.yaml` does not exist yet. The solver service handles this gracefully: it logs a warning, waits, and retries — so the add-on does not crash while you configure it. The recommended first-run sequence is:

1. Install the add-on but do not start it yet.
2. Enable only the helpers you need in the **Configuration** tab.
3. Start the add-on. The config editor starts immediately (no config file needed) — open it from the **Open Web UI** button or the HA sidebar.
4. Fill in at minimum: `mqtt.client_id`, `mqtt.topic_prefix`, `grid`, and at least one device.
5. Restart the add-on. The solver starts as soon as `mimirheim.yaml` is valid.

---

## Service architecture inside the add-on

The add-on uses [s6-overlay](https://github.com/just-containers/s6-overlay) to manage multiple processes within a single container. Each helper is a supervised long-running process. If a helper crashes, s6 restarts it automatically.

The startup order is:

1. **hassio-env** (oneshot) — reads MQTT credentials and helper toggle flags from the Supervisor; writes them to environment; creates `/share/mimirheim/` directories.
2. All other services start in parallel once `hassio-env` completes. Each service checks its enable flag and its config file before starting.

You can observe individual service health in the add-on **Log** tab. Each line is prefixed with the service name (e.g. `[nordpool]`).
