The Kiosk page is similar to the Raspberry Pi console page, but with more information for a larger display. Layout remains responsive, so it can be displayed on almost any size screen. It can run on a Raspberry Pi, laptop, wall display, or home dashboard. Like the Pi page, it does not time out when MQTT WebSockets are enabled.

It uses a homepage-like layout with current observations and forecast only. It does not include the navigation bar, logo, `header.inc`, or charts. The `index_hook_after_*.inc` checks are commented out; remove the comment markers from `kiosk.html.tmpl` if you want to re-enable them.

To show this page after reboot on Raspberry Pi OS with LXDE, add the following to the desktop user's autostart file, such as `/home/<user>/.config/lxsession/LXDE-pi/autostart`. Replace the URL with your site.
```
@sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' /home/<user>/.config/chromium/Default/Preferences
@sed -i 's/"exit_type":"Crashed"/"exit_type":"Normal"/' /home/<user>/.config/chromium/Default/Preferences
@chromium-browser --start-fullscreen --kiosk --disable-site-isolation-trials --enable-low-end-device-mode --renderer-process-limit=2 --app=http[s]://<localhost|hostname|IP>/[optional-skin-path/]kiosk.html
@unclutter -idle 0.1
```
The Kiosk page uses the same settings as the homepage unless an override below is set. Add kiosk-specific options under `[Extras]` in `weewx.conf`.

| Name | Default | Description
| ---- | ------- | -----------
| mqtt_websockets_host_kiosk | "" | MQTT broker host for the kiosk page. Use `localhost` if the broker runs on the same machine. If empty, `mqtt_websockets_host` is used and the other kiosk MQTT overrides are ignored.
| mqtt_websockets_port_kiosk | "" | MQTT WebSocket port for the kiosk page. If empty, `mqtt_websockets_port` is used.
| mqtt_websockets_ssl_kiosk | "" | Set to `1` to use SSL/TLS. If empty, `mqtt_websockets_ssl` is used.
| forecast_interval_hours_kiosk | 24 | Initial forecast interval shown when a new browser session opens. Uses the same interval values as the homepage forecast controls.
| aqi_enabled_kiosk | 0 | Enable AQI for the kiosk page. The kiosk shares the [AQI source, scale and sensor age limit](Default-Forecasts-%28NWS-and-Open-Meteo%29#aqi-and-pollutants) with the homepage. It can request AQI independently of the homepage badge. If disabled, the kiosk shows current inside temperature and humidity instead. <br><br> **Please note:**<br>Inside temperature and humidity must be present in `weewx_data.json`. If your site is public, anyone can read those values from the JSON file even if the kiosk page itself is private.
| radar_html_kiosk | "" | Kiosk-specific radar URL or embed HTML. Leave blank to use the homepage radar. For [NWS radar](https://radar.weather.gov), configure the map, hide the menu, then copy the URL into `weewx.conf`.
| radar_width_kiosk | 490 | Width of the radar.
| radar_height_kiosk | 362 | Height of the radar.

If you show inside temperature and humidity, consider shortening the labels for `inTemp` and `inHumidity`.
```
    [[[Labels]]]
        [[[[Generic]]]]
            inTemp = In Temp
            inHumidity = In Humid
```
<img alt="Screenshot 2026-06-10 at 14 21 37" src="https://github.com/user-attachments/assets/fb39e3c9-4b79-4003-9c5a-ef453bbb8658" />

