This is an **example config** and may need small path changes for your site.

This config places the default WeeWX skin under `/weewx` and New Belchertown at the root of the generated site.

1. Edit `weewx.conf`, find `[StdReport]`, and set the default `HTML_ROOT` to a subdirectory such as `/var/www/html/weewx`. If your site uses `/home/weewx/public_html`, use `/home/weewx/public_html/weewx`.

2. Then set New Belchertown's report output to the web root. Adjust the path for your install.

```
    [[new-belchertown]]
        HTML_ROOT = /var/www/html
        skin = new-belchertown
```

3. Optional: Back up the current `HTML_ROOT`, then remove old generated WeeWX files so New Belchertown can create a clean site. This prevents stale duplicate data.

4. Restart WeeWX and let it generate files on the next archive interval.
