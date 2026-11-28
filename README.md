# Cookies Club — Montréal 🍪

A public map of every cookie I've tasted in Montreal, each one rated and located, plus a private tool to run blind cookie-tasting contests with friends.

**Live:** [cookies.zucchinistudio.com](https://cookies.zucchinistudio.com/)

![The map, light theme](docs/screenshots/map-light.png)

## Highlights

- **Interactive map** built on MapLibre GL with a simplified custom style, light and dark themes, and a list view sorted by distance, name or rating.
- **Works without WebGL.** When WebGL fails (a WebKit bug on some iPhones), the map switches to Leaflet with raster tiles pre-rendered from the same style: 10,680 tiles rendered with headless Chrome and served as static assets by the CDN. Same look, no GPU needed.
- **Add a cookie from a Google Maps link.** A parser handles the different link formats produced by each device and share path.
- **Admin area** behind a signed session, with drag-and-drop reordering, installable as an app.
- **Blind tasting contests** (private for now): create a contest from the admin, guests fill in their ballot on their phone through a QR code, and the ranking is revealed on a big screen. French and English, not indexed.
- **Free to run.** No paid third-party service: Vercel Blob was dropped once it was clear that every tile counted as a billable operation.
- **Tested.** 86 test files (Vitest, Testing Library) and a load-test script that drives real browsers.

![A cookie card: rating, review, address, directions](docs/screenshots/cookie-card.png)

| Dark theme with the list | A cookie card on mobile |
|---|---|
| ![List view, dark theme](docs/screenshots/list-dark.png) | ![Cookie card on mobile](docs/screenshots/cookie-card-mobile.png) |

## Built with

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · PostgreSQL (Neon) · MapLibre GL · Leaflet · Vitest · Playwright · Vercel

Built with Claude Code, spec first: each feature starts with a written spec and plan (`docs/superpowers/`), then automated tests.

## Running locally

```bash
npm install
vercel env pull .env.local --yes
npm run db:migrate
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

The `predev` and `prebuild` scripts copy the MapLibre worker from `node_modules` to `public/`. Those files are gitignored and regenerated on every install or build.

### Environment variables

- `DATABASE_URL`: Postgres (Neon, provisioned through the Vercel integration).
- `ADMIN_PASSWORD`: password for `/admin`.
- `ADMIN_SESSION_SECRET`: secret used to sign the admin session cookie.
- `NEXT_PUBLIC_MAP_STYLE_URL_LIGHT` / `NEXT_PUBLIC_MAP_STYLE_URL_DARK`: optional fallback MapLibre style, used if the default tile provider (OpenFreeMap) goes down.
- `NEXT_PUBLIC_TILES_BASE_URL`: optional base URL for the raster fallback tiles if they are ever served from outside the site (empty means `public/tiles`, the default).

## Tests

```bash
npm test
```

## Raster fallback tiles

When WebGL fails for a visitor, the map switches automatically to Leaflet and the pre-rendered tiles committed in `public/tiles/`. The switch is remembered in `localStorage.cmtl_renderer`; to force it in development, run `localStorage.setItem('cmtl_renderer', 'raster')` and reload.

Regenerate the tile pyramid (zoom 11 to 16 plus a margin, light and dark themes, island of Montreal) **only** if the palette, the layer filter (`simplifyStyle`) or the OSM base change:

```bash
npm run tiles:render   # about 15 min: headless Chrome render to public/tiles, to be committed
```

For any visual change, bump `PATH_VERSION` in `scripts/render-tiles.mjs` **and** the `tiles/v1/…` path in `src/lib/tile-math.ts` and `src/components/RasterMap.tsx` before regenerating, so browser caches are invalidated.

## License

The source code is released under the [MIT License](LICENSE). The Cookies Club brand assets (logo, banner, cookie artwork, icons), the screenshots and the content of the live site are **not** covered and remain all rights reserved. Fonts and map data keep their own licenses: see [LICENSE](LICENSE) for details. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
