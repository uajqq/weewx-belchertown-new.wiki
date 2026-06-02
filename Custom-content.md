There are front-page hook locations where you can add custom HTML. Create the file you need in `skins/Belchertown`, then wait for the next archive interval.

* Below the station info: `skins/Belchertown/index_hook_after_station_info.inc`
* Below the forecast: `skins/Belchertown/index_hook_after_forecast.inc`
* Below the records snapshot: `skins/Belchertown/index_hook_after_snapshot.inc`
* Below the charts: `skins/Belchertown/index_hook_after_charts.inc`

You can also customize the radar area with `skins/Belchertown/index_radar.inc`. Start from [`index_radar.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/Belchertown/index_radar.inc.example) if you want tabs such as Radar plus a station camera. The template variables `$radar_html` and `$radar_html_kiosk` remain available inside that include.

Visual reference:

![New Belchertown Skin Custom Content](https://user-images.githubusercontent.com/3484775/49245323-fba5be00-f3df-11e8-982e-dc6363e9f1d1.png)
