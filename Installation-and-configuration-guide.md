Note: You must be running WeeWx 4.0 or newer!

## Installing Belchertown skin

1) Download [the latest release](https://github.com/uajqq/weewx-belchertown-new/releases).

2) Run the installer as below. Replace `x.x` with the version number that you've downloaded. You can also point the installer at the Belchertown folder, if you've already unpacked it or if you have cloned the repo locally.

```
sudo weectl extension install weewx-belchertown-x.x.tar.gz
```

3) Edit your `weewx.conf` to [add the required configuration](#required-configuration) (see below). 

4) Tailor the skin to meet your needs using the [custom option variables. There's a lot of them](https://github.com/uajqq/weewx-belchertown-new/wiki/Skin-options).

5) [Restart weewx](https://weewx.com/docs/5.1/quickstarts/pip/#run-weewxd).

6) Wait for an archive period, or run `sudo weectl report run` to force an update.

7) Browse to your website to see the skin. It may be in a belchertown subdirectory.

## Required configuration

These settings need to be enabled in order for the skin to work. Within `weewx.conf`, under `[Station]` make sure you have: 
* `latitude` - used for forecasting and earthquake data
* `longitude` - used for forecasting and earthquake data