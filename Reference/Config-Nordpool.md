# nordpool — Configuration Reference

Auto-generated from `nordpool/config.py`. See [Helpers/Nordpool](../Helpers/Nordpool) for the guide.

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
| `area` | `str` | *(required)* |  |
| `import_formula` | `str` | `_DEFAULT_IMPORT_FORMULA` | Python expression for the all-in import price in EUR/kWh. Available variables: ``price`` (raw spot, EUR/kWh), ``ts`` (datetime, UTC). |
| `export_formula` | `str` | `_DEFAULT_EXPORT_FORMULA` | Python expression for the net export price in EUR/kWh. Available variables: ``price`` (raw spot, EUR/kWh), ``ts`` (datetime, UTC). |

## `NordpoolConfig`

Root configuration for the nordpool price fetcher daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* |  |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default output and trigger topics. |
| `trigger_topic` | `str` | *(required)* |  |
| `output_topic` | `str | None` | `None` | MQTT topic for the retained price payload. Defaults to '{mimir_topic_prefix}/input/prices' when not set. |
| `nordpool` | `NordpoolApiConfig` | *(required)* |  |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | Optional Home Assistant MQTT discovery settings. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
| `signal_mimir` | `bool` | `False` |  |
| `mimir_trigger_topic` | `str | None` | `None` |  |
