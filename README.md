# Exercise finder

A phone-first exercise finder for home training (bench, dumbbells and bodyweight on by default). It has seven ready-made workouts that each pair two muscle groups (for example Chest + Triceps), with tick-off as you go. Exercises are grouped by the main muscle they work, with start and finish photos, how-to steps, a coaching cue, a common mistake and suggested sets and reps.

It works like a phone app: bottom tabs for Workouts, Exercises and My list, and it can be installed to the home screen (Chrome menu → **Add to Home screen** / **Install app**) with offline support.

It is a static site: `index.html`, photos in `img/`, `manifest.webmanifest`, `sw.js` (offline cache) and `icons/`. No build step.

## Deploy on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick this repository and the `main` branch.
3. Build settings: Framework preset **None**, build command **empty**, build output directory **`/`**.
4. **Save and Deploy**. Every push to `main` redeploys; other branches get preview URLs.

`_headers` sets long caching for photos and keeps `sw.js` uncached so updates roll out.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Credits

Exercise photos and muscle data: [yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain, Unlicense).
