# Spanish Drill

A small, personal Spanish vocabulary drill app with spaced repetition. It runs
entirely on your phone — no server, no account. Comes pre-loaded with 684
common Spanish words and phrases.

## The files

- `index.html` — the whole app (interface, styling, logic)
- `seed.js` — the starter deck
- `sw.js` — service worker, makes the app work offline
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png` — lets iOS install it
  with an icon

## Put it online (GitHub Pages, free)

The app must be served over HTTPS for offline mode and Home Screen install to
work. GitHub Pages is the easiest free way:

1. Create a GitHub account if you don't have one, then create a new repository
   (for example `spanish-drill`). Public is fine — you can also choose Private
   if you have GitHub Pro, but Pages on a free account requires a public repo.
   Note: the app's data (your progress) is never uploaded anywhere; only these
   app files are public.
2. Upload the six files above to the repository (on the repo page:
   **Add file → Upload files**).
3. In the repository: **Settings → Pages → Source: Deploy from a branch →
   Branch: main, folder: / (root) → Save**.
4. After a minute your app is live at
   `https://YOURNAME.github.io/spanish-drill/`.

Any other static host (Netlify, Cloudflare Pages, your own server) works the
same way — just put the six files in one folder.

## Install it on your iPhone

1. Open the URL in **Safari** on your iPhone.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open it from the new Home Screen icon. From then on it runs full-screen
   and works offline.

## Things to know

- **Your data lives only on your phone.** Removing the app icon from your
  Home Screen deletes your deck and progress. Use **Import / Export →
  Export Backup** now and then and save the file to iCloud Files. Restore
  puts everything back.
- **New words are introduced 20 per day** by default (changeable on the home
  screen) so the 684-card deck arrives gradually.
- **Grading:** Again = see it again in ~10 minutes; Hard = small step; Good =
  normal step (a new card comes back in ~4 days); Easy = big step. Intervals
  grow the more often you get a card right, up to about a year.
- **CSV import:** one card per line, `spanish,english`. Lines with commas
  inside the words can be quoted: `"hola, amigo","hello, friend"`.
  Duplicates (same Spanish word, ignoring accents and el/la/los/las/un/una)
  are skipped.
- **Direction toggle** on the home screen switches between Spanish→English
  and English→Spanish for all cards.
- **Updating the app:** if you replace the files on your host with a newer
  version, bump the `VERSION` string at the top of `sw.js` (e.g. `v2`) so
  phones fetch the new files instead of the cached ones. Your progress is
  unaffected by updates.

## Desktop use

The app works in any desktop browser too (handy for bulk-adding words).
Keyboard shortcuts during review: **Space/Enter** reveals, **1–4** grades
(Again/Hard/Good/Easy). Note that desktop and phone each keep their own
separate progress — there is no sync in phase 1; use export/restore to move
your deck between devices.
