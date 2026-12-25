To change an option, edit `weewx.conf`, find `[StdReport]`, then uncomment and change values under `[[new-belchertown]]` and `[[[Extras]]]`.

Values in `weewx.conf` survive skin upgrades. Values changed directly in `skin.conf` can be overwritten, so don't change that file unless you have some other reason.

Restart WeeWX after changing options, then wait for an archive interval or run `weectl report run`.

## General Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `belchertown_locale` | `"auto"` | Locale used by the skin. Locale affects labels, decimal separators, and time formatting. `"auto"` uses the server locale. To override it, use `locale.encoding` format, such as `"en_US.UTF-8"` or `"de_DE.UTF-8"`. The locale must already be installed on your server. |
| `theme` | `"auto"` | Site theme. Options are `light`, `dark`, `auto`, and `sun`. `auto` uses the browser/system theme if available and otherwise uses sunrise/sunset. `sun` always follows sunrise/sunset. Visitors can use the Appearance menu to choose Light, Dark, or Auto. Add `?theme=dark`, `?theme=light`, `?theme=auto`, or `?theme=sun` to the URL to force a mode for the browser session. The v2.0 `theme_toggle_enabled` option was removed; the Appearance menu is always available. |
| `site_title` | `"My Weather Website"` | Text used when `logo_image` is not set. |
| `logo_image` | `""` | Full URL to the light-theme logo image. 330 by 80 pixels works best without custom CSS. |
| `logo_image_dark` | `""` | Full URL to the dark-theme logo image. Falls back to `logo_image` when empty. |
| `manifest_name` | `"My Weather Website"` | Progressive web app name shown when adding the site to a mobile device. |
| `manifest_short_name` | `"MWW"` | Short progressive web app name shown under the mobile icon. |
| `googleAnalyticsId` | `""` | Google Analytics ID, if you use Google Analytics. |

