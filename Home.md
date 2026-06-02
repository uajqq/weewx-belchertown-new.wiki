# New Belchertown v2.0 Wiki

New Belchertown is a WeeWX 5 skin based on the original Belchertown skin by [Pat O'Brien](https://github.com/poblabs).

Start with the [Installation and configuration guide](Installation-and-configuration-guide), then review [Skin options](Skin-options). Values should normally be customized in `weewx.conf` so they survive skin upgrades.

## What changed in v2.0

* The installed skin/report name is `new-belchertown`.
* Forecasts are now enabled by default, with NWS as the primary provider and Open-Meteo fallback, so a basic install does not require a forecast API key.
* * Optional forecast providers are still available: [Xweather Forecast API (formerly AerisWeather)](Xweather-Forecast-API-%28formerly-AerisWeather%29) and [Pirate Weather](Pirate-Weather).
* Sun/moon rise and set almanac enhancements, with chart of their path across the sky. 
* AQI can come from Xweather, Open-Meteo air-quality fallback data, or your own stored observations when available.
* `charts.conf` is the v2.0 chart configuration file. Legacy `graphs.conf` can still be read with a warning, but should be renamed.
* Chart option names now use `chart` terminology instead of "graph", such as `chart_page_show_all_button`, `chart_page_default_chartgroup`, and `highcharts_homepage_chartgroup`.
* The [Skin options](Skin-options) page has been reorganized by feature area, including homepage, radar, charts, MQTT, page status, forecasts, earthquakes, social sharing, kiosk, debug, and labels. The new installer script organizes it automatically on every install. 
* MQTT has a live-update status modal and improved timeout/continue behavior.
* The default theme is `auto`, switching between light and dark automatically based on system setting, or at sunrise/sunset if that is unavailable.

## Common starting points

| Task | Page |
| ---- | ---- |
| Install or upgrade the skin | [Installation and configuration guide](Installation-and-configuration-guide) |
| Put New Belchertown at the web root | [Setting New Belchertown as default skin](Setting-New-Belchertown-as-default-skin) |
| Find supported options and defaults | [Skin options](Skin-options) |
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
