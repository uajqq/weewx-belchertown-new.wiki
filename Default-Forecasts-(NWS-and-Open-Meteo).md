# Default Forecasts (NWS and Open-Meteo)

New Belchertown v2.0 enables forecasts by default. The default provider is `nws`, and no API key is required for a basic forecast.

For locations covered by the U.S. National Weather Service, the skin uses `api.weather.gov` for forecast, current observation, and alert data. If NWS data is unavailable for a report cycle, the skin falls back to Open-Meteo.

Open-Meteo can also be selected directly and does not require an API key. When Open-Meteo alerts are enabled, the skin tries NWS alerts for the configured point first, then can fall back to MeteoAlarm if you configure a MeteoAlarm country, geocode, area, or feed URL.

## Minimal config

These are the v2.0 defaults, so you only need to add them if you want the config to be explicit:

```
[StdReport]
    [[Belchertown]]
        skin = Belchertown
        [[[Extras]]]
            forecast_enabled = 1
            forecast_provider = nws
```

Use Open-Meteo directly:

```
[StdReport]
    [[Belchertown]]
        [[[Extras]]]
            forecast_provider = open-meteo
```

The aliases `openmeteo` and `open_meteo` are also accepted, but `open-meteo` is the documented value.

## Location

By default, the forecast uses `[Station]` `latitude` and `longitude` from `weewx.conf`.

For NWS and Open-Meteo, `forecast_place` can override the station coordinates when set to `latitude,longitude`:

```
forecast_place = 42.223,-72.374
```

Named place strings are mainly for Xweather. Use coordinates for NWS and Open-Meteo.

## Common options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `forecast_enabled` | `1` | Enable or disable forecast generation. |
| `forecast_provider` | `"nws"` | Supported values: `nws`, `open-meteo`, `xweather`, `aeris`, and `pirateweather`. |
| `forecast_units` | `"us"` | Supported values: `us`, `si`, `ca`, and `uk2`. |
| `forecast_interval_hours` | `24` | Initial forecast interval shown in the browser. Supported values are `0`, `1`, `3`, and `24`; `0` hides forecast periods. |
| `forecast_lang` | `"en"` | Forecast language when the provider supports it. |
| `forecast_stale` | `3540` | Seconds before forecast data is refreshed. |
| `current_conditions_stale` | `3540` | Seconds before current-condition data is refreshed. |
| `nws_station_id` | `""` | Optional NWS observation station override, such as `KBOS`. Leave blank to use the station chosen from the NWS point metadata. |
| `forecast_alert_enabled` | `0` | Enable provider alert display. |
| `forecast_alert_limit` | `1` | Maximum number of alerts to show. |
| `forecast_show_daily_forecast_link` | `0` | Show a link beneath each daily forecast. |
| `forecast_daily_forecast_link` | `""` | External daily forecast URL. `YYYY`, `MM`, and `DD` are replaced for each forecast day. |
| `forecast_show_humidity_dewpoint` | `0` | `0` disables the extra line, `1` shows humidity, and `2` shows dew point when the selected provider has the data. |
| `current_conditions_timestamp_enabled` | `0` | Show the observation timestamp in the current-conditions area. |

## MeteoAlarm fallback

Use these only when you want Open-Meteo alert fallback through MeteoAlarm:

| Name | Default | Description |
| ---- | ------- | ----------- |
| `meteoalarm_geocode` | `""` | One or more MeteoAlarm geocode values to match. |
| `meteoalarm_country` | `""` | Country feed slug or country code used to choose the MeteoAlarm feed. |
| `meteoalarm_area` | `""` | One or more area names to match. |
| `meteoalarm_feed_url` | `""` | Full MeteoAlarm Atom feed URL. Overrides country-derived feed selection. |

## AQI and pollutants

Set `aqi_enabled = 1` to show AQI. In v2.0, AQI can come from Xweather when Xweather is selected, or from the Open-Meteo air-quality fallback for other providers when coordinates are available.

The chart system can also use forecast-backed pollutant observations when data is available:

* `aqi`
* `pm2_5`
* `pm10`
* `o3`
* `co`
* `no2`
* `so2`
