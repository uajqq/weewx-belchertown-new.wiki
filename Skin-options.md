The Belchertown skin will work as a very basic skin once installed using the default values in the table below.

To override a default setting add the setting name and value to the Extras section for the skin by opening `weewx.conf` and look for `[StdReport]`. Under will be `[[Belchertown]]`. Add `[[[Extras]]]` (with 3 brackets) and then add your values. For example:

```
[StdReport]
    [[Belchertown]]
        skin = Belchertown
        HTML_ROOT = belchertown
        [[[Extras]]]
            logo_image = "https://belchertownweather.com/images/content/btownwx-logo-slim.png"
            footer_copyright_text = "BelchertownWeather.com"
            forecast_enabled = 1
            forecast_api_id = "your_id"
            forecast_api_secret = "your_secret_key"
            earthquake_enabled = 1
            earthquake_server = USGS
            twitter_enabled = 1
```

The benefit to adding these values to `weewx.conf` is that they persist after skin upgrades, whereas `skin.conf` could get replaced on skin upgrades. Always have a backup of `weewx.conf` and `skin.conf` just in case! 

Restart WeeWx once you add your custom options and wait for an archive period to see the results.

### General Options

| Name | Default | Description
| ---- | ------- | ----------
| belchertown_debug | 0 | Set this to 1 to enable this to turn on skin specific debug information.
| belchertown_locale | "auto" | The locale to have the skin run with. Locale affects the language in certain fields, decimal identifier in the charts and time formatting. A setting of `"auto"` sets the locale to what the server is set to. If you want to override the server setting you can change this but it must be in `locale.encoding` format. For example: `"en_US.UTF-8"` or `"de_DE.UTF-8"`. The locale you want to use **must be installed on your server first** and how to install locales is **outside of the scope of Belchertown support**.  
| theme | light | Options are: light, dark, auto. This defines which theme your site will use. Light is a white theme. Dark is a charcoal theme. Auto mode automatically changes your theme to light at the sunrise hour and dark at the sunset hour.
| theme_toggle_enabled | 1 | This places a toggle button in your navigation menu which allows visitors to toggle between light and dark modes.
| logo_image | "" | The **full** URL to your logo image. 330 pixels wide by 80 pixels high works best. Anything outside of this would need custom CSS. Using the full URL to your image makes sure it works on all pages.
| logo_image_dark | "" | The **full** URL to your logo image to be used when the dark theme is active. 330 pixels wide by 80 pixels high works best. Anything outside of this would need custom CSS. Using the full URL to your image makes sure it works on all pages.
| site_title | "My Weather Website" | If `logo_image` is not defined, then the `site_title` will be used. Define and change this to what you want your site title to be.
 |station_observations | "barometer", "dewpoint", "outHumidity", "rainWithRainRate" | This defines which observations you want displayed next to the radar. You can add, remove and re-order these observations. Options here **must** be WeeWx database schema names, except for `aqi`, `visibility`, `cloud_cover`, and `rainWithRainRate`, which are custom options. `visibility`, `aqi`, and `cloud_cover` gets data from Xweather (if enabled and available), and `rainWithRainRate` is the Rain Total and Rain Rate observations combined on 1 line.<br><br>**As of 1.1** you can specify the database binding if applicable. Just add `(data_binding=X)` next to the observation. For example `leafTemp2(data_binding=sdr_binding)` Note: if this custom observation is not in the LOOP and you're using MQTT updates, then this observation will not get updated automatically. Instead it will be available on page refresh only. All observations need to be in the LOOP for MQTT to update them automatically.
