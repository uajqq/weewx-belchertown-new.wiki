* Q: What version of WeeWX do I need?
* A: New Belchertown v2.0+ requires WeeWX 5.0 or newer.
---
* Q: What should the report section be called?
* A: Use `[[new-belchertown]]` with `skin = new-belchertown`. The project display name is New Belchertown, and the installed skin directory/report skin name is `new-belchertown`.
---
* Q: Do I need a forecast API key?
* A: Not for the default forecast setup. Forecasts are enabled by default with `forecast_provider = nws`, and the skin falls back to Open-Meteo when NWS data is unavailable for a cycle. Xweather and Pirate Weather remain optional providers. See [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
---
* Q: How do I turn forecasts off?
* A: Set `forecast_enabled = 0` under `[StdReport][[new-belchertown]][[[Extras]]]`.
---
* Q: Why does the forecast use Open-Meteo when I configured NWS?
* A: NWS is the default provider, but the skin switches to Open-Meteo for that report cycle if NWS forecast or current-condition data is unavailable.
---
* Q: Can I still use Xweather/AerisWeather?
* A: Yes. Set `forecast_provider = xweather` and add `forecast_api_id` plus `forecast_api_secret`. The old value `aeris` still works for compatibility. See [Xweather Forecast API (formerly AerisWeather)](Xweather-Forecast-API-%28formerly-AerisWeather%29).
---
* Q: Can I still use Pirate Weather?
* A: Yes. Set `forecast_provider = pirateweather` and put your Pirate Weather API key in `forecast_api_id`. See [Pirate Weather](Pirate-Weather).
---
* Q: Where does AQI come from, and how is its scale selected?
* A: With `aqi_enabled = 1` and the default `aqi_source = auto`, the skin tries fresh local readings first, then Xweather or Open-Meteo. Pirate Weather users also get Open-Meteo AQI. The automatic scale depends on alert settings, forecast location and time zone, with U.S. AQI as the fallback. See [AQI and pollutants](Default-Forecasts-%28NWS-and-Open-Meteo%29#aqi-and-pollutants).
---
* Q: Why is my local AQI missing or coming from a provider?
* A: Check the sensor timestamps. The default `aqi_local_max_age = 7200` excludes readings older than two hours. The UK and European scales can use local PM2.5. Canadian AQHI also needs ozone and nitrogen dioxide. Only the U.S. scale accepts `pm2_5_aqi` directly. Set `aqi_source = local` to prevent provider fallback. Check the DEBUG log for automatic scale selection.
---
* Q: Can I display AQI with forecasts turned off?
* A: Yes. Set `forecast_enabled = 0` and `aqi_enabled = 1` in `[[[Extras]]]`. The skin can use local sensors or fetch air quality separately. See the [configuration example](Default-Forecasts-%28NWS-and-Open-Meteo%29#choosing-a-source).
---
* Q: Do I have to use MQTT?
* A: No. Without MQTT, WeeWX still generates the website on each archive interval. MQTT adds live browser updates without reloading the page.
---
* Q: Are my MQTT WebSocket username and password private?
* A: No. MQTT WebSocket settings are written into the generated page JavaScript so the browser can connect. Anyone visiting the site can inspect the broker host, topic, username, and password. Use a dedicated read-only MQTT user restricted to the public weather topic, never reuse a publisher or admin account, and rotate the password if a privileged account was exposed. See [Real-time updates with MQTT](Real‐time-updates-with-MQTT#security-warning-mqtt-websocket-settings-are-public).
---
* Q: I set an MQTT password, but the browser connects without auth.
* A: The skin only sends MQTT authentication when `mqtt_websockets_username` is nonempty. Set both username and password, or configure the broker for anonymous read-only access to the public topic.
---
* Q: Why did live updates stop after a while?
* A: Standard pages disconnect after `disconnect_live_website_visitor` milliseconds, which defaults to 30 minutes. Set it to `0`, use `?stayconnected=true`, or use the `/pi` or `kiosk.html` display pages if you need a long-running screen. If the broker gets quiet for `last_updated_alert_threshold` seconds, the page marks the connection as lost and shows a continue button.
---
* Q: How can I inspect the latest live MQTT data in the browser?
* A: On standard pages with MQTT WebSockets enabled, click the info button beside the last-updated status. It shows the live update status, displayed time, exact time, and latest MQTT packet fields.
---
* Q: My units are wrong in an MQTT-enabled field.
* A: The skin can convert conventional raw MQTT fields when their source units are clear. Publish unit metadata or suffixed fields such as `_C`, `_mps`, `_mbar`, and `_mm`. Enable `unit_switching = 1` if visitors should choose units. For custom payload names, set the desired unit in `weewx-mqtt`. This example uses millimeters.
```
[[MQTT]]
        [[[inputs]]]
                [[[[dayRain]]]]
                        name = dayRain_mm
                        units = mm
```
---
* Q: Do I have to use earthquake data?
* A: No. If earthquake data is disabled, it will not show on the site and no earthquake data will be downloaded.
---
* Q: What earthquake providers are supported?
* A: `USGS`, `GeoNet`, and `EMSC`. `ReNaSS` is no longer supported and is automatically mapped to `EMSC`; update old configs to use `EMSC`.
---
* Q: How do I limit GeoNet earthquakes to my area?
* A: Set `earthquake_maxradiuskm` and `earthquake_minmag`. To exclude earthquakes north of a specific latitude, also set `earthquake_max_latitude`. See [Earthquake options](Skin-options#earthquake-options).
---
* Q: Do I have to use the radar?
* A: No. The default radar is a Windy embed. You can replace it with `radar_html`, use a dark-mode override with `radar_html_dark`, customize the default Windy overlay with `radar_overlay`, or replace the radar include with `index_radar.inc`.
---
* Q: Do I have to use the charts?
* A: No. Set `highcharts_enabled = 0` to hide generated charts.
---
* Q: Should I use `graphs.conf` or `charts.conf`?
* A: Use `charts.conf`. The skin reads legacy `graphs.conf` with a warning. Rename it to `charts.conf`.
---
* Q: I noticed my charts don't update right away on an archive period. How come?
* A: Charts can take a few extra seconds to generate, so automatic chart updates wait before loading new data.
---
* Q: Do the charts on the Charts page update automatically with MQTT?
* A: When an MQTT page detects a newer WeeWX report, it refreshes homepage charts. On the Charts page, rendered chart groups also request fresh JSON when the page regains focus, becomes visible, returns from browser history or comes back online. These resume refreshes are limited to once per minute.
---
* Q: Why does the skin take a while to generate sometimes?
* A: Chart generation reads archive data for the configured chart groups. Large databases, all-time charts, high chart counts, and slower systems can take longer. The skin caches shared records/SQL results once per report run, which improves multi-page generation on very large databases. Use the chart-group `generate` option to regenerate expensive long-range charts less often.
---
* Q: What happened to `theme_toggle_enabled`?
* A: It was removed in 2.1. The navigation now always includes an Appearance menu with Auto, Light, and Dark choices. Use `theme = sun` if the site's automatic default should always follow sunrise/sunset instead of the browser color preference.
---
* Q: How do I enable visitor unit switching?
* A: Set `unit_switching = 1` under `[[[Extras]]]`. The Appearance menu then offers Default, US Customary, UK, Metric, Scandinavia, Canada, and Nautical. The choice is stored in the visitor's browser and does not alter the database or NOAA text reports.
---
* Q: How can I tell if the skin downloaded new forecast, current-condition, AQI, or earthquake data?
* A: Check your system log. New Belchertown logs successful downloads and errors from forecast, current-condition, AQI, and earthquake refreshes.
---
* Q: I see errors like these:
    * `No such file or directory '/home/weewx/skins/new-belchertown/about.inc'`
    * `No such file or directory '/home/weewx/skins/new-belchertown/records.inc'`
* A: Create the custom include files or start from the `.inc.example` files. See [About page and Records page](About-page-and-Records-page).
---
* Q: My NOAA reports are blank.
* A: If you just installed the skin, wait a few archive intervals so WeeWX can generate the data.
---
* Q: How come I'm seeing `NAN` in some areas?
* A: WeeWX may not have enough station data yet, or the observation is not present in your database/packet data. Wait a few archive intervals and confirm the observation exists.
---
* Q: How do I change my site title and page headers?
* A: The skin uses labels for page text. Copy the labels you want to change into your `[new-belchertown]` section in `weewx.conf` so they survive upgrades. See [Translation and Localization](Translation-and-Localization).
---
* Q: Why is New Belchertown slow after upgrading to WeeWX v5?
* A: Older databases may not use the `wview-extended` schema expected by current WeeWX reports. See [Database schema](Database-schema).
---
* Q: How do I uninstall this skin?
* A: Run `weectl extension uninstall "New Belchertown"`.
