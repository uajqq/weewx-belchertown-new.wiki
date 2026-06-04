# Maintaining a fork

Sometimes, you might want to implement a personal feature or preference that is not supported by the skin. One way you can do this is to create your own fork. This allows you to maintain your own customizations while keeping the rest of the code linked to the main repo for updates. 

## Keep a template fork synced with upstream

The New Belchertown repository currently uses `master` as its default branch. If your fork uses a different default branch name, replace `master` in the commands and workflow below.

1. Fork `https://github.com/uajqq/weewx-belchertown-new` on GitHub.
2. Clone your fork to your machine, and add the main project as `upstream`:

```sh
git clone https://github.com/YOUR-USERNAME/weewx-belchertown-new.git
cd weewx-belchertown-new
git remote add upstream https://github.com/uajqq/weewx-belchertown-new.git
git remote -v
```

3. Make whatever changes you would like, commit them, and push them to your fork.

Now you have your own version of the skin! At any time, you can go your GitHub page and click "Sync Fork" to bring in updates from the main fork, while maintaining your own edits. 

You can also set GitHub to do that automatically:

1. In your fork, add `.github/workflows/sync-upstream.yml`:

```yaml
name: Sync upstream

on:
  workflow_dispatch:
  schedule:
    - cron: "17 6 * * *"

permissions:
  contents: write

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Check out fork
        uses: actions/checkout@v4
        with:
          ref: master
          fetch-depth: 0

      - name: Merge upstream master
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git remote add upstream https://github.com/uajqq/weewx-belchertown-new.git
          git fetch upstream master
          git merge --no-edit upstream/master
          git push origin HEAD:master
```

2. Commit and push the workflow file. If GitHub prompts you to enable Actions for the fork, enable them. If the workflow fails with a permissions error, set the fork's Actions workflow permissions to allow read and write access.

The workflow will run once per day and can also be started manually from the Actions tab. It preserves your fork's commits when Git can merge cleanly. If upstream changes conflict with your edits, the workflow fails instead of overwriting your fork; resolve the conflict manually, then the next run can continue syncing.


## Simple example: remove periods from homepage card headers

The homepage card headers are generated in `skins/new-belchertown/index.html.tmpl`. Some of those headers add a period after the configured label before adding the link, subtitle, or source text. Since the period is part of the generated HTML text, `custom.css` cannot remove it cleanly, and actual changes to the code must be made. 

(If you only want to change the words in a header, change the labels in `weewx.conf`; see [Common Labels](Skin-options#common-labels) and [Translation and Localization](Translation-and-Localization).)

In `skins/new-belchertown/index.html.tmpl`, change:

```diff
-#set $forecast_header_prefix = "%s. " % $forecast_header_label
+#set $forecast_header_prefix = "%s " % $forecast_header_label

-#set $weather_snapshots_prefix = "%s. " % $weather_snapshots_label
+#set $weather_snapshots_prefix = "%s " % $weather_snapshots_label

-#set $earthquake_title = "%s." % $earthquake_title_label
+#set $earthquake_title = "%s" % $earthquake_title_label

-#set $homepage_chartgroup_prefix = "%s." % $homepage_chartgroup_title
+#set $homepage_chartgroup_prefix = "%s" % $homepage_chartgroup_title
```

This removes the generated periods from the forecast, records snapshot, earthquake, and homepage chart-card headers. Reinstall the forked skin or install from your edited local clone, restart WeeWX, then run `weectl report run` or wait for the next archive interval. 

If you've done this in a fork, you will keep getting updates, but your periods will stay gone. 