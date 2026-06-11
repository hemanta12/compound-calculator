# Compound Growth Calculator

A fast, minimal web tool for visualizing compound interest. Compare up to three
investment scenarios side by side — each with its own growth chart and result
readout — so the difference between rates is immediately visible.

## What it does

- **1–3 scenarios** side by side, each with its own area chart and figures.
- Per-scenario inputs: initial amount, monthly contribution, return rate, years,
  compounding frequency.
- **Shared Y-axis** across cards so chart heights are directly comparable.
- **Inflation toggle** — switch all values to today's dollars with an editable
  inflation rate.
- **Age overlay** — set a starting age to see X-axis labels as ages; set a
  retirement age to get a dashed marker and an "At age N → $X" row per card.
- Education-only disclaimer always visible; no advice, no accounts, no backend.

## Run it

Requires **Node 20.19+ or 22.12+** (Node 22.1 works, prints engine warnings).

```bash
npm install      # first time only
npm run dev      # dev server → http://localhost:5173
```

Other scripts:

```bash
npm run build    # type-check + production bundle into dist/
npm run preview  # serve the production build locally
npm run lint     # eslint
```

Type-check only (no build):

```bash
npx tsc --noEmit -p tsconfig.app.json
```

## Tech stack

Vite · React · TypeScript · Recharts · Tailwind CSS v4

## Project docs

| File | Purpose |
|---|---|
| [PRD.md](docs/PRD.md) | What it is and why — scope, users, requirements |
| [DESIGN.md](docs/DESIGN.md) | Visual system, tokens, layout, chart details, calculation model |

## Embedding in another app

The tool is standalone today (Vite app). To embed: copy `src/components/`,
`src/lib/`, `src/types.ts`, and the `@theme` block from `src/index.css` into
your React app. Recharts + Tailwind are the only runtime deps. See
[DESIGN.md](docs/DESIGN.md) → "Portability".
