Note: New Belchertown v2.0 requires WeeWX 5.0 or newer.

## Installing New Belchertown skin

1. Download the New Belchertown v2.0 release archive you want to install from [GitHub releases](https://github.com/uajqq/weewx-belchertown-new/releases), or use a local clone while testing unreleased changes.

2. Install the downloaded archive, an unpacked folder, or a local clone:

```
sudo weectl extension install [downloaded tar.gz or folder]
```

   See the WeeWX [`weectl extension`](https://weewx.com/docs/latest/utilities/weectl-extension/) docs for the full command syntax.

3. Review the generated `[StdReport][[new-belchertown]]` section in `weewx.conf`. The v2.0 report uses `skin = new-belchertown` and normally publishes to `HTML_ROOT = new-belchertown`.

4. Customize the skin with the [Skin options](Skin-options).

5. [Restart WeeWX](https://weewx.com/docs/latest/usersguide/running/).

6. Wait for an archive interval, or run `sudo weectl report run` to force an update.

7. Browse to your website. Depending on your `HTML_ROOT`, the skin may be in a `new-belchertown` subdirectory.

## Required configuration

These station settings are required. In `weewx.conf`, under `[Station]`, make sure you have:
* `latitude` - used for forecasting and earthquake data
* `longitude` - used for forecasting and earthquake data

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

## Upgrading from 1.x

New Belchertown v2.0 expects the current option names at runtime. The installer can migrate several old option names during upgrade:

| Old name | v2.0 name |
| -------- | --------- |
| `graph_page_show_all_button` | `chart_page_show_all_button` |
| `graph_page_default_graphgroup` | `chart_page_default_chartgroup` |
| `highcharts_homepage_graphgroup` | `highcharts_homepage_chartgroup` |
| `graphs.conf` | `charts.conf` |

Forecasts are enabled by default in v2.0. The default provider is `nws`, with Open-Meteo fallback, so a forecast API key is no longer required for a basic install. See [Default Forecasts (NWS and Open-Meteo)](Default-Forecasts-%28NWS-and-Open-Meteo%29).
