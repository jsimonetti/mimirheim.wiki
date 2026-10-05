# zonneplan_prices — Configuration Reference

Auto-generated from `zonneplan_prices/config.py`. See [Zonneplan](Zonneplan) for the guide.

## `ZonneplanApiConfig`

Zonneplan-specific fetch and pricing parameters.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `email` | `str | None` | `None` | Email address registered with the Zonneplan account. Required for first-time authentication. When absent and no token file exists, the daemon logs an error and skips the cycle. |
| `token_file` | `str` | `'zonneplan_token.json'` | Path to the JSON file where OAuth tokens are persisted between restarts. Must be on a Docker volume to survive container restarts. |
| `import_formula` | `str` | `_DEFAULT_IMPORT_FORMULA` | Python expression for the all-in import price in EUR/kWh. Available variables: ``price`` (all-in incl. tax, EUR/kWh), ``price_excl_tax`` (excl. tax, EUR/kWh), ``ts`` (datetime, UTC). |
| `export_formula` | `str` | `_DEFAULT_EXPORT_FORMULA` | Python expression for the net export price in EUR/kWh. Same variables available as import_formula. Defaults to price_excl_tax. |
| `price_interval` | `Literal['hourly', 'quarter_hourly']` | `'hourly'` | Price data resolution requested from Zonneplan. 'hourly' matches current dynamic pricing; 'quarter_hourly' requests 15-minute prices once available on the account. |

## `ZonneplanPricesConfig`

Root configuration for the zonneplan_prices daemon.

Mirrors NordpoolConfig in structure so that HelperDaemon's autodiscovery
and stats machinery works without any changes to the base class.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/prices/trigger'. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained price payload. Defaults to '{mimir_topic_prefix}/input/prices' when not set. |
| `zonneplan` | `ZonneplanApiConfig` | *(required)* | Zonneplan API and pricing formula parameters. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after publishing prices. |
| `mimir_trigger_topic` | `str | None` | `None` | Topic to trigger mimirheim. Derived from mimir_topic_prefix when not set. |
