# Lift Log

A mobile-first workout tracker for lifting routines of 2 to 6 days a week (starting with a 4-day Upper/Lower split) plus cardio. It ships as a single self-contained `index.html` built with React, with no backend. Open the file (or visit the hosted page) and it just works.

**Live app:** https://michaelangelo-kodjoe.github.io/Workout_Tracker/ — installable to your home screen (Add to Home Screen / Install app), and works offline once installed.

## What it does

- **Onboarding**: import a backup or start new, then name, body weight, text size, a short quiz, a suggested routine and the recovery map.
- **Home**: the workout suggested for today, a recovery map showing which muscles are ready to train, and reminders behind the bell.
- **Plan**: your workouts, routine, equipment and exercise rotation. A workout opens full screen for set-by-set logging, with suggested weights, a rest timer and exercise swaps. Cardio is logged from Home or Plan.
- **Progress**: strength (overall, upper, lower and per exercise), the workout calendar, body weight and cardio trends.
- **Settings**: name, units, text size, rest timer, keeping the screen on, move history, and backup and restore.

## How data works

Everything is stored **locally on the device** — there's no backend and no sync. Use **Settings → Back Up & Restore** to export/import a backup; that's the only way to move data between devices or survive clearing browser data.

## Tech notes

This repository holds the **built app**, which is what GitHub Pages serves. The editable source (React components, app logic, styles and the build script) is kept outside this repository.

`index.html` is generated, so changes made to it here are overwritten by the next release. A few supporting files make it installable as a PWA: `manifest.json`, `sw.js` (offline app-shell caching), and the icon PNGs. Browsers require these as separate same-origin files.

## Running locally

Serve the folder locally (the service worker and install features need `http://`, not `file://`):

```bash
python3 -m http.server 8934
```

Then open http://localhost:8934.

## Deployment

This repo is hosted on GitHub Pages, served from the `main` branch. Pushing to `main` updates the live site directly. Pages does not build anything.

A release is a commit on `main` with the newly built `index.html` and a bumped `CACHE_VERSION` in `sw.js`. Browsers only notice a new version by byte-diffing `sw.js`, so without the bump installed copies stay on a stale shell.

### Rollback

1. `git revert <release-commit>` on `main`.
2. Set `CACHE_VERSION` in `sw.js` and `BUILD_ID` in `index.html` to a new, higher value so installed copies notice the change.
3. Push `main`.

## Exercise photos

The demo photos in `photos/` come from the [free-exercise-db](https://github.com/yuhonas/free-exercise-db) project (Unlicense). Where those photos originally came from is unconfirmed, so they are used here for personal use only and would need replacing before any wider or App Store release. They are resized to 260 px wide and kept in one folder so they are easy to swap or remove.
