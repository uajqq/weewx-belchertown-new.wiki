# Pirate Weather

[Pirate Weather](https://pirateweather.net/) is an optional forecast provider. A basic New Belchertown install does not require it because the default forecast provider is NWS with Open-Meteo fallback.

Use Pirate Weather if you prefer its forecast data or if it is a better fit for your location.

```
[StdReport]
    [[new-belchertown]]
        [[[Extras]]]
            forecast_enabled = 1
            forecast_provider = pirateweather
            forecast_api_id = "your_pirate_weather_api_key"
```

`forecast_api_secret` is not used by Pirate Weather.

## Units and language

Pirate Weather uses the shared forecast options:

```
forecast_units = auto
forecast_lang = en
forecast_stale = 3540
```

`auto` is the default and follows WeeWX `[StdConvert] target_unit`. Explicit supported values are `us`, `si`, `ca`, and `uk2`.

## AQI

Keep `forecast_provider = pirateweather` for weather forecasts. With `aqi_enabled = 1` and the default `aqi_source = auto`, the skin tries fresh local readings first and falls back to Open-Meteo air quality at the forecast coordinates.

To always use Open-Meteo for AQI, add these settings to the same `[[[Extras]]]` section as your Pirate Weather API key.

```ini
aqi_enabled = 1
aqi_source = forecast
```

For NWS/Open-Meteo defaults and AQI details, see [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