| beaufort_category | 0 | If enabled, displays the current Beaufort category underneath wind speed (for example, "calm," "strong breeze," "gale," etc.). If live weather station data are available, the Beaufort category updates along with current wind speed. **IMPORTANT:** to make this work correctly, make sure `beaufort = prefer_hardware` appears under `[StdWXCalculate][[Calculations]]` in your weewx.conf file--this makes WeeWx report a Beaufort scale calculation with every MQTT packet.
| beaufort_category_gusts | 0 | If enabled, the Beaufort category is reported based on wind gust speed, not wind speed. `beaufort_category` must be set to 1.
| manifest_name | "My Weather Website" | Progressive Webapp: This is the name of your site when adding it as an app to your mobile device.
| manifest_short_name | "MWW" | Progressive Webapp: This is the name of the icon on your mobile device for your website's app.
| aeris_map | 0 | If set to 1, a static map from Xweather is displayed that does not require sharing location. The map switches from light to dark mode automatically, unless one of the overrides below is set. Xweather API keys must be set; see the "Forecast" section.
| radar_html | A windy.com iFrame | Full HTML Allowed. Recommended size 650 pixels wide by 360 pixels high. This URL will be used as the radar iFrame or image hyperlink in light mode, or in both light and dark mode if no dark mode option is set. If you are using windy.com for live radar, they have instructions on how to embed their maps. Go to windy.com, click on Weather Radar on the right, then click on embed widget on page. Make sure you use the sizes recommended earlier in this description.
| radar_html_dark | None | Full HTML allowed. Overrides the default dark mode radar image.
| radar_width | 650 | Width of the radar in pixels.
| radar_height | 360 | Height of the radar in pixels.
| radar_zoom | 8 | Initial zoom level for radar. 11 = highest zoom, 1 = lowest zoom.
| radar_marker | 0 | Shows a marker on the radar indicating the position of the weather station, if using the Windy.com radar. 1 = enable, 0 = disable.
| radar_rain | default | Sets the rain unit for the Windy.com radar widget. The available choices are mm, in, or default.
| radar_temp | default | Sets the temperature unit for the Windy.com radar widget. The available choices are C, F, or default.
| radar_wind | default | Sets the wind speed unit for the Windy.com radar widget. The available choices are kt, m/s, km/h, mph, bft, or default.
| almanac_extras | 1 | Show the extra almanac details if available. **Requires pyephem or, for more accurate data, Skyfield, to be installed on your machine.** Refer to the WeeWx user guide on more information.
| wind_compass_marker | "triangle" | The style of marker used on the wind direction compass. Options are `triangle` or `windbarb`. `windbarb` renders a dircetional marker with barbs that update with wind speed. See [Wind barb chart](Charts#wind-barb-chart).
| wind_compass_source | "windSpeed" | The wind speed source used on the wind direction compass to calculate the number of barbs, if `windbarb` is set. Options are `windSpeed` or `windGust`.
| highcharts_enabled | 1 | Show the charts on the website. 1 = enable, 0 = disable.
| chart_page_show_all_button | 1 | Setting to 1 will enable an "All" button which will allow visitors to see all your charts on one page in a condensed format with 2 charts on a row (like the home page).
| chart_page_default_chartgroup | "day" | This is the chart group that will load when visitors go to your Charts page and have not clicked on a button to select a specific group. You can select "all" here and it will load all your chart groups within charts.conf
| highcharts_homepage_chartgroup | "homepage" | This allows you to have a different chart group on the front page. Please see the [Charts wiki page](https://github.com/uajqq/weewx-belchertown-new/wiki/Charts).
| highcharts_decimal | "auto" | This allows you to specify a custom decimal point. If set to auto or missing, the default locale decimal point will be used. 
| highcharts_thousands | "auto" | This allows you to specify a custom thousands separator. If set to auto or missing, the default locale thousands separator will be used. 
| googleAnalyticsId | "" | Enter your Google Analytics ID if you are using one
| pi_kiosk_bold | "false" | If you use a Raspberry Pi with a 3.5" screen, this allows you to set the full page's content to bold ("true") or not ("false"). 
| pi_theme | "auto" | Just as with the `theme` option, options are: light, dark, auto. This defines which theme your site will use. Light is a white theme. Dark is a charcoal theme. Auto mode automatically changes your theme to light at the sunrise hour and dark at the sunset hour.
| back_to_top_button_enabled | 0 | Set to 1 to show a floating "back to top" button on all pages.
| back_to_top_button_position | 0 | Position of the button. 0 = right side, 1 = left side.
| back_to_top_button_opacity | 0.8 | Opacity of the button, from 0.1 to 1.0.
| webpage_autorefresh | 0 | If you are not using MQTT Websockets, you can define when to automatically reload the website on a set interval. The time is in milliseconds. Example: 300000 is 5 minutes. Set to 0 to disable this option. 
| reload_hook_images | 0 | Enable or disable the refreshing of images within the hook areas.
| reload_images_radar | 300 | Seconds to reload the radar image if `reload_hook_images` is enabled and MQTT Websockets are enabled. -1 disables this option.
| reload_images_hook_asi | -1 | Seconds to reload images within the `index_hook_after_station_info.inc` if `reload_hook_images` is enabled and MQTT Websockets are enabled. -1 disables this option.
| reload_images_hook_af | -1 | Seconds to reload images within the `index_hook_after_forecast.inc` if `reload_hook_images` is enabled and MQTT Websockets are enabled. -1 disables this option.
| reload_images_hook_as | -1 | Seconds to reload images within the `index_hook_after_snapshot.inc` if `reload_hook_images` is enabled and MQTT Websockets are enabled. -1 disables this option.
| reload_images_hook_ac | -1 | Seconds to reload images within the `index_hook_after_charts.inc` if `reload_hook_images` is enabled and MQTT Websockets are enabled. -1 disables this option.
| show_last_updated_alert | 0 | Enable the alert banner that will show if MQTT Websockets are disabled, and the WeeWx hasn't updated the website information beyond the threshold (see next option)
| last_updated_alert_threshold | 1800 | Number of seconds before considering the information on the page stale and showing an alert in the header. `show_last_updated_alert` must be enabled, and MQTT Websockets disabled. 


### Common Titles under Labels Section to Change
| Name | Default | Description
| ---- | ------- | -----------
| home_page_header | "My Station Weather Conditions" | The header text to show on the Home page
| charts_page_header | "Weather Observation Charts" | The header text to show on the Charts page
| reports_page_header | "Weather Observation Reports" | The header text to show on the Reports page
| records_page_header | "Weather Observation Records" | The header text to show on the Records page
| about_page_header | "About This Site" | The header text to show on the About page
| powered_by | `"Observations are powered by a <a href="/about" target="_blank">Personal Weather Station</a>"` | This allows you to customize the text in the header to your preference.
| footer_copyright_text | "My Weather Website" | This is the text to show after the year in the copyright. 
| footer_disclaimer_text | "Never make important decisions based on info from this website." | This is the text in the footer that displays the weather information disclaimer.



### MQTT Websockets (for Real Time Streaming) Options

| Name | Default | Description
| ---- | ------- | -----------
| mqtt_websockets_enabled | 0 | Set to 1 to enable the real-time streaming website updates from your MQTT Websockets broker (server).
| mqtt_websockets_host | "" | The MQTT broker hostname or IP.
| mqtt_websockets_port | 1883 | The port of the MQTT broker's **Websockets** port. Check your broker's documentation.
| mqtt_websockets_username | None | User name to connect to the MQTT broker (if required).
| mqtt_websockets_password | None | Password to connect to the MQTT broker (if required).
| mqtt_websockets_ssl | 0 | Set to 1 if your broker is using SSL.
| mqtt_websockets_topic | "" | The topic to subscribe to for your weather data. Typically this should end in `/loop`. (e.g. `weather/loop`) depending on your [MQTT] extension settings.
| disconnect_live_website_visitor | 1800000 | The number of seconds after a visitor has loaded your page that we disconnect them from the live streaming updates. The idea here is to save your broker from a streaming connection that never ends. Time is in milliseconds. 0 = disabled. 300000 = 5 minutes. 1800000 = 30 minutes


### Forecast Options

| Name | Default | Description
| ---- | ------- | -----------
| forecast_enabled | 0 | 1 = enable, 0 = disable. Enables the forecast data from Xweather or Pirate Weather Forecast API.
| forecast_provider | "aeris" | The weather forecast provider. Options are `"aeris"` or `"xweather"` (both use the Xweather API; `"aeris"` is kept for backward compatibility) or `"pirateweather"`
| forecast_api_id | "" | Your Xweather API client ID or Pirate Weather API key.
| forecast_api_secret | "" | Your Xweather API client secret.
| forecast_units | "us" | The units to use for the Xweather forecast. Other unit options are: `us`, `si`, `ca` and `uk2`. Check the [Forecast Units](#forecast-units) section for an explanation of the differences.
| forecast_lang | "en" | Change the language used in the forecast (if supported by the provider). Check your provider's API documentation for valid language options.
| forecast_stale | 3540 | The number of seconds before the skin will download a new forecast update. Default is 59 minutes so that on the next archive interval at 60 minutes it will download a new file (based on 5 minute archive intervals (see weewx.conf, archive_interval)). ***WARNING*** 1 hour is recommended. Setting this too low will result in being rate-limited by Xweather. Their free tier gives you 1,000 downloads a day, but **the skin uses 3 downloads per interval to download all the data it needs**. Use at your own risk. 3540 seconds = 59 minutes. 3600 seconds = 1 hour. 1800 seconds = 30 minutes. 900 = 15 minutes.
| forecast_aeris_use_metar | 1 | **Xweather Only** The metar option gets observations located at airports or permanent weather stations. If you select this to 0 to disable METAR, then Xweather will get your weather conditions data from local personal weather stations instead.
| forecast_interval_hours | 24 | **Xweather Only** Determines which forecast is displayed when a new browser session is opened.  It can take one of four values: 0,1,3,24.  If 0 it has the effect of hiding all forecasts.  1, 3 or 24 specify the interval between forecasts.  If forecast_interval_hours is not included in skin.conf and forecast_enabled = 1, a 24 hour interval forecast is displayed with no user options.
| forecast_alert_enabled | 0 | Alerts are only supported for USA and Canada. Set to 1 to enable weather alerts that are included with the Xweather or Pirate Weather data. If you are using MQTT for automatic page updates, the alerts will appear and disappear as they are refreshed with the forecast update interval via `forecast_stale`. 
| forecast_alert_limit | 1 | The number of alerts to show for your location. Max of 10.
| forecast_show_daily_forecast_link | 0 | Show a link beneath each forecast day to an external website with more details of the forecast.
| forecast_daily_forecast_link | "" | **Only applies to Xweather Alerts**. The actual link to the external detailed forecast site of your choosing. You must provide all relevant URL links like location, lat/lon, etc., but you can use `YYYY` to specify the 4 digit year, `MM` to specify the 2 digit month and `DD` to specify the 2 digit day of the forecast link.
|forecast_show_humidity_dewpoint| 0 | **Xweather Only** 0 = disabled, 1 = humidity, 2 = dew point. 
| aqi_enabled | 0 | Enables display of Air Quality Index from Xweather -- NOT available for Pirate Weather currently. Defaults to off. Turn on by setting this to `1`. AQI is read from the nearest reporting station within 50 miles. If no stations are available within 50 miles, no value will be available.
| aqi_location_enabled | 0 | Enables display of the AQI reporting station underneath AQI. Use this option to display where the AQI is being read from--it may be very far away, depending on your location.
| forecast_place | "" | Instead of using `[station].longitude` and `[station].latitude` to determine the forecast, use a different place. Many [place options](https://www.xweather.com/docs/weather-api/reference/places) are available. To verify that forecast data exists for your chosen place, use the [Xweather API Wizard](https://developer.xweather.com/product/api/category). Start by trying the `observations` endpoint. If that doesn't return (correct) data, try using the `conditions` endpoint instead.
| current_conditions | "obs" | There are two options for determining current conditions. The first is the observations (`obs`) endpoint, which provides the most accurate data when available and relevant to your location. The second is the conditions (`conds`) endpoint, which estimates current conditions by interpolating multiple data sources.<br><br>- Use `obs` if it accurately reflects your location.<br>- Use `conds` if `obs` data is unavailable or inaccurate.<br><br>As a fallback, you can set `obs-on-fail-conds`. This attempts the `obs` endpoint first, and if it fails, defaults to `conds`. **Note: this may incur an additional API call and associated charge.**
| current_conditions_stale | 3540 | The number of seconds between updates of the "Current Conditions" request. The default setting minimizes API usage but may show data up to an hour old. Setting this to 840 seconds (14 minutes) improves accuracy but increases API requests.
| current_conditions_timestamp_enabled | 0 | Option to show, in the middle of the "Daily Forecast" line, a timestamp indicating when the latest observations (current conditions) were recorded.


### Earthquake Options

| Name | Default | Description
| ---- | ------- | -----------
| earthquake_enabled | 0 | 1 = enable, 0 = disable. Show the earthquake data on the front page
| earthquake_maxradiuskm | 1000 | The radius in kilometers from your weewx.conf's latitude and longitude to search for the most recent earthquake.
| earthquake_stale | 10740 | The number of seconds after which the skin will download new earthquake data from USGS. Recommended setting is every 3 hours to be kind to the USGS servers. 10800 seconds = 3 hours. 10740 = 2 hours 59 minutes
| earthquake_server | USGS | USGS for USGS website (best for North American Users), GeoNet for NZ GeoNet website (best for NZ users) or ReNaSS for Réseau National de Surveillance Sismique website (best for European Users).
| earthquake_minmag | 2 | Minimum earthquake magnitude to display, from all sources. Earthquakes below this magnitude are ignored.


### Social Options

These are the options for the social media sharing section at the top right of each page. This does not link your site to anything, instead it gives your visitors a way to spread the word about your page on social media. 

| Name | Default | Description
| ---- | ------- | -----------
| facebook_enabled | 0 | Enable the Facebook Share button
| twitter_enabled | 0 | Enable the Twitter Share button
| twitter_owner | "YourTwitterUsernameHere" | **Located under the labels section** - Your Twitter handle which will be mentioned when the share button is pressed.
| twitter_hashtags | "WeeWX #weather" | **Located under the labels section** - The hashtags to include in the share button's text.
| social_share_html | "" | This is the URL which users who click on your social share will be sent back to. Typically set this to your homepage.
| twitter_text | "Check out my website: My Weather Website Weather Conditions" | **Located under the labels section** - This is the text which will get auto-generated for the Twitter share button