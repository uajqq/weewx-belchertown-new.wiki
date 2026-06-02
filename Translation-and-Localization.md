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

You can modify the Moment.js date and time formats in the `skin.conf` labels. For supported format strings, see the [Moment.js string format documentation](https://momentjs.com/docs/#/parsing/string-format/).

Default compact forecast and chart dates follow the active locale's day/month order. For example, U.S. English uses month/day while many other locales use day/month. If you set an explicit format such as `MM/DD` or `DD/MM`, New Belchertown uses your explicit format instead of auto-detecting the order.

If dates, times, or time zones look wrong, first check the locale and time zone on your WeeWX server, then restart WeeWX. You can also avoid locale-aware formats and use a manual format. For example, `dddd DD MMM HH:mm` produces values like `Wednesday 15 May 20:25`.

Explanation (this comes right from the moment.js documentation):

* `dddd` gives you full day name, like Saturday. `ddd` would give you short day name like Sat
* `DD` would give you the day's date as a number with a leading 0, like 05. If you want just 5 it would be `D`
* `MMM` gives you the short name of the month like "Jan". If you want "January" it'd be `MMMM`
* `HH` is the hour in 24 hour format with a leading 0, like 02. If you don't want the leading 0 it would be `H`.
* `mm` is the minute with a leading 0, like 08. If you don't want the leading 0, use `m`.

## Measurement System Units

Measurement units for New Belchertown observation values are controlled under `[StdReport]` in `weewx.conf`. See the WeeWX [Customizing reports](https://weewx.com/docs/latest/custom/custom-reports/#changing-unit-systems) guide for unit-system settings.

The units stored in the WeeWX database do **not** control the units shown in generated pages and plots. `[StdConvert]` controls the archive unit system; report output units are separate. See the WeeWX [`StdConvert`](https://weewx.com/docs/latest/reference/weewx-options/stdconvert/) reference for details.

## Getting Help

For WeeWX questions, use the [weewx-user Google Group](https://groups.google.com/g/weewx-user). It is the main place to ask for installation and configuration help.

For New Belchertown bugs or feature requests, open an issue in the [uajqq/weewx-belchertown-new repository](https://github.com/uajqq/weewx-belchertown-new/issues).
