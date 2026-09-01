# Default Forecasts (NWS and Open-Meteo)

New Belchertown v2.0 enables forecasts by default. The default provider is `nws`, and no API key is required for a basic forecast.

For locations covered by the U.S. National Weather Service, the skin uses `api.weather.gov` for forecast, current observation, and alert data. If NWS data is unavailable for a report cycle, the skin falls back to Open-Meteo.

Open-Meteo can also be selected directly and does not require an API key. When Open-Meteo alerts are enabled, the skin tries NWS alerts for the configured point first, then automatically falls back to MeteoAlarm when the Open-Meteo response identifies a supported MeteoAlarm country.

## Minimal config

These are the v2.0 defaults, so you only need to add them if you want the config to be explicit:

```
[StdReport]
    [[new-belchertown]]
        skin = new-belchertown
        [[[Extras]]]
            forecast_enabled = 1
            forecast_provider = nws
```

Use Open-Meteo directly:

```
[StdReport]
    [[new-belchertown]]
        [[[Extras]]]
            forecast_provider = open-meteo
```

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
| `forecast_provider` | `"nws"` | Exact supported values: `nws`, `open-meteo`, `xweather`, `aeris`, and `pirateweather`. Invalid values log a warning and fall back to `nws`. `aeris` is accepted as the Xweather compatibility value. |
| `forecast_units` | `"auto"` | `auto` maps WeeWX `[StdConvert] target_unit`: `US` to `us`, `METRIC` to `ca`, and `METRICWX` to `si`. Explicit `us`, `si`, `ca`, and `uk2` values are supported. |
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

MeteoAlarm fallback does not require extra config. Open-Meteo requests use `timezone=auto`, and New Belchertown uses the returned timezone metadata to choose the matching MeteoAlarm country feed for supported countries.

The fallback reads the whole country feed unless you add optional filters. Use these advanced options only when you need to override automatic country selection or narrow the returned alerts:

| Name | Default | Description |
| ---- | ------- | ----------- |
| `meteoalarm_geocode` | `""` | One or more MeteoAlarm geocode values to match. Also selects the country feed when `meteoalarm_country` is not set. |
| `meteoalarm_country` | `""` | Country feed slug or country code. Overrides automatic country selection. |
| `meteoalarm_area` | `""` | One or more area names to match. |
| `meteoalarm_feed_url` | `""` | Full MeteoAlarm Atom feed URL. Overrides all country-derived feed selection. |

## AQI and pollutants

Set `aqi_enabled = 1` to show AQI. The default `aqi_scale = "auto"` selects the scale from alert/forecast location data and then the station timezone: U.S. AQI, European AQI, Canada AQHI, or UK DAQI. If no location-specific scale can be resolved, it falls back to U.S. AQI. The selected scale and the location signal used are logged at INFO level.

For the U.S. and European scales, `aqi_source = "auto"` uses local archive observations first: `pm2_5_aqi` when available, then `pm2_5` converted to the selected scale. If no local AQI/PM2.5 value is available, the skin falls back to forecast-backed AQI. Canada AQHI and UK DAQI require their respective pollutant inputs, so they use forecast-backed pollutant data; `aqi_source = "local"` does not produce an AQI for those scales.

For NWS and Open-Meteo forecast configurations, forecast-backed AQI comes from Open-Meteo air-quality data when coordinates are available. If you want to ignore local PM2.5 readings and always use Open-Meteo AQI, set:

```
aqi_enabled = 1
aqi_source = "forecast"
```

Set `aqi_source = "local"` to require local archive AQI/PM2.5 and avoid provider AQI fallback.

The chart system can also use forecast-backed pollutant observations when data is available:

* `aqi`
* `pm2_5`
* `pm10`
* `o3`
* `co`
* `no2`
* `so2`
