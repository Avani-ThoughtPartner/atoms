# Hydrogen Atom — Orbital Visualizer (standalone)

A single self-contained `index.html` file. No npm, no build step, no
`src` folder, no dependencies to install. Three.js is loaded from a CDN
at runtime.

- 500,000 sampled points via rejection sampling of the real hydrogen
  wavefunction (Laguerre / Legendre polynomials)
- Each point rendered as a small shaded sphere, size 0.3
- Heatmap color scale: navy → blue → cyan → yellow → red → white-hot core

## Run locally

No install needed. Just double-click `index.html` to open it in your
browser — or, for the smoothest experience (some browsers restrict
ES module imports on `file://` URLs), serve it locally:

```bash
npx serve .
```
or, if you have Python:
```bash
python3 -m http.server 8000
```
then open the printed `localhost` URL.

## Deploy to Vercel

1. Push this `index.html` (and this `README.md`) to a new GitHub repo.
2. Go to https://vercel.com/new and import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output
   Directory blank — Vercel will serve `index.html` as a static file.
4. Deploy.

That's it — there's nothing to misconfigure since it's a single static
HTML file with no build process.
