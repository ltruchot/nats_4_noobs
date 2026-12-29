# Wildlive

Interactive 3D globe with real-time SSE streaming.

**Demo:** https://wildlive.onrender.com/

## Stack

- **Runtime**: Bun
- **Framework**: Hono
- **Frontend**: Datastar + Rocket (Web Components)
- **3D**: Globe.gl / Three.js

## Datastar Pro is required, and is not in this repository

The page cannot work without Datastar. This project uses **Datastar Pro**: its bundle is
imported by `wildlive/static/main.ts` from `wildlive/lib/vendor.js`. That file is licensed
software and cannot be shared, so it is git-ignored: a fresh clone does not build until you
put your own copy there.

- **With a Datastar Pro license**: download the bundle from your Datastar Pro account and
  save it as `wildlive/lib/vendor.js`.
- **Without one**: the free, public Datastar bundle exists and covers most of the page
  (signals, `data-*` attributes, `@get`, the SSE stream). What it does not have is
  **Rocket**, the Pro tool for web components, which this project uses for the globe
  (`<rocket-globe>`, declared in `wildlive/src/views/components/wc-rocket/Globe.html`). To
  run on the free bundle, point the import of `wildlive/static/main.ts` at it and rewrite
  that one component as a standard custom element, or as a plain script that draws the globe
  and receives the places.

## Development

Needs [Bun](https://bun.sh/), and `wildlive/lib/vendor.js` (see above).

```bash
cp inaturalist-watcher/env.example inaturalist-watcher/.env
cp wildlive/env.example wildlive/.env
make install
make dev
```

Then open http://localhost:3000. Each service reads its port from its `.env`; `wildlive`
also reads `WATCHER_URL`, the address of the watcher.

## Tests

```bash
make test        # Unit tests
make test-e2e    # E2E Playwright
make lint        # Biome
```

## Deployment

Render.com with `render.yaml`.
