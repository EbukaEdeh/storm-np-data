# storm-np-data

Live NP data for the Storm NP Team Build app.

The APK ships with a bundled copy of `roster.js` and `icons.js`. On launch it
fetches these two files from here; if the content differs, the app shows an
"NP data updated" pill with **Update / Later / minimise**.

## Updating

1. Edit `roster.js` (character list + NP/DP values) and/or `icons.js` (portraits).
2. Commit and push to `main`.
3. Open the app. The pill appears. Tap **Update**.

No new APK is needed for roster changes.

## Adding a character

- Add the row to `roster.js`
- Add `"Name|Form": "img/ch/charaXXX.webp"` to `icons.js`
- Put the image in `img/ch/` (same layout as the app)

If the portrait is missing from the APK, the app falls back to fetching it from
this repo automatically.
