Belchertown skin comes with a smaller website tailored for the Raspberry Pi 3.5" TFT screen. When used with MQTT Websockets, the timeout is disabled by default so it's always connected. If there's a connection error, the Pi page will keep retrying to connect to the MQTT Websocket server. This means once you're setup you can set it and forget it. 

If you're interested in this type of setup, you'll need these items:
* A Raspberry Pi.
* An SD card for the Raspberry Pi
* The [Adafruit 3.5" Raspberry Pi TFT Screen Hat](https://amzn.to/2KiZxso) (other models may work, your experience may vary)
* Get the Raspberry Pi set up with the easy NOOBS installer and get it updated.
* Once it's set up and the screen is also set up, set the skin to Kiosk mode. 
* Point your new Raspberry Pi Kiosk to your weather website's `/pi` page, and you should be good to go!

![raspberry pi light and dark themes](https://user-images.githubusercontent.com/3484775/59552332-7fc22c00-8f53-11e9-8a84-7c3335f47249.png)