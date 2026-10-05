# pv_fetcher (forecast.solar) — Configuration Reference

Auto-generated from `pv_fetcher/config.py`. See [PV-Fetcher](PV-Fetcher) for the guide.

## `ForecastSolarApiConfig`

forecast.solar API parameters.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | `str | None` | `None` | forecast.solar API key. Null = free anonymous tier. |

## `ArrayConfig`

Configuration for one physical PV array.

The entry key in the ``arrays`` map serves two purposes: it is a log label
and, when ``output_topic`` is not set, it is treated as the mimirheim
``pv_arrays`` device name to derive the default output topic.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `output_topic` | `str | None` | `None` | MQTT topic for the forecast payload. Retained. Defaults to '{mimir_topic_prefix}/input/pv/{array_key}/forecast' when not set. |
| `latitude` | `float` | *(required)* | Site latitude in decimal degrees. |
| `longitude` | `float` | *(required)* | Site longitude in decimal degrees. |
| `declination` | `int` | *(required)* | Panel tilt in degrees from horizontal. 0 = flat, 90 = vertical. |
| `azimuth` | `int` | *(required)* | Panel azimuth: deviation from south in degrees. |
| `peak_power_kwp` | `float` | *(required)* | Array peak power in kWp. |

## `ConfidenceDecayConfig`

Confidence values assigned to forecast steps by how far ahead they are.

forecast.solar provides estimates up to several days ahead. Steps further
in the future are less reliable. These values are applied per step based
on the distance from the fetch time to the step timestamp.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hours_0_to_6` | `float` | `0.9` | Confidence for steps 0–6 h ahead. |
| `hours_6_to_24` | `float` | `0.75` | Confidence for steps 6–24 h ahead. |
| `hours_24_to_48` | `float` | `0.55` | Confidence for steps 24–48 h ahead. |
| `hours_48_plus` | `float` | `0.35` | Confidence for steps 48+ h ahead. |

## `PvFetcherConfig`

Top-level configuration for the pv_fetcher daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default array output and trigger topics. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/pv/trigger'. |
| `forecast_solar` | `ForecastSolarApiConfig` | `factory: ForecastSolarApiConfig` | forecast.solar API configuration. |
| `arrays` | `dict[str, ArrayConfig]` | *(required)* | Named map of PV array configurations. |
| `confidence_decay` | `ConfidenceDecayConfig` | `factory: ConfidenceDecayConfig` | Per-band confidence values. Optional; defaults apply. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic after all arrays are published. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Defaults to '{mimir_topic_prefix}/input/trigger'. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | HA MQTT discovery configuration. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
