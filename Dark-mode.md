New Belchertown has three theme modes: **dark**, **light**, and **auto**. The default is `auto`, which uses the station `latitude` and `longitude` in `weewx.conf` to switch to dark mode at sunset and light mode at sunrise.

The menu includes a toggle button that lets each visitor switch between light and dark mode.

**Auto mode and the toggle:** If a visitor uses the toggle while auto mode is enabled, auto mode is disabled for that visitor's current session. Closing and reopening the tab restores auto mode.

Visitors can also restore auto mode by adding `?theme=auto` to the URL.

## Theme Override with URL Option

Add `?theme=dark` or `?theme=light` to the site URL to force a theme. Example: `https://belchertownweather.com/?theme=dark`

Using a URL override disables auto mode for that session. To return to auto mode, use `?theme=auto` or close and reopen the tab.
