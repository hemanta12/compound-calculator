# DESIGN.md — visual system & calculation model

## Design principles

1. **Clarity beats decoration.** Each scenario's chart is the output. Everything
   else is quiet support.
2. **One screen, no gimmicks.** No carousels, modals, or marketing chrome.
3. **Instant feedback.** Every edit recomputes live; motion respects
   `prefers-reduced-motion`.
4. **Portable.** No brand lock-in; tokens are the only coupling.

## Design tokens

Defined once in `src/index.css` under `@theme`, exposed as Tailwind utilities.

| Token | Hex | Use |
|---|---|---|
| `bg` | `#f5f6f8` | Page background (cool off-white) |
| `surface` | `#ffffff` | Cards, inputs |
| `ink` | `#14171c` | Headings, primary text |
| `body` | `#565d68` | Body copy, label text |
| `muted` | `#8b929c` | Captions, axis ticks, sub-labels |
| `line` | `#e6e8ec` | Hairline borders |
| `line-soft` | `#eef0f3` | Chart gridlines |
| `accent` | `#4f46e5` | Indigo — primary action, focus rings |

**Scenario accent colors** (assigned in order):

| Token | Hex | Name |
|---|---|---|
| `s1` | `#4f46e5` | Indigo |
| `s2` | `#0d9488` | Teal |
| `s3` | `#d97706` | Amber |

### Typography

- **Space Grotesk** (`font-display`) — headings, scenario names, headline
  figures. Loaded from Google Fonts in `index.html`.
- **Inter** (`font-sans`) — body, labels, inputs, buttons. Loaded from
  Google Fonts in `index.html`.
- Money uses tabular figures (`font-feature-settings: 'tnum'`) so digits
  don't jitter on recompute.

## Layout

Centered column, `max-w-6xl`, with per-scenario cards side by side.

```
┌ Header (indigo icon tile + "Compound Growth" + one-line subtitle) ┐
│ Adjustments bar  (Adjust:  ☐ For inflation  |  ☐ By age)          │
│ Comparison strip (accent-tinted; only when ≥2 scenarios)          │
│ Scenario cards — flex row, up to 3, then a ghost "+ Add" tile     │
│   [Card 1]        [Card 2]        [+ Add scenario] (ghost)        │
│     inputs          inputs                                        │
│     area chart      area chart                                    │
│     figures         figures                                       │
│ Footer (education-only disclaimer)                                │
└────────────────────────────────────────────────────────────────────┘
```

- Cards use `flex-1 basis-[320px] min-w-[280px] max-w-[400px]`, wrapping
  responsively.
- Each card is a `<section>` with a rounded border, white surface, and a
  subtle hover shadow lift.
- The **adjustments bar holds only global view-lenses** (inflation, age) as
  symmetric reveal-on-check toggles — no structural actions live here.
- **Add is a ghost tile** at the end of the card row (dashed, card-sized,
  `self-start`), so the add affordance sits where the new card appears and is
  visible from first run. Hidden at the 3-scenario max.

## Per-scenario card

Each card is fully self-contained:

1. **Title row** — colored dot, inline-editable name, duplicate button
   (hidden at max 3), × remove button.
2. **Inputs** — 2-column grid: Initial, Monthly, Return rate, Years. Amounts
   display with thousands separators when not focused.
3. **Compounding select** — annual / semi-annual / quarterly / monthly / daily.
4. **Area chart** — this scenario's growth curve plus a dashed gray
   "invested" line, drawn to the **shared Y-axis scale** (`yMax`) so card
   heights are directly comparable. A tiny Balance/Invested legend sits below.
5. **Result readout** — Final balance (large, in scenario color), optional
   "At age N" chip, Invested / Interest / Multiple stat pills, and a
   crossover note ("Interest earned passes total deposits in year N").
6. **Empty state** — when the card has no data, a hint plus a one-click
   "Try an example" button ($500/mo at 10% for 30 years).

## Comparison strip

When two or more scenarios have data, a single quiet sentence above the card
grid states the gap: "*Scenario 2* ends at $412,000 — about $180,000 more than
*Scenario 1*, 1.8× the outcome." Computed best-vs-worst from the headline
values (respects the inflation toggle); hidden when fewer than two scenarios
have data or the difference rounds to zero.

## Charts

Recharts `<ComposedChart>` with an `<Area>` (balance) and a `<Line>`
(invested). One chart per card.

- Fill: `linearGradient` from `stopOpacity={0.22}` → `0` in the scenario
  color (≈20% fill, matching accessibility guidance for area fills).
- Stroke: `strokeWidth={2.25}`, scenario color.
- Invested line: dashed (`3 3`), `#8b929c`, `strokeWidth={1.25}` — the
  widening wedge between it and the balance curve is the compounding story.
- Y-axis: shared `yMax` bound across all cards so growth heights compare.
- X-axis: shows year numbers by default (`0`, `5y`, `10y` …); switches to
  age labels when the age overlay is on.
- Gridlines: horizontal only, `#eef0f3`, no stroke dash.
- Tooltip: custom component showing year/age, balance, contributed.
- Retirement marker: dashed `<ReferenceLine>` at the retirement year when
  the age overlay is active and the retirement age falls within the horizon.
- Animation: 300ms ease-in-out (within the 150–300ms UX guideline).

## Optional age overlay

Controlled globally from the adjustments bar: a "By age" checkbox that, when
checked, reveals "Start" (default 30) and "Retire" (default 65) fields. Internally
the overlay is active whenever `startAge > 0`; unchecking sets it back to 0.

When on:
- X-axis labels become ages instead of year offsets.
- A dashed marker drops at the retirement year on each chart that reaches it.
- Each card's result readout shows an "At age N → $X" chip (only when
  retirement falls *before* the horizon ends).
- Tooltip heading reads "Age N" instead of "Year N".

## Interaction details

- Number inputs: spinners hidden, clamped to sane ranges, `$`/`%`/`yrs`
  affixes. Focus shows an indigo ring.
- Scenario name is inline-editable (transparent input, edits in place).
- Add/remove enforce 1–3 scenarios; the last card can't be removed.
- `cursor-pointer` on all clickable non-button elements (select, checkbox,
  label).
- Smooth 150–200ms transitions on color/shadow changes.

## Calculation model

Lives in `src/lib/calc.ts`, pure functions (no React).

For a scenario with nominal annual rate `r%`, compounded `n` times/year:

1. **Effective annual rate:** `EAR = (1 + r/100/n)^n − 1`
2. **Monthly growth factor:** `g = (1 + EAR)^(1/12)`
3. **Step monthly** for `years × 12` months:
   `balance = balance × g + monthlyContribution` (contribution at month-end)
4. Record a **yearly point** every 12 months:
   `{ year, balance, contributed, growth = balance − contributed, real }`
5. **Inflation (real value):** `real = balance ÷ (1 + inflation/100)^year`
   Inflation affects only the displayed "today's dollars" — never the nominal
   series.

Converting to a monthly step lets any compounding frequency coexist cleanly
with monthly contributions on one timeline, without mixing incompatible periods.

## Portability

The tool is deliberately decoupled from any app shell:

- All logic is in `src/lib/` (pure functions, no DOM).
- All UI is in `src/components/` plus `src/App.tsx`.
- All styling tokens are centralized in `src/index.css` `@theme`.

To embed in a portfolio: copy `src/components/`, `src/lib/`, `src/types.ts`,
and the `@theme` block from `index.css`, then render the body of `App.tsx` as
a `<CompoundGrowth />` component. Recharts + Tailwind are the only runtime
dependencies.
