# Exercise finder

A phone-first exercise finder for home training (bench, dumbbells and bodyweight on by default). It has seven ready-made workouts that each pair two muscle groups (for example Chest + Triceps), with tick-off as you go. Exercises are grouped by the main muscle they work, with start and finish photos, how-to steps, a coaching cue, a common mistake and suggested sets and reps.

It is a single static page: `index.html` plus photos in `img/`. No build step.

## Deploy on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick this repository and the `main` branch.
3. Build settings: Framework preset **None**, build command **empty**, build output directory **`/`**.
4. **Save and Deploy**. Every push to `main` redeploys; other branches get preview URLs.

`_headers` sets long caching for photos.

## Run locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Credits

Exercise photos and muscle data: [yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain, Unlicense).
