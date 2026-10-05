# pv_openmeteo (Open-Meteo) — Configuration Reference

Auto-generated from `pv_openmeteo/config.py`. See [PV-Open-Meteo](PV-Open-Meteo) for the guide.

## `OpenMeteoApiConfig`

Open-Meteo API parameters shared by every array.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `api_key` | `str | None` | `None` | Open-Meteo API key. Null = the free public endpoint. |
| `base_url` | `str` | `'https://api.open-meteo.com'` | API base URL. Change for a commercial or self-hosted endpoint. |
| `weather_model` | `str | None` | `None` | Open-Meteo weather model name. Null lets Open-Meteo choose per location. |
| `forecast_days` | `int` | `3` | Days of forecast to request, including today. |
| `past_hours` | `float` | `1.0` | Hours of already-elapsed forecast to keep in the payload. |

## `SiteConfig`

Geographic location of the installation.

Every plane inherits these coordinates unless it overrides them. Open-Meteo
resolves the local timezone from the coordinates, and the library rejects a
set of planes whose coordinates fall in different UTC offsets, so overrides
are meant for planes a few streets away, not a few time zones away.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `latitude` | `float` | *(required)* | Site latitude in decimal degrees. |
| `longitude` | `float` | *(required)* | Site longitude in decimal degrees. |

## `HorizonPoint`

One point on the skyline seen from the panels.

The horizon describes how high obstacles rise above the horizontal at a
given compass bearing. When the sun is below that elevation, the direct
beam is blocked and only diffuse light reaches the panels.

Note the different azimuth convention: horizon points use compass bearings
(0 = north, 90 = east, 180 = south, 270 = west), because that is how a
horizon survey is recorded and how the library interpolates it. Panel
azimuth uses the Open-Meteo convention (0 = south) instead.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `azimuth` | `float` | *(required)* | Compass bearing in degrees: 0 = north, 90 = east, 180 = south. |
| `elevation` | `float` | *(required)* | Obstacle elevation above the horizontal in degrees. |

## `PlaneConfig`

One coplanar group of modules within an array.

A plane is the unit the physics is computed on: all modules in it share a
tilt, an orientation, and a location, so a single tilted-irradiance series
describes them all. An east-west roof is two planes; a single-orientation
roof is one.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `label` | `str | None` | `None` | Optional plane name, used in log messages only. |
| `latitude` | `float | None` | `None` | Plane latitude. Defaults to the site latitude. |
| `longitude` | `float | None` | `None` | Plane longitude. Defaults to the site longitude. |
| `declination` | `float` | *(required)* | Panel tilt in degrees from horizontal. 0 = flat, 90 = vertical. |
| `azimuth` | `float` | *(required)* | Panel orientation in degrees from south: 0 = south, -90 = east, 90 = west. |
| `peak_power_kwp` | `float` | *(required)* | Nameplate DC power of this plane in kWp. |
| `inverter_kwp` | `float | None` | `None` | AC limit of this plane's own inverter in kW. Null = no per-plane limit. |
| `efficiency_factor` | `float` | `1.0` | Linear system efficiency: inverter, cabling, soiling, degradation. |
| `tracking` | `Literal['none', 'azimuth', 'tilt', 'dual']` | `'none'` | Axis tracking mode: none, azimuth, tilt, or dual. |
| `damping_morning` | `float` | `0.0` | Fraction of production removed at sunrise, tapering to none at solar noon. |
| `damping_evening` | `float` | `0.0` | Fraction of production removed at sunset, tapering from none at solar noon. |
| `max_snowcover_depth_cm` | `float` | `0.0` | Snow depth at which the plane produces nothing. 0 disables the correction. |
| `horizon` | `list[HorizonPoint] | None` | `None` | Skyline profile in ascending compass bearing. Null disables horizon shading. |
| `partial_shading` | `bool` | `False` | Credit diffuse light while the horizon blocks the direct beam. |

## `ArrayConfig`

One mimirheim PV array: the planes behind a single forecast topic.

An array corresponds to one entry under ``pv_arrays`` in the mimirheim
configuration, which is to say one thing the solver can curtail. Group
planes into an array when they are metered and controlled together, which
in practice means when they hang off the same inverter.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `output_topic` | `str | None` | `None` | MQTT topic for the forecast payload. Retained. Defaults to '{mimir_topic_prefix}/input/pv/{array_key}/forecast' when not set. |
| `inverter_kwp` | `float | None` | `None` | AC limit of the inverter shared by all planes in this array, in kW. |
| `planes` | `list[PlaneConfig]` | *(required)* | Coplanar module groups making up this array. |

## `ConfidenceDecayConfig`

Confidence values assigned to forecast steps by how far ahead they are.

Steps further in the future are less reliable. mimirheim never computes
decay itself; confidence is always supplied by whoever produces the
forecast, so the schedule lives here. The values are applied per step
based on the distance from the fetch time to the step timestamp.

Note what the solver does with them today: the objective weights each step
by ``SolveBundle.horizon_confidence``, which ``readiness.py`` sources from
the *price* steps alone. ``resample_power`` reduces a PV forecast to plain
power values, so these confidences go no further than the retained MQTT
payload: they do not reach the solve bundle, the debug dumps, or the
schedule. They are still worth setting correctly, because the input
contract asks for them and they become live the moment PV confidence is
folded into the weighting.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hours_0_to_6` | `float` | `0.9` | Confidence for steps 0-6 h ahead. |
| `hours_6_to_24` | `float` | `0.75` | Confidence for steps 6-24 h ahead. |
| `hours_24_to_48` | `float` | `0.55` | Confidence for steps 24-48 h ahead. |
| `hours_48_plus` | `float` | `0.35` | Confidence for steps 48+ h ahead. |

## `PvOpenMeteoConfig`

Top-level configuration for the pv_openmeteo daemon.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mqtt` | `MqttConfig` | *(required)* | MQTT broker connection settings. |
| `mimir_topic_prefix` | `str` | `'mimir'` | mimirheim mqtt.topic_prefix. Used to derive default array and trigger topics. |
| `trigger_topic` | `str | None` | `None` | MQTT topic that triggers a fetch cycle. Defaults to '{mimir_topic_prefix}/input/tools/pv/trigger'. |
| `open_meteo` | `OpenMeteoApiConfig` | `factory: OpenMeteoApiConfig` | Open-Meteo API configuration. |
| `site` | `SiteConfig` | *(required)* | Geographic location of the installation. |
| `arrays` | `dict[str, ArrayConfig]` | *(required)* | Named map of PV arrays, one per mimirheim pv_arrays device. |
| `confidence_decay` | `ConfidenceDecayConfig` | `factory: ConfidenceDecayConfig` | Per-band confidence values. Optional; defaults apply. |
| `signal_mimir` | `bool` | `False` | Publish to mimir_trigger_topic once per cycle in which an array was published. |
| `mimir_trigger_topic` | `str | None` | `None` | mimirheim trigger topic. Defaults to '{mimir_topic_prefix}/input/trigger'. |
| `ha_discovery` | `HomeAssistantConfig | None` | `None` | HA MQTT discovery configuration. |
| `stats_topic` | `str | None` | `None` | MQTT topic where per-cycle run statistics are published. |
