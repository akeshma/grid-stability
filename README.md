# grid-stability

Interactive Arabic power system stability simulations (illustrative values, educational use).

Live site (GitHub Pages): https://akeshma.github.io/grid-stability/
Each day: https://akeshma.github.io/grid-stability/day-NN/ (e.g. `/day-01/`)

```
grid-stability/
├─ index.html          series page: all 30 days, live ones are clickable
├─ assets/             presenter.jpg, og-home.png, days.js (DAYS titles, series colors, const LIVE=[...])
├─ lessons/            lesson library: index.html, data.js, pdf/day-NN.pdf, slides/day-NN/NN.jpg
├─ tools/              build_lessons.py (adds a day's carousel PDF to lessons/)
├─ day-NN/             index.html (the simulation) + og.png (1200×630 link preview)
├─ 404.html            "not found" page; also sends /grid-stability/7 to /day-07/
├─ templates/          day-template.html, starting point for each new day
└─ .nojekyll           serve files as-is (no Jekyll build)
```

## Publishing
GitHub Pages serves the `main` branch, root folder (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
Every push to `main` republishes in about a minute. No build step, no credits.

## Add a new day (e.g. day 3)
1. Copy `templates/day-template.html` to `day-03/index.html`.
2. Replace every `{{...}}`: `{{NN}}` = 03, `{{N_AR}}` = ٣, `{{SIM_NAME}}`, `{{DAY_TITLE}}`, `{{ONE_SENTENCE}}`.
3. Put the simulation inside `<main>`. For a time-domain sim keep the status strip, speed chips (1×/0.5×/0.25×) and `SimKit`; for a static sim delete them.
4. Add `day-03/og.png` (1200×630, same style as day-01/og.png).
5. In `assets/days.js`, change `const LIVE=[1,2];` to `const LIVE=[1,2,3];`.
6. Push to `main`. Never edit or rename a day folder after its post is live.

All links inside pages are relative (`../`, `day-01/`), so the site works under the `/grid-stability/` path.
Absolute URLs appear only in the `og:` / `twitter:` / canonical tags.

## Add a day's carousel to the lesson library
```
python3 tools/build_lessons.py 3=/path/to/Day03-carousel.pdf
```
Copies the PDF to `lessons/pdf/day-03.pdf`, renders each page to `lessons/slides/day-03/NN.jpg`
(720 px, JPEG) and rewrites `lessons/data.js`. Needs poppler (`pdftoppm`, `pdfinfo`).
Link to one day: `https://akeshma.github.io/grid-stability/lessons/#day-03` (opens the viewer).

## Check a link preview before posting
- LinkedIn: https://www.linkedin.com/post-inspector/ (also refreshes a cached preview)
- Add a tag per platform to see where clicks come from: `/day-01/?utm_source=linkedin`
