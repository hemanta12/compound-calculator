# PRD — Compound Growth Calculator

## 1. Problem

People underestimate compounding because most online calculators show **one
scenario at a time**. You can't *feel* the difference between a 4%, 8%, and 12%
return when you have to compute each separately and remember the last number.
The lesson — "small money + time + rate = a large, non-obvious gap" — gets lost.

## 2. Goal

A fast, minimal, general-purpose web tool that:

1. Visually demonstrates the power of compounding (slow at first, steep later).
2. Lets anyone **compare up to three scenarios side by side**, each with its own
   chart and figures.
3. Is neutral and portable — no brand lock-in, embeds cleanly in a React
   portfolio or standalone finance site.

This is a **calculation and visualization tool**, not a financial product. It
never gives advice or recommends a rate.

## 3. Target users

Anyone who wants to model compound growth: savers planning a timeline,
students exploring compounding concepts, developers looking for a reusable
calculator component.

## 4. Scope (v1)

### In

- 1–3 editable scenarios, each with: label, initial amount, monthly
  contribution, annual return rate, years, compounding frequency.
- **Per-scenario area chart** (each card has its own chart, drawn to a shared
  Y-axis so heights are comparable), plus a dashed "invested" line so the
  compounding wedge is visible on the chart itself.
- Per-scenario result readout: final balance, total contributed, total
  interest, multiple (every $1 → N×), and a crossover note ("interest passes
  total deposits in year N").
- **One-click example** in the empty state ($500/mo at 10% for 30 years) so
  first-time visitors see the payoff without data entry.
- **Duplicate scenario** button so comparisons that differ by one variable
  don't require re-typing everything.
- **Comparison sentence** above the cards when 2+ scenarios have data, stating
  the best-vs-worst gap in plain language.
- **Global inflation toggle** with editable inflation rate (default 3%).
  Switches all displayed values to real (today's) dollars.
- **Optional age overlay**: "Starting age" (blank = off) + "Retirement age"
  (default 65). When on: X-axis shows ages, a dashed retirement marker appears
  on each chart that reaches it, and each card shows an "At age N → $X" row.
- Fully client-side, no backend, no accounts, instant recompute.
- Education-only disclaimer always visible.

### Out (v1 — see Future)

- Saving / sharing scenarios via URL.
- Withdrawals, taxes, fees, variable returns.
- Exporting a PNG.
- Currency switching (USD only for now).
- Combined/overlay chart showing all scenarios on one axis.

## 5. Functional requirements

| # | Requirement |
|---|---|
| F1 | Opens on a single blank scenario (initial = 0, rate = 0, years = 20) with a one-click example fill. |
| F2 | Editing any field recomputes the chart and figures immediately. |
| F3 | Add or duplicate scenarios up to a max of 3; remove down to a min of 1. |
| F4 | Each scenario's curve ends at its own horizon (different `years` allowed). |
| F5 | Inflation toggle switches all displayed values to real (today's) dollars. |
| F6 | Age overlay changes X-axis labels, adds a retirement marker, adds an "At age N" row per card. |
| F7 | All cards share the same Y-axis upper bound so chart heights compare directly. |
| F8 | Math is consistent across all compounding frequencies + monthly contributions. |
| F9 | A non-advice, returns-not-guaranteed disclaimer is always visible. |

## 6. Non-functional requirements

- **Fast & smooth:** instant recompute (pure client math), 300ms chart
  animation, no layout jank, honors `prefers-reduced-motion`.
- **Minimal:** no gimmicks, no marketing chrome, no popups. One screen.
- **Responsive:** usable on a phone (single column) up through wide desktop.
- **Accessible:** labeled inputs, keyboard-navigable, visible focus states,
  sufficient contrast, `cursor-pointer` on all interactive non-button elements.
- **Portable:** no backend; brand tokens centralized for easy reuse.

## 7. Success signal

A user can open the tool, add two or three scenarios with different rates, and
immediately see the compounding gap — without reading any instructions.

## 8. Calculation model (summary)

Nominal annual rate → effective annual rate via the chosen compounding
frequency → effective monthly growth factor. Step month by month, adding the
monthly contribution at month-end. Record yearly points. Inflation only affects
the "real" value (`balance ÷ (1 + inflation)^year`), never the nominal series.
Full detail in [DESIGN.md](DESIGN.md) → "Calculation model".

## 9. Future considerations

- Shareable URL state (encode scenarios in the querystring).
- "Apply to all scenarios" convenience for shared fields.
- One-click PNG export.
- More realistic modes: fees, taxes, retirement withdrawals.
- Embed as a reusable `<CompoundGrowth />` package.
