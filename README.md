# AVA Window Co.

Window cleaning landing page — React + TypeScript + Tailwind CSS v4 + Motion,
built with Vite and bundled to a single self-contained `index.html`.

## Structure

- `site/` — source project (components, styles, Vite config)
- `index.html` — the built, deployable single-file output (already built; drag-and-drop
  ready for Netlify/Vercel as-is)

## Develop

```bash
cd site
npm install
npm run dev
```

## Build

```bash
cd site
npm run build        # outputs site/dist/index.html
cp dist/index.html ../index.html   # publish to repo root
```

## Notes

- `site/src/App.tsx` contains all three page sections (hero, before/after carousel,
  job-footage showcase).
- The before/after carousel currently uses generated placeholder SVG panels
  (`panelSVG()` in `App.tsx`) — swap in real job photos there.
- The footage showcase points at placeholder paths (`/footage/*.mp4`) — replace
  `VIDEOS` in `App.tsx` with real video URLs.
