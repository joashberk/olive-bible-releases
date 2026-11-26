# Olive Bible content releases

Approved content for the Olive Bible app. Each release (`vYYYY.MM.DD`) is pinned to its own commit.
`latest.json` names the newest and `releases.json` lists them all, each with a `base` address that never changes:

    <base>data/bible/index.json   e.g. https://cdn.jsdelivr.net/gh/joashberk/olive-bible-releases@<commit>/data/bible/index.json

The `data/` folder has the same layout and file shapes as the app's own `data/` folder. Every version of every olive
stays available at `data/olives/<id>/v<N>.json`, so a correction never rewrites what someone already studied.

Only content a person approved is here. Credits the sources require are in `data/credits.json`.
