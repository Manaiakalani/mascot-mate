# AGENTS.md

## What this is

Mascot-mate: an npm **workspaces monorepo** (`widget` + `server`) for a late-90s-style desktop-assistant widget.

- `widget/` — vanilla TypeScript, sprite-sheet animated mascots (Clippy, Ninja Cat, Bob), built with Vite to an embeddable IIFE/ESM bundle.
- `server/` — a tiny Node (20+) SSE proxy for OpenAI-compatible chat APIs. The API key stays on the server; the browser never sees it.

## Commands

From the repo root:

```bash
npm install
npm run lint            # eslint . (root)
npm test                # widget vitest + server vitest
npm run build           # widget build then server build

npm run dev:server      # proxy on :8787 (tsx watch)
npm run dev:widget      # demo page on :5174 (vite)
```

Workspace scripts: widget — `npm run build -w widget` (vite build + `tsc --emitDeclarationOnly` for `dist/types`), `npm run test -w widget`, `npm run visual` (Playwright visual check), `npm run validate-mascot` (mascot asset validator); server — `build`, `dev`, `start`, `test`.

Setup: `cp .env.example .env` and set `OPENAI_API_KEY` (or `XAI_API_KEY`); other env knobs (model, token caps, `ALLOWED_ORIGINS`, `RATE_LIMIT_RPM`, `PORT`, optional `ASK_TOKEN`) are documented in `.env.example`.

## CI / Deploy

`.github/workflows/pages.yml` (push/PR to main, Node 22): runs `npm test` on every PR; on main, builds the widget, assembles the demo site (`widget/pages/index.html` + `widget/dist` + `widget/dist/mascots`, `.nojekyll`), and deploys to **GitHub Pages**. The Pages build is the sprite demo only — it never calls a chat proxy.

## Architecture & pitfalls

- Widget ↔ server contract: the widget posts to the `data-endpoint` URL (`/api/ask`), the server streams Server-Sent Events. The server enforces a CORS allow-list (`ALLOWED_ORIGINS`), per-IP token-bucket rate limiting, payload/message-count caps, and typed `{error, kind}` error envelopes — keep these hardening behaviors intact.
- Sprite sheets are **not** inlined in the JS bundle; `dist/mascots/{id}/map.png` files must ship alongside `mascot.iife.js` and are fetched lazily per mascot (the Pages workflow copies them explicitly for this reason). Use `npm run validate-mascot` after adding/changing mascot assets.
- The bubble is a non-modal `role=dialog` (Escape closes, Tab can leave), `aria-live` streaming, reduced-motion support, axe-core clean — preserve accessibility behavior; `e2e`/axe checks depend on it.
- Widget persists mascot choice and position in `localStorage` with `env(safe-area-inset-*)` aware defaults.
- Never log or embed the API key client-side; all provider calls go through `server/`.
