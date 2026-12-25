# Xweather Forecast API (formerly AerisWeather)

Xweather is an optional forecast provider for New Belchertown. A basic install works without Xweather because forecasts default to NWS with Open-Meteo fallback. Use Xweather when you want Xweather current conditions, forecast data, icons, alerts, AQI, or Xweather static maps.

**You must sign up to use Xweather.** New Belchertown does not provide Xweather credentials. Xweather's PWS Contributor plan provides API access when you share your personal weather station data with PWSWeather.com. Check Xweather's current terms and limits before relying on a specific quota.

## Setup

1. Sign up for PWSWeather at [https://www.pwsweather.com/register](https://www.pwsweather.com/register).
2. Add a station and configure `weewx.conf` to upload data to PWSWeather.
3. Sign up for Xweather's PWS Contributor plan at [https://signup.xweather.com/pws-contributor](https://signup.xweather.com/pws-contributor).
4. Create or open your Xweather app at [https://account.xweather.com/data/apps](https://account.xweather.com/data/apps).
5. Add the client ID and client secret to New Belchertown:

```
[StdReport]
    [[new-belchertown]]
        [[[Extras]]]
            forecast_enabled = 1
            forecast_provider = xweather
            forecast_api_id = "your_xweather_client_id"
            forecast_api_secret = "your_xweather_client_secret"
```

Use `forecast_provider = xweather` for new installations. The legacy value `aeris` also works.

## Current conditions source

Xweather supports multiple current-condition endpoints:

| Value | Description |
| ----- | ----------- |
| `obs` | Uses the observations endpoint. This is often the best match when a nearby station reports useful data. |
| `conds` | Uses the conditions endpoint, which estimates current conditions from multiple sources. |
| `obs-on-fail-conds` | Tries `obs` first, then falls back to `conds` if observations fail. This can use an extra API call. |

```
current_conditions = obs-on-fail-conds
```

## Forecast Units

Xweather can return all units in one API call, but New Belchertown still needs to know which units to display. New Belchertown keeps the legacy Dark Sky unit names for compatibility. Unit selection is handled by the skin, not the API.

Available values:

* `auto`: follow WeeWX `[StdConvert] target_unit` (`US` → `us`, `METRIC` → `ca`, `METRICWX` → `si`)
* `us`: Imperial units
* `ca`: same as `si`, except wind speed and wind gust are kilometers per hour
* `uk2`: same as `si`, except visibility is miles, and wind speed and wind gust are miles per hour
* `si`: SI units

`auto` is the default. Set an explicit value when forecast units should differ from the WeeWX target unit system.

SI units are:

* Chance of precipitation: centimeters
* Temperature: degrees Celsius
* Wind speed and wind gust: meters per second
* Visibility: kilometers

## AQI

With `forecast_provider = xweather` and `aqi_enabled = 1`, New Belchertown can use the Xweather air-quality endpoint. AQI is read from the nearest reporting station Xweather returns. If Xweather has no nearby station, no AQI value may be available.

When `forecast_place` is a personal weather station ID beginning with `PWS_`, the forecast still uses that ID. The air quality request uses the latitude and longitude in `[Station]`. An empty `forecast_place` also uses the station coordinates.

The default `aqi_source = auto` prefers [fresh local readings](Default-Forecasts-%28NWS-and-Open-Meteo%29#choosing-a-scale). To always request AQI from Xweather, use these settings.

```
aqi_enabled = 1
aqi_source = "forecast"
aqi_location_enabled = 1
```

The chart system can use `aqi`, `pm2_5`, `pm10`, `o3`, `co`, `no2`, and `so2` when forecast-backed air-quality data is available.

## Static Xweather map

Set `aeris_map = 1` to use a static Xweather map instead of the default Windy radar. This also requires `forecast_api_id` and `forecast_api_secret`.

```
aeris_map = 1
```

The option name remains `aeris_map` for compatibility.

## Forecast Translation

Xweather returns weather codes. To translate or rename those values, copy the `forecast_` labels from `skin.conf` into `weewx.conf`, then edit the copies. See [Translation and Localization](Translation-and-Localization).
