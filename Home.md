# New Belchertown Wiki

New Belchertown is a WeeWX 5 skin based on the original Belchertown skin by [Pat O'Brien](https://github.com/poblabs). The [original Belchertown project](https://github.com/poblabs/weewx-belchertown) is active again. New Belchertown receives occasional maintenance for users who prefer this interface.

Start with the [Installation and configuration guide](Installation-and-configuration-guide), then review [Skin options](Skin-options). Values should normally be customized in `weewx.conf` so they survive skin upgrades.

## Common starting points

| Task | Page |
| ---- | ---- |
| Install or upgrade the skin | [Installation and configuration guide](Installation-and-configuration-guide) |
| Put New Belchertown at the web root | [Setting New Belchertown as default skin](Setting-New-Belchertown-as-default-skin) |
| Find supported options and defaults | [Skin options](Skin-options) |
| Choose an air quality source and scale | [AQI and pollutants](Default-Forecasts-%28NWS-and-Open-Meteo%29#aqi-and-pollutants) |
| Configure built-in forecasts | [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29) |
| Configure Xweather or Pirate Weather | [Xweather](Xweather-Forecast-API-%28formerly-AerisWeather%29), [Pirate Weather](Pirate-Weather) |
| Configure charts | [Charts](Charts) |
| Enable live updates | [Real-time updates with MQTT](Real%E2%80%90time-updates-with-MQTT) |
| Change labels, language, locale, or units | [Translation and Localization](Translation-and-Localization) |
| Debug site generation or browser behavior | [Debug mode](Debug-mode), [FAQ](FAQ) |

## Feature docs

* [Charts](Charts) covers chart groups, `charts.conf`, custom chart time spans, AQI charts, wind barbs, gauge charts, custom axes, and chart troubleshooting.
* [Custom CSS](Custom-CSS), [Custom content](Custom-content), and [About page and Records page](About-page-and-Records-page) describe upgrade-safe customization points.
* [Kiosk page](Kiosk-page) and [Raspberry Pi display](Raspberry-Pi-display) cover display-focused pages for dashboards and small screens.
* [Database schema](Database-schema) explains the WeeWX v5 performance issue seen with older databases that do not use the `wview-extended` schema.
* [Sitemap.xml file](Sitemap.xml-file) covers search-engine sitemap generation.
