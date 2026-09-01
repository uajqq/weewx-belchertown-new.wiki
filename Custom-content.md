There are front-page hook locations where you can add custom HTML. Create the file you need in `skins/new-belchertown`, then wait for the next archive interval.

* Below the station info: `skins/new-belchertown/index_hook_after_station_info.inc`
* Below the forecast: `skins/new-belchertown/index_hook_after_forecast.inc`
* Below the records snapshot: `skins/new-belchertown/index_hook_after_snapshot.inc`
* Below the charts: `skins/new-belchertown/index_hook_after_charts.inc`

You can also customize the radar area with `skins/new-belchertown/index_radar.inc`. Start from [`index_radar.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/new-belchertown/index_radar.inc.example) if you want tabs such as Radar plus a station camera. The template variables `$radar_html` and `$radar_html_kiosk` remain available inside that include.

Visual reference:

![New Belchertown Skin Custom Content](https://user-images.githubusercontent.com/3484775/49245323-fba5be00-f3df-11e8-982e-dc6363e9f1d1.png)

## Custom navigation menu

The 2.1 series uses one optional menu include for both desktop navigation and the mobile offcanvas drawer:

1. Copy `skins/new-belchertown/nav-menu-custom.inc.example` to `skins/new-belchertown/nav-menu-custom.inc`.
2. Edit only `nav-menu-custom.inc`. Reorder or remove the supplied list items, or add flat items and dropdowns using the examples in the file.
3. Run `weectl report run` or wait for the next archive interval.

Upgrades do not overwrite `nav-menu-custom.inc`. The menu uses Bootstrap 5 markup; customized Bootstrap 3 attributes such as `data-toggle` and `data-target` need their `data-bs-*` equivalents.

## Custom forecast page
User @ManfredK1968 put together an example of a custom forecast page, for those that wish to compare multiple sources. You can find the discussion [here](https://github.com/uajqq/weewx-belchertown-new/discussions/185#discussioncomment-17181837).
