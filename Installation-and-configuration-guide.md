**New Belchertown requires WeeWX 5.0 or newer.**

## Installing New Belchertown skin

0. Make a backup of your prior installation!!

1. Download the New Belchertown release archive you want to install from [GitHub releases](https://github.com/uajqq/weewx-belchertown-new/releases).

2. Install the downloaded archive, an unpacked folder, or a local clone:

```
weectl extension install [downloaded tar.gz or folder]
```

   See the WeeWX [`weectl extension`](https://weewx.com/docs/latest/utilities/weectl-extension/) docs for the full command syntax.

3. Review the generated `[StdReport][[new-belchertown]]` section in `weewx.conf`. Adjust any settings as needed.

4. Customize the skin with the [Skin options](Skin-options).

5. [Restart WeeWX](https://weewx.com/docs/latest/usersguide/running/).

6. Wait for an archive interval, or run `weectl report run` to force an update.

7. Browse to your website.

## Required configuration

These station settings are required. In `weewx.conf`, under `[Station]`, make sure you have:
* `latitude` - used for forecasting and earthquake data
* `longitude` - used for forecasting and earthquake data

## Recommended: Skyfield almanac data

Older versions of WeeWX use the old Pyephem package for sun/moon data. That package has been deprecated and is getting more and more out of date. It's strongly advised to install the newer Skyfield extension for much more detail and accuracy, especially with the new 2.0 features. See https://github.com/roe-dl/weewx-skyfield-almanac for details. 

## Minimal report stanza

The installer normally creates or updates this for you. If you are configuring by hand, use this structure:

```
[StdReport]
    [[new-belchertown]]
        skin = new-belchertown
        HTML_ROOT = new-belchertown
        enable = true
        [[[Extras]]]
            # Add only the options you want to override.
```

Values in `weewx.conf` survive skin upgrades. Avoid editing `skins/new-belchertown/skin.conf` directly unless you are developing the skin itself.

## Upgrading from 2.1 to 2.2

If you use local air quality sensors, check how often they report. By default, the skin ignores readings older than two hours. Adjust `aqi_local_max_age` under `[[[Extras]]]` if your sensor reports less often. See [AQI settings](Default-Forecasts-%28NWS-and-Open-Meteo%29#choosing-a-scale).

GeoNet users can optionally set a northern boundary for earthquake results. See [Earthquake options](Skin-options#earthquake-options).

## Upgrading from 1.x

The installer will automatically upgrade your existing Belchertown installation. The old folder will still be there: `skins/Belchertown`. Make sure you copy over any custom files into the new folder, `skins/new-belchertown`. The most important file for most users to copy will be `charts.conf`. If you still have the old `graphs.conf`, copy that over and rename it. 

The installer can migrate several old option names during upgrade, but not all. The following files and options have changed names. The skin will warn you for now, but in the future these will just stop working, so make sure you change them if the installer doesn't do it for you. 

| Old name | v2.0 name |
| -------- | --------- |
| `graph_page_show_all_button` | `chart_page_show_all_button` |
| `graph_page_default_graphgroup` | `chart_page_default_chartgroup` |
| `highcharts_homepage_graphgroup` | `highcharts_homepage_chartgroup` |
| `graphs.conf` | `charts.conf` |

Forecasts are enabled by default. The default provider is `nws`, with Open-Meteo fallback, so a forecast API key is no longer required for a basic install. See [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
