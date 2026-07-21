# AGENTS.md

## Cursor Cloud specific instructions

Excalidraw is a Yarn (v1) workspaces monorepo. The main deliverables are the
editor library in `packages/*` (`@excalidraw/excalidraw`, `common`, `element`,
`math`, `utils`, `fractional-indexing`) and the web app in `excalidraw-app/`
(the excalidraw.com whiteboard). Standard commands live in `package.json` and
`CLAUDE.md`; prefer those over duplicating here.

### Running the app

- Dev server: `yarn start` serves the app at `http://localhost:3001/` via Vite.
  The port is set by `VITE_APP_PORT` in `.env.development` (3001, not Vite's
  default 5173). The app is local-first, so drawing/exporting works without any
  backend.
- The dev server runs `vite-plugin-checker`, which prints TypeScript/ESLint
  results in the terminal prefixed with a red `ERROR` banner even when the count
  is `0 errors` — check the number, not the banner color.
- Optional services referenced in `.env.development` are NOT required for basic
  use: collaboration WebSocket (`localhost:3002`), Excalidraw+ app
  (`localhost:3000`), and AI backend (`localhost:3016`). Only real-time
  collaboration / AI features need them.

### Lint / typecheck / test / build

- Typecheck: `yarn test:typecheck` (runs `tsc`).
- Lint: `yarn test:code` (ESLint, `--max-warnings=0`).
- Format check / autofix: `yarn test:other` / `yarn fix`.
- Tests: `yarn test:app` (Vitest, jsdom). Use `yarn test:app --run <path>` for a
  subset; `yarn test:update` runs the full suite and updates snapshots.
- Build (production, not needed for dev): `yarn build`.

### Gotchas

- The browser sandbox can intermittently fail the first page load with
  `net::ERR_INSUFFICIENT_RESOURCES` / "Aw, Snap!" while Vite serves many
  unbundled dev modules. The dev server itself is healthy (responds HTTP 200);
  just reload / relaunch the tab.
