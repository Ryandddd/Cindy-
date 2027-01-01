# Cindy workout tracker

A 20-minute Cindy AMRAP timer (5 pull-ups, 10 push-ups, 15 air squats) with a round counter,
weekly 5-day goal, streaks, personal best, and a lifetime rep dashboard. Works offline once installed.

## Put it online with GitHub Pages (free)

1. Sign in to your PERSONAL GitHub account and create a new repository named `cindy`. Set it to Public.
2. On the repository page choose "uploading an existing file", drag in ALL files from this folder
   (index.html, sw.js, manifest.webmanifest, and the four .png icons), then click Commit changes.
3. Go to Settings > Pages. Under "Build and deployment" set Source to "Deploy from a branch",
   Branch `main`, folder `/ (root)`, and Save.
4. After a minute or two your page is live at https://YOURNAME.github.io/cindy/

## Put it on your iPhone

1. Open that address in Safari.
2. Tap Share, then Add to Home Screen.
3. Open it once from the new icon while you have a connection so it can save itself for offline use.
   Always open it from that icon after that.

## Updating later

Replace the changed files in the repository. Also change `CACHE = 'cindy-v1'` in sw.js
to `cindy-v2` (then v3, and so on) so phones download the new version.

## Your data

Workouts are saved only in your phone's browser storage. Use History > Copy backup now and then.
This page has its own storage, so workouts logged in any earlier version of the tracker do not carry over.
Use Copy backup there and Restore here if you want to bring them across.
