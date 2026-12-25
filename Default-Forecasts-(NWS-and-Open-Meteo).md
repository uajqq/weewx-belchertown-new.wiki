# Default Forecasts (NWS and Open-Meteo)

New Belchertown enables forecasts by default. The default provider is `nws`, and no API key is required for a basic forecast.

For locations covered by the U.S. National Weather Service, the skin uses `api.weather.gov` for forecast, current observation, and alert data. If NWS data is unavailable for a report cycle, the skin falls back to Open-Meteo.

Open-Meteo can also be selected directly and does not require an API key. When Open-Meteo alerts are enabled, the skin tries NWS alerts for the configured point first, then automatically falls back to MeteoAlarm when the Open-Meteo response identifies a supported MeteoAlarm country.

## Minimal config

The following settings are already active by default. To set them explicitly, use this section in `weewx.conf`.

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

Forecasts show a compass direction next to the wind speed when the provider supplies a wind bearing. Open-Meteo condition descriptions follow the [report language](Translation-and-Localization#translating-the-skin), including when Open-Meteo fills in for NWS.

## Location

By default, the forecast uses `[Station]` `latitude` and `longitude` from `weewx.conf`.

For NWS and Open-Meteo, `forecast_place` can override the station coordinates when set to `latitude,longitude`:

```
forecast_place = "42.223,-72.374"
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

The skin skips expired MeteoAlarm alerts when it reads the feed. An open page also removes alert badges when the provider’s expiration time passes.

## AQI and pollutants

Set `aqi_enabled = 1` under `[[[Extras]]]` to show the air quality index on the homepage. The kiosk has its own switch, `aqi_enabled_kiosk`. Adding `aqi` to `station_observations` also requests air quality data.

### Choosing a source

| `aqi_source` | How the skin gets a reading |
| --- | --- |
| `auto` (default) | Try local sensors first. If the readings are stale, missing or insufficient for the selected scale, try the provider. |
| `local` | Use only local readings. If the skin cannot calculate the index, the display has no value. |
| `forecast` | Use only the provider, even when local readings are available. |

For NWS, Open-Meteo and [Pirate Weather](Pirate-Weather#aqi), the skin requests air quality from Open-Meteo using the forecast coordinates. [Xweather](Xweather-Forecast-API-%28formerly-AerisWeather%29#aqi) uses its own air quality service.

To show Open-Meteo AQI without displaying a weather forecast, use these settings in `weewx.conf`.

```ini
[StdReport]
    [[new-belchertown]]
        [[[Extras]]]
            forecast_enabled = 0
            forecast_provider = open-meteo
            aqi_enabled = 1
            aqi_source = forecast
```

With forecasts disabled, the skin caches provider readings in `json/aqi.json` and uses `forecast_stale` to decide when to refresh them.

### Choosing a scale

With `aqi_scale = auto`, the skin checks the MeteoAlarm country or geocode, then the country suffix in `forecast_place`, then the available location time zone. It can use the system time zone when no location time zone is available. The fallback is U.S. AQI. Open the AQI observation details to see the scale when available. The DEBUG log shows how the skin chose it.

To override automatic selection, set `aqi_scale` to one of the values below.

| `aqi_scale` | Index | Local readings needed |
| --- | --- | --- |
| `us` | U.S. AQI | A `pm2_5_aqi` value from a WeeWX XType such as `weewx-purple`, an archived AQI value, or PM2.5. The skin uses NowCast when enough hourly PM2.5 data is available. |
| `european` | European AQI | PM2.5 |
| `uk` | UK DAQI | PM2.5 |
| `canada` | Canadian AQHI | PM2.5, ozone (`o3` or `ozone`) and nitrogen dioxide (`no2` or `nitrogen_dioxide`) |

The skin discovers PM2.5 archive columns automatically, including names with suffixes. For Canadian AQHI, use matching suffixes on all three readings, for example `pm2_5_outdoor`, `o3_outdoor` and `no2_outdoor`. A U.S. `pm2_5_aqi` reading alone cannot supply the other scales.

By default, local readings older than two hours are ignored. Set `aqi_local_max_age` in seconds to change that limit. For example, `aqi_local_max_age = 1800` accepts readings up to 30 minutes old. Set it to `0` to disable the age check.

### Chart data

When the forecast files contain air quality data, [charts](Charts#aqi-chart) can use a current reading for any of these observations.

* `aqi`
* `pm2_5`
* `pm10`
* `o3`
* `co`
* `no2`
* `so2`
