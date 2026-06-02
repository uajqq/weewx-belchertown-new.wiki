The About and Records pages can include custom HTML. Create the files in `skins/Belchertown`. They should not be overwritten during skin upgrades, but keep a backup.

- Create (or edit) the `skins/Belchertown/about.inc` and `skins/Belchertown/records.inc` files with your text editor.
  - These files support full HTML.
  - You can start from [`about.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/Belchertown/about.inc.example) and [`records.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/Belchertown/records.inc.example). Rename the file to remove `.example`, then edit it.
- To customize the generated records table/cards, create `skins/Belchertown/records-table.inc`. Start from [`records-table.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/Belchertown/records-table.inc.example), rename it, then edit it.
- Wait for an archive interval for the pages to be generated.