## Homepage Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `station_observations` | `"barometer", "dewpoint", "outHumidity", "rainWithRainRate"` | Observations displayed in the station information area. Add, remove, or reorder values. Values normally match WeeWX observation names. New Belchertown also supports special values such as `rainWithRainRate`, `aqi`, `visibility`, and `cloud_cover` when their data is available. You can specify a data binding with `leafTemp2(data_binding=sdr_binding)`. |
| `aqi_enabled` | `0` | Show the homepage AQI badge. AQI can still be requested by the kiosk or an `aqi` station observation. AQI works with `forecast_enabled = 0`. |
| `aqi_source` | `"auto"` | `auto` tries fresh local readings first, then the provider. `local` uses sensors only. `forecast` uses Xweather for Xweather forecasts and Open-Meteo for NWS, Open-Meteo or Pirate Weather. |
| `aqi_scale` | `"auto"` | `auto` checks the alert country or geocode, forecast location and time zone, falling back to `us`. Choose `us`, `european`, `uk` or `canada` to override it. See [local sensor requirements](Default-Forecasts-%28NWS-and-Open-Meteo%29#choosing-a-scale). |
| `aqi_local_max_age` | `7200` | Maximum age of a local air quality reading in seconds. The default is two hours. Set `0` to disable the age check. |
| `aqi_location_enabled` | `0` | Show the AQI reporting location under the AQI value when the provider includes one. |
| `almanac_extras` | `1` | Show extra sun, moon, and almanac details when available. Detailed celestial timings require PyEphem/Skyfield support from the WeeWX environment. |
| `align_solar_path` | `"transit"` | Controls how the sun/moon path diagram is aligned. `transit` aligns the sun and moon curve so the apex is always in the center. `now` aligns the sun and moon to the center at all times. `off` turns off all alignment. |
| `beaufort_category` | `0` | Show the current Beaufort category under wind speed. For live updates, make sure WeeWX includes Beaufort values in MQTT packets. |
| `beaufort_category_gusts` | `0` | Use wind gust speed for the Beaufort category. `beaufort_category` must also be enabled. |
| `wind_compass_marker` | `""` | Wind compass marker style. Set to `triangle` or `windbarb`, which adds notches to the indicator based on wind speed. Empty uses the default marker. |
| `wind_compass_source` | `""` | Wind speed source for wind-barb markers. Use `windSpeed` or `windGust`; empty uses the default. |
| `unit_switching` | `0` | Set to `1` to add a visitor Units selector to the Appearance menu. Choices are Default, US Customary, UK, Metric, Scandinavia, Canada, and Nautical. The browser saves the choice in local storage and updates supported observations, records, forecasts, charts, and MQTT values without reloading. NOAA reports and unknown custom unit types keep their generated units. |
| `back_to_top_button_enabled` | `0` | Show a floating back-to-top button on all pages. |
| `back_to_top_button_position` | `0` | Button position. `0` = right side, `1` = left side. |
| `back_to_top_button_opacity` | `0.8` | Button opacity from `0.1` to `1.0`. |

## Radar and Map Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `radar_html` | `""` | Custom radar iframe, image, or HTML. When empty, the skin builds the default Windy iframe. |
| `radar_html_dark` | `""` | Dark-theme radar override. Falls back to `radar_html` or the default radar when empty. |
| `radar_width` | `650` | Radar width in pixels. |
| `radar_height` | `360` | Radar height in pixels. |
| `radar_marker` | `0` | Show a station marker on the default Windy radar. |
| `radar_zoom` | `8` | Initial default-radar zoom level. |
| `radar_overlay` | `"radar"` | Windy overlay used by the default radar iframe. Examples include `radar`, `satellite`, `wind`, and other Windy-supported overlay names. |
| `radar_rain` | `"default"` | Rain unit for the default Windy radar: `mm`, `in`, or `default`. |
| `radar_temp` | `"default"` | Temperature unit for the default Windy radar: `C`, `F`, or `default`. |
| `radar_wind` | `"default"` | Wind unit for the default Windy radar: `kt`, `m/s`, `km/h`, `mph`, `bft`, or `default`. |
| `aeris_map` | `0` | Use a static Xweather map instead of the default radar. Requires Xweather API credentials. |

## Chart Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `highcharts_enabled` | `1` | Generate and display Highcharts charts. |
| `chart_page_show_all_button` | `1` | Show the All button on the Charts page. |
| `chart_page_default_chartgroup` | `"day"` | Chart group loaded first on the Charts page. Use `all` to load all button-enabled groups. |
| `highcharts_homepage_chartgroup` | `"homepage"` | Chart group shown on the homepage. Set to another group, such as `day`, if you want the homepage to reuse it. |
| `highcharts_decimal` | `"auto"` | Decimal separator for chart labels. `"auto"` uses the active locale. |
| `highcharts_thousands` | `"auto"` | Thousands separator for chart labels. `"auto"` uses the active locale. |

The chart config file is `charts.conf`. Legacy `graphs.conf` is still read with a warning, but should be renamed.

Charts support per-chart `zoom`/`zoom_range`, per-series `yAxis_plotLine_*` thresholds, gust-based `windRose` selection with `wind_obs`, and `${label_key}` text substitution. See [Charts](Charts) for syntax and examples.

## MQTT WebSockets Options

**Security warning:** These settings are written into the generated page JavaScript so the browser can connect to the broker. Visitors can inspect the page and see the MQTT host, topic, username, and password. Use a dedicated read-only MQTT user restricted to the public weather topic, and never reuse a publishing or admin account. See [Real-time updates with MQTT](Real‐time-updates-with-MQTT#security-warning-mqtt-websocket-settings-are-public).

| Name | Default | Description |
| ---- | ------- | ----------- |
| `mqtt_websockets_enabled` | `0` | Enable live browser updates from an MQTT WebSocket broker. |
| `mqtt_websockets_host` | `""` | MQTT broker hostname or IP. |
| `mqtt_websockets_port` | `1883` | MQTT broker WebSocket port. This must be a WebSocket listener, not a plain MQTT listener. |
| `mqtt_websockets_ssl` | `0` | Use WSS/TLS for the browser connection. |
| `mqtt_websockets_topic` | `""` | Topic to subscribe to for weather data, usually ending in `/loop`. |
| `mqtt_websockets_username` | `""` | Broker username for the public website subscriber. Authentication is only sent when this is nonempty. |
| `mqtt_websockets_password` | `""` | Broker password for the public website subscriber. A password without a username is ignored by the browser connection. |
| `disconnect_live_website_visitor` | `1800000` | Milliseconds after page load before standard-page live updates disconnect. `1800000` = 30 minutes. `0` disables the timeout. The `/pi` and `kiosk.html` pages ignore this timeout, and visitors can also bypass it with `?stayconnected=true`. |

## Page Status and Auto-Refresh Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `show_last_updated_alert` | `0` | Show an alert banner when MQTT WebSockets are disabled and the generated page is stale. |
| `last_updated_alert_threshold` | `1800` | Seconds before page data is considered stale. When MQTT WebSockets are enabled, the same threshold is used to mark a quiet connection as lost and show the continue button. |
| `webpage_autorefresh` | `0` | Automatic full-page reload interval in milliseconds when MQTT is not used. `0` disables reloads. |
| `reload_hook_images` | `0` | Enable image reloads in radar and hook areas when MQTT WebSockets are enabled. |
| `reload_images_radar` | `300` | Seconds between radar image reloads. `-1` disables this reload. |
| `reload_images_hook_asi` | `-1` | Seconds between image reloads in `index_hook_after_station_info.inc`. |
| `reload_images_hook_af` | `-1` | Seconds between image reloads in `index_hook_after_forecast.inc`. |
| `reload_images_hook_as` | `-1` | Seconds between image reloads in `index_hook_after_snapshot.inc`. |
| `reload_images_hook_ac` | `-1` | Seconds between image reloads in `index_hook_after_charts.inc`. |

## Forecast Options

Forecasts are enabled by default. The default provider is NWS, with Open-Meteo fallback. See [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).

| Name | Default | Description |
| ---- | ------- | ----------- |
| `forecast_enabled` | `1` | Enable forecast, current-condition, and optional alert data. |
| `forecast_provider` | `"nws"` | Provider. Exact values are `nws`, `open-meteo`, `xweather`, `aeris`, and `pirateweather`. Invalid values log a warning and fall back to `nws`. `aeris` is accepted as the Xweather compatibility value. |
| `forecast_api_id` | `""` | Xweather client ID or Pirate Weather API key. Not needed for NWS or Open-Meteo. |
| `forecast_api_secret` | `""` | Xweather client secret. Not needed for NWS, Open-Meteo, or Pirate Weather. |
| `forecast_units` | `"auto"` | Forecast units. `auto` maps WeeWX `[StdConvert] target_unit`: `US` to `us`, `METRIC` to `ca`, and `METRICWX` to `si`. Explicit `us`, `si`, `ca`, and `uk2` values are also supported. |
| `forecast_interval_hours` | `24` | Initial forecast interval shown in the browser. Supported values are `0`, `1`, `3`, and `24`; `0` hides forecast periods. |
| `nws_station_id` | `""` | Optional NWS observation station override, such as `KBOS`. |
| `forecast_lang` | `"en"` | Forecast language for providers that support it. Open-Meteo descriptions use the report language and skin labels. |
| `forecast_stale` | `3540` | Seconds before forecast data is refreshed. |
| `current_conditions_stale` | `3540` | Seconds before current-condition data is refreshed. |
| `forecast_aeris_use_metar` | `1` | Xweather only. Use METAR observations from airports/permanent stations. Set to `0` to use local personal weather stations. |
| `forecast_alert_enabled` | `0` | Enable weather alerts when the selected provider can supply them. Open-Meteo alert fallback tries NWS first, then MeteoAlarm automatically for supported countries. |
| `forecast_alert_limit` | `1` | Number of alerts to show. Maximum provider limits may still apply. |
| `forecast_show_daily_forecast_link` | `0` | Show a link beneath each forecast day to an external detailed forecast. |
| `forecast_daily_forecast_link` | `""` | External detailed forecast URL. `YYYY`, `MM`, and `DD` are replaced for each forecast day. |
| `forecast_show_humidity_dewpoint` | `0` | `0` disables the extra line, `1` shows humidity, and `2` shows dew point when data is available. |
| `forecast_place` | `""` | Forecast location override. For NWS and Open-Meteo use `latitude,longitude`. Xweather also supports place names and PWS IDs. For a `PWS_` ID, AQI uses the station coordinates. |
| `current_conditions` | `"obs"` | Xweather current-condition source. Use `obs`, `conds`, or `obs-on-fail-conds`. |
| `current_conditions_timestamp_enabled` | `0` | Show the current observation timestamp. |

Advanced MeteoAlarm override/filter options are supported but are not needed for normal Open-Meteo alert fallback. See [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29#meteoalarm-fallback).

## Earthquake Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `earthquake_enabled` | `0` | Show recent local earthquake data. |
| `earthquake_maxradiuskm` | `1000` | Search radius in kilometers from station latitude and longitude. |
| `earthquake_stale` | `10740` | Seconds before earthquake data is refreshed. The default is just under 3 hours. |
| `earthquake_server` | `USGS` | Source. Supported values are `USGS`, `GeoNet`, and `EMSC`. `ReNaSS` is no longer supported and is automatically mapped to `EMSC`. |
| `earthquake_minmag` | `2` | Minimum earthquake magnitude to display. |
| `earthquake_max_latitude` | Unset | GeoNet only. Exclude events north of this latitude in decimal degrees. Omit it to allow all latitudes. |

GeoNet returns recent New Zealand earthquakes. The skin skips retracted events and shows the newest one that meets all filters. For example, `earthquake_max_latitude = -40` includes events at 40°S and farther south, within the configured radius and magnitude limits.

## Social Options

These options control the social sharing buttons at the top right of each page. They do not connect your site to a social account; they only give visitors share links.

| Name | Default | Description |
| ---- | ------- | ----------- |
| `facebook_enabled` | `0` | Enable the Facebook share button. |
| `twitter_enabled` | `0` | Enable the Twitter/X share button. |
| `social_share_html` | `""` | URL used as the share target. Typically your homepage. |

Related label options live under `[[[Labels]]][[[[Generic]]]]`: `twitter_owner`, `twitter_hashtags`, and `twitter_text`.

## Kiosk Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `pi_kiosk_bold` | `"false"` | Make the `/pi` page text bold for small displays. |
| `pi_theme` | `"auto"` | Theme for the `/pi` page: `light`, `dark`, `auto`, or `sun`. |
| `radar_html_kiosk` | `""` | Kiosk-specific radar URL or embed HTML. Leave blank to use the homepage radar. |
| `radar_width_kiosk` | `490` | Kiosk radar width. |
| `radar_height_kiosk` | `362` | Kiosk radar height. |
| `mqtt_websockets_host_kiosk` | `""` | Kiosk MQTT broker host override. Leave blank to use the normal MQTT settings. |
| `mqtt_websockets_port_kiosk` | `""` | Kiosk MQTT WebSocket port override. |
| `mqtt_websockets_ssl_kiosk` | `""` | Kiosk MQTT SSL/TLS override. |
| `forecast_interval_hours_kiosk` | `24` | Initial forecast interval shown on the kiosk page. |
| `aqi_enabled_kiosk` | `0` | Enable AQI on the kiosk page. Uses the same `aqi_source` selection as the main page. If disabled, the kiosk shows inside temperature and humidity when available. |

## Dev and Debug Options

| Name | Default | Description |
| ---- | ------- | ----------- |
| `belchertown_debug` | `0` | Enable skin debug logging and browser-side debug output. |
| `minify` | `0` | Generate minified CSS/JavaScript assets when enabled. Leave disabled while debugging custom changes. |

## Common Labels

Labels live under `[[[Labels]]][[[[Generic]]]]`, not under `[[[Extras]]]`. Copy only the labels you want to change into `weewx.conf`.

| Name | Default | Description |
| ---- | ------- | ----------- |
| `home_page_header` | `"My Station Weather Conditions"` | Header text on the homepage. |
| `charts_page_header` | `"Weather Observation Charts"` | Header text on the Charts page. |
| `reports_page_header` | `"Weather Observation Reports"` | Header text on the Reports page. |
| `records_page_header` | `"Weather Observation Records"` | Header text on the Records page. |
| `about_page_header` | `"About This Weather Station"` | Header text on the About page. |
| `powered_by` | `"Observations are powered by a Personal Weather Station"` | Text below the page header. |
| `appearance_heading` | `"Appearance"` | Heading and accessible label for the display Settings menu. |
| `theme_light` | `"Light"` | Light-mode button label. |
| `theme_dark` | `"Dark"` | Dark-mode button label. |
| `theme_auto` | `"Auto"` | Automatic-mode button label. `theme = sun` also uses this visible label. |
| `footer_copyright_text` | `"My Weather Website"` | Text shown after the year in the footer copyright. |
| `footer_disclaimer_text` | `"Never make important decisions from this website."` | Footer disclaimer text. |
| `charts_page_all_button` | `"All"` | Charts page All button label. |

You can also customize labels for the chart range selector, the Records page Today/average-temperature/sunshine fields, and `ETTotal`, `rainTotal`, `rainDurTotal`, `hailDurTotal`, `sunshineDurTotal`, `lightning_strike_count`, and `lightning_distance`.

Highcharts export and context-menu strings live under `[Texts][[Highcharts]]`, including `contextButtonTitle`, `downloadCSV`, `downloadJPEG`, `downloadPDF`, `downloadPNG`, `downloadSVG`, `downloadXLS`, `exitFullscreen`, `hideData`, `printChart`, `viewData`, and `viewFullscreen`. Use [Translation and Localization](Translation-and-Localization) for both override patterns.
