# nordpool — Configuration Reference

Auto-generated from `nordpool/config.py`. See [Nordpool](Nordpool) for the guide.

## `NordpoolApiConfig`

Nordpool-specific fetch and pricing parameters.

The import and export prices are computed by evaluating user-supplied
Python expression strings. Each expression may reference:

- ``price``: the raw Nordpool spot price in EUR/kWh for that step.
- ``ts``: the step start time as a UTC-aware ``datetime`` object.

This allows any supplier pricing scheme to be expressed without code
changes. For example, the Dutch Tibber all-in import price is::

    ((price + 0.09161) * 1.21) + 0.0248

By default both formulas pass the raw spot price through unchanged.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `area` | `Literal[_AREA_CODES]` | *(required)* | Nordpool price area code (e.g. 'NO2', 'NL', 'SE3'). |
| `import_formula` | `str` | `_DEFAULT_IMPORT_FORMULA` | Python expression for the all-in import price in EUR/kWh. Available variables: ``price`` (raw spot, EUR/kWh), ``ts`` (datetime, UTC). |
| `export_formula` | `str` | `_DEFAULT_EXPORT_FORMULA` | Python expression for the net export price in EUR/kWh. Available variables: ``price`` (raw spot, EUR/kWh), ``ts`` (datetime, UTC). |
| `price_interval` | `Literal['hourly', 'quarter_hourly']` | `_DEFAULT_PRICE_INTERVAL` | Length of one published price step. 'quarter_hourly' (default) publishes the raw Nordpool market time unit unchanged; 'hourly' averages each clock hour into a single step, matching suppliers that bill one dynamic price per hour. |

## `NordpoolConfig`

Root configuration for the nordpool price fetcher daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/prices/trigger'. |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained price payload. Defaults to '{mimir_topic_prefix}/input/prices' when not set. |
| `nordpool` | `NordpoolApiConfig` | *(required)* | Nordpool API and pricing formula parameters. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after publishing prices. |
| `mimir_trigger_topic` | `str | None` | `None` | Topic to trigger mimirheim. Derived from mimir_topic_prefix when not set. |
