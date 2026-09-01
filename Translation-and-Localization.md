# Localization

## Philosophy

Most text shown by the New Belchertown skin is defined as labels. You can change those labels in `skin.conf`, but it is safer to copy the values you want to override into `weewx.conf` so your changes survive skin upgrades.

Date and time formatting depends on the system **locale** on the computer running WeeWX.

Display units, such as °C or °F, are controlled from `weewx.conf` like other WeeWX skins.

## Translating the Skin

For supported languages (v2.0 includes language files for Catalan `ca`, Danish `da`, German `de`, Spanish `es`, French `fr`, Italian `it`, Norwegian Bokmal `nb` or `no`, Dutch `nl`, Polish `pl`, Portuguese `pt`, and Swedish `sv`), this can be done with a single setting by changing the global WeeWX report language: 

```
[StdReports]
...
    [[Defaults]]
        lang = [language code here]
```

To tweak any of the labels, copy the labels you want to change into the `[new-belchertown]` report section in `weewx.conf`. Put them under `[[[Labels]]]` and `[[[[Generic]]]]` as shown below:

```
    [[new-belchertown]]
        skin = new-belchertown
        HTML_ROOT = new-belchertown
        [[[Extras]]]
            forecast_enabled = 1
            ... other Extras options here ...
        [[[Labels]]]
            [[[[Generic]]]]
                home_page_header = "New Belchertown Weather Conditions"
                twitter_owner = PatOBrienPhoto
                twitter_hashtags = "PWS #weewx #weather #wx"
                rain = My Custom Rain Label
                charts_page_all_button = All
```

Set `belchertown_locale` only when you need to override the server locale. The matching locale must be installed on the WeeWX server.

## A Note About Date and Time Formatting in Your Locale

The 2.1 series uses Day.js instead of Moment.js, but retains Moment-compatible date and time format tokens. You can modify those formats in the `skin.conf` labels. See the [Day.js format documentation](https://day.js.org/docs/en/display/format) and its LocalizedFormat plugin tokens.

Default compact forecast and chart dates follow the active locale's day/month order. For example, U.S. English uses month/day while many other locales use day/month. If you set an explicit format such as `MM/DD` or `DD/MM`, New Belchertown uses your explicit format instead of auto-detecting the order.

If dates, times, or time zones look wrong, first check the locale and time zone on your WeeWX server, then restart WeeWX. You can also avoid locale-aware formats and use a manual format. For example, `dddd DD MMM HH:mm` produces values like `Wednesday 15 May 20:25`.

Common format tokens:

* `dddd` gives you full day name, like Saturday. `ddd` would give you short day name like Sat
* `DD` would give you the day's date as a number with a leading 0, like 05. If you want just 5 it would be `D`
* `MMM` gives you the short name of the month like "Jan". If you want "January" it'd be `MMMM`
* `HH` is the hour in 24 hour format with a leading 0, like 02. If you don't want the leading 0 it would be `H`.
* `mm` is the minute with a leading 0, like 08. If you don't want the leading 0, use `m`.

## Localizing charts

Chart-facing text in `charts.conf` can reference the active `[Labels][Generic]` dictionary with `${label_key}`. The token works in chart-group titles and page content, button text, credits, chart titles/subtitles, series names, y-axis labels and threshold labels, and categorical x-axis labels. Use `$$` for a literal dollar sign.

```
[day]
    title = "${charts_page_header}"
    button_text = "${snapshot_period_day}"
    [[temperature]]
        title = "${outTemp}"
        [[[outTemp]]]
            name = "${outTemp}"
```

An unknown token is left unchanged and logged once with its `charts.conf` context.

Highcharts range-selector labels are in `[Labels][Generic]` under names beginning with `charts_range_selector_`. Export and context-menu strings are in `[Texts][[Highcharts]]`. To override a menu string in `weewx.conf`:

```
    [[new-belchertown]]
        [[[Texts]]]
            [[[[Highcharts]]]]
                downloadPNG = "Save PNG image"
                viewFullscreen = "Open full screen"
```

## Measurement System Units

Measurement units for New Belchertown observation values are controlled under `[StdReport]` in `weewx.conf`. See the WeeWX [Customizing reports](https://weewx.com/docs/latest/custom/custom-reports/#changing-unit-systems) guide for unit-system settings.

The units stored in the WeeWX database do **not** control the units shown in generated pages and plots. `[StdConvert]` controls the archive unit system; report output units are separate. See the WeeWX [`StdConvert`](https://weewx.com/docs/latest/reference/weewx-options/stdconvert/) reference for details.

In the 2.1 series, `forecast_units = auto` follows `[StdConvert] target_unit`: `US` selects `us`, `METRIC` selects `ca`, and `METRICWX` selects `si`. Set an explicit forecast unit value if the forecast should differ.

Set `unit_switching = 1` under `[[[Extras]]]` to let visitors temporarily select Default, US Customary, UK, Metric, Scandinavia, Canada, or Nautical units. The browser stores the visitor choice locally; it does not modify `weewx.conf`, the archive, or NOAA text reports.

## Getting Help

For WeeWX questions, use the [weewx-user Google Group](https://groups.google.com/g/weewx-user). It is the main place to ask for installation and configuration help.

For New Belchertown bugs or feature requests, open an issue in the [uajqq/weewx-belchertown-new repository](https://github.com/uajqq/weewx-belchertown-new/issues).
