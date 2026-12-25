MQTT is a publish/subscribe system commonly used by IoT devices. It also works well for live weather websites.

MQTT WebSockets let the browser connect to an MQTT broker, subscribe to a topic, and receive updates without reloading the page.

### Security warning: MQTT WebSocket settings are public

When MQTT WebSockets are enabled, the browser needs the broker host, port, topic, username, and password to connect. New Belchertown writes those values into the generated page JavaScript (JS), so any visitor can see them with browser developer tools.

Treat any `mqtt_websockets_*` username and password as public credentials. Do not reuse your WeeWX publishing account, broker admin account, or any account that can publish messages or read private topics.

New Belchertown only sends MQTT authentication settings when `mqtt_websockets_username` is nonempty. If you set `mqtt_websockets_password` without a username, the browser connection ignores the password and connects without auth.

To mitigate this risk:

* Create a dedicated MQTT user only for website visitors.
* Restrict that user with broker ACLs to subscribe-only access for the exact public weather topic, such as `weather/loop`.
* Do not allow that user to publish, subscribe to wildcard topics such as `#` or `weather/#`, or read topics containing private sensor data.
* Use TLS/WSS by enabling `mqtt_websockets_ssl = 1` and serving the website over HTTPS. This protects traffic in transit, but it does not hide credentials from visitors.
* Keep sensitive values out of MQTT payloads and topic names. Anything sent to the browser should be considered public.
* Rotate the MQTT WebSocket password if it was previously shared with a publisher, admin, or broader broker account.

You need an MQTT broker, also called a server. You can run your own broker or use a hosted broker.

Your WeeWX server **publishes** weather data to the broker with the [weewx-mqtt](https://github.com/weewx/weewx/wiki/mqtt) extension. Visitors to your site **subscribe** to that data through New Belchertown's MQTT WebSocket support.

### How live readings and reports refresh

LOOP packets update live readings as they arrive. Daily highs, lows and maximum gusts come from the generated `weewx_data.json` report. Refreshing these statistics preserves the live MQTT readings.

* After an ARCHIVE packet, the browser waits 10 seconds for WeeWX to publish the report. If the request fails or the report is behind the packet, it retries up to four times at 15-second intervals.
* The browser also checks for a report after one archive interval plus 10 seconds, even if it misses an ARCHIVE packet. When a hidden tab becomes visible again, the browser checks immediately.
* When the browser detects a newer report, it refreshes the forecast where available and schedules the homepage charts to reload. The Pi and kiosk pages skip chart refreshes.

If live readings change but daily statistics stay fixed, check that your web server is publishing an updated `json/weewx_data.json` after each archive interval.

### Example publisher configuration

A sample `weewx-mqtt` configuration is below. These settings belong to the `weewx-mqtt` extension, not New Belchertown `[Extras]`. Update them for your broker and unit preferences.

```
[StdRESTful]
    [[MQTT]]
        server_url = mqtt://username:password@mqtt.hostname:port/
        topic = weather
        unit_system = US
        binding = archive, loop
        aggregation = aggregate

        # Optional, only if your broker requires TLS:
        # [[[tls]]]
        #     ca_certs = /etc/ssl/certs/ca-certificates.crt
        #     tls_version = tlsv12
```

For `weewx-mqtt` questions, use the [weewx-user Google Group](https://groups.google.com/g/weewx-user).

### Live update status and timeout behavior

On standard pages, New Belchertown disconnects live updates after `disconnect_live_website_visitor` milliseconds. The default is 30 minutes. Set `disconnect_live_website_visitor = 0` to disable that timeout, or add `?stayconnected=true` to a page URL for a single browser session.

The `/pi` and `kiosk.html` pages are display pages and do not use the visitor timeout.

If no MQTT message is received for `last_updated_alert_threshold` seconds, the browser marks the connection as lost and shows a continue button. Clicking the button reconnects. The status line also includes an info button on standard pages; it opens live update details, including the displayed time, exact time, status, and latest MQTT packet fields.

When `unit_switching = 1`, MQTT values are converted to the visitor's selected unit system. With switching disabled, the browser still normalizes raw MQTT values back to the report's configured display units. Publish unit metadata or conventional suffixed fields such as `_C`, `_mps`, `_mbar`, and `_mm` so the source unit is unambiguous.

### MQTT Brokers

#### Install your own MQTT Broker
If you want to run your own MQTT broker, you can set one up on your own server. A good online tutorial can be found [here](https://medium.com/gravio-edge-iot-platform/how-to-set-up-a-mosquitto-mqtt-broker-securely-using-client-certificates-82b2aaaef9c8). The original (possibly outdated now, but still very helpful) tutorial from Pat can be found archived [here](https://web.archive.org/web/20240412180952/https://obrienlabs.net/how-to-setup-your-own-mqtt-broker/).

#### Use a Public Broker
Public brokers are useful for testing, but they can change limits, ports, or access rules. Check each broker's current terms before relying on it for a public site.
Assume public broker topics and payloads can be read by other broker users.

* [HiveMQ Public Broker](https://www.mqtt-dashboard.com)
* [test.mosquitto.org](https://test.mosquitto.org)
* [You can also try some from this list](https://github.com/mqtt/mqtt.github.io/wiki/public_brokers)
