# AI Analytics: course platform

Static site, no build step.

- `index.html`: the platform (dashboard, three modules, course studio)
- `m1-slide-NN.jpg`, `m2-…`, `m3-…`: slide images for modules 1–3
- `*.csv`, `*.md`, `module2.pdf`, `module3.pdf`: case files students download
- `lecture1-deck.html`: Module 1 deck, used for its PDF download
- `support.js`, `deck-stage.js`: runtime, keep next to the HTML files

## Deploy on Vercel
1. Push this folder to a GitHub repository (the contents of this folder go at the repo root).
2. In Vercel: Add New → Project → import the repo.
3. Framework preset: **Other**. Build command: empty. Output directory: `./`.
4. Deploy.

Progress is stored in the browser (localStorage), per device.
