# Lifts

A workout journal that runs in the browser and installs on a phone's Home Screen.
Log sets, repeat your last workout, and see progress and PRs for each exercise.

## Install on iPhone

1. Open the site in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Open Lifts from the new icon and log there. The installed app keeps its own
   storage, so workouts logged in Safari don't appear in it.

After the first time you open it, it works offline.

## Where your data lives

Workouts are saved only on your phone. Nothing is uploaded. Use **Export Backup**
to save a copy to iCloud Drive or Files, and **Import Backup** to restore it.
Deleting the app deletes its data.

## Files

- `index.html`: the whole app (no build step)
- `sw.js`: offline support
- `manifest.webmanifest`, `icons/`: Home Screen name and icon
