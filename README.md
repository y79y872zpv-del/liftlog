# Lift Log

A small offline web app for logging a two-session strength program: sets, reps, weight, RIR and rest, with a target for every exercise based on your last session.

## Install on iPhone

1. Open this site's address in **Safari** (for example `https://YOUR-USERNAME.github.io/liftlog/`).
2. Tap **Share**, then **Add to Home Screen**. Keep **Open as Web App** switched on, then tap **Add**.
3. Open Lift Log from the new Home Screen icon from now on. The Home Screen app keeps its own data, separate from Safari.

## Your data

Everything is saved on the phone, inside the Home Screen app. Nothing is sent to this website or anywhere else.
Use **Settings → Back up to Files** every couple of weeks and save the file to iCloud Drive.
If you ever reinstall the app or change phones, use **Settings → Restore from backup**.

## Updating

Upload the changed files over the old ones. In `sw.js`, change `liftlog-v1` to `liftlog-v2` (and so on) so phones pick up the new version.
Then fully close the app and reopen it, twice.

## Files

All files sit together in one folder, with no subfolders:
`index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.
