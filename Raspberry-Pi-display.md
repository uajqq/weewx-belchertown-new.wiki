The New Belchertown skin includes a compact `/pi` page for small Raspberry Pi displays, such as a 3.5" TFT screen. When MQTT WebSockets are enabled, the page stays connected and retries automatically after connection errors.

If you're interested in this type of setup, you'll need these items:

* A Raspberry Pi
* An SD card
* A compatible 3.5" display, such as an Adafruit PiTFT HAT
* Raspberry Pi OS installed with [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/installation/installing/raspberry-pi.html)

After the Pi and screen are working, point the browser or kiosk app at your weather site's `/pi` page.

Use `pi_theme = light`, `dark`, `auto`, or `sun` under `[[[Extras]]]` to choose the page theme. In 2.1, `auto` follows the browser color preference with a sunrise/sunset fallback, while `sun` always follows sunrise and sunset.

![raspberry pi light and dark themes](https://user-images.githubusercontent.com/3484775/59552332-7fc22c00-8f53-11e9-8a84-7c3335f47249.png)
