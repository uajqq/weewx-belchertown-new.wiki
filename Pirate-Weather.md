# Pirate Weather

[Pirate Weather](https://pirateweather.net/) is an optional forecast provider. A basic New Belchertown v2.0 install does not require it because the default forecast provider is NWS with Open-Meteo fallback.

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
forecast_units = us
forecast_lang = en
forecast_stale = 3540
```

Supported unit values are `us`, `si`, `ca`, and `uk2`.

## AQI

Pirate Weather does not provide New Belchertown-compatible AQI directly. In v2.0, `aqi_enabled = 1` can still use the Open-Meteo air-quality fallback when forecast coordinates are available.

For NWS/Open-Meteo defaults and AQI details, see [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
