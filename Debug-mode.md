New Belchertown debug mode shows what the skin is doing, including chart settings and MQTT payload data.

To use it:

1. Set `belchertown_debug = 1` under `[StdReport][[new-belchertown]][[[Extras]]]`, restart WeeWX, and regenerate the report.
2. Visit your site with `/?debug=true` added to the URL. Example: `https://belchertownweather.com/?debug=true`
3. Keep `minify = 0` while debugging custom JavaScript or CSS so browser errors point to readable files.
4. Open your browser's JavaScript console:
   * Chrome or Edge: Menu > More Tools > Developer Tools > Console
   * Firefox: Menu > More Tools > Web Developer Tools > Console
   * Safari: Develop > Show JavaScript Console
5. Use the console output to inspect the data and settings being used by the page.
