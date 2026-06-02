The About and Records pages can include custom HTML. Create the files in `skins/new-belchertown`. They should not be overwritten during skin upgrades, but keep a backup.

- Create (or edit) the `skins/new-belchertown/about.inc` and `skins/new-belchertown/records.inc` files with your text editor.
  - These files support full HTML.
  - You can start from [`about.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/new-belchertown/about.inc.example) and [`records.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/new-belchertown/records.inc.example). Rename the file to remove `.example`, then edit it.
- To customize the generated records table/cards, create `skins/new-belchertown/records-table.inc`. Start from [`records-table.inc.example`](https://github.com/uajqq/weewx-belchertown-new/blob/master/skins/new-belchertown/records-table.inc.example), rename it, then edit it.
- Wait for an archive interval for the pages to be generated.
