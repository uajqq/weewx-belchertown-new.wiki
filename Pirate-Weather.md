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
forecast_units = auto
forecast_lang = en
forecast_stale = 3540
```

`auto` is the 2.1 default and follows WeeWX `[StdConvert] target_unit`. Explicit supported values are `us`, `si`, `ca`, and `uk2`.

## AQI

Pirate Weather does not provide New Belchertown-compatible AQI directly. With `aqi_enabled = 1`, the default `aqi_source = "auto"` can still show local archive `pm2_5_aqi` or `pm2_5` when those observations are available.

If you want forecast-backed AQI instead of local PM2.5, use an AQI-capable forecast provider such as NWS/Open-Meteo or Xweather and set `aqi_source = "forecast"`.

For NWS/Open-Meteo defaults and AQI details, see [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
