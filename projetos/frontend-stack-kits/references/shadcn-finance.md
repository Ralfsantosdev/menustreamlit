# Kit: shadcn Finance

Precise, restrained, data-serious. This is the "professional fintech software" register: think trading dashboards, portfolio tools, banking back-offices. Calm, high-density, numerically confident.

## Setup

React + Tailwind + shadcn/ui (Radix primitives + `class-variance-authority`). If building a static HTML variant instead of React, replicate shadcn's *visual* conventions (see below) with plain Tailwind, since shadcn itself is a React/Radix pattern, not a CDN drop-in.

```
npx shadcn@latest init
npx shadcn@latest add card table tabs badge button dialog dropdown-menu chart
```
For data viz: shadcn's own `chart` component (Recharts under the hood) or Chart.js if outside React.

## Fonts

Pairing: **Geist Sans** (UI) + **Geist Mono** (all numbers — prices, tickers, percentages, timestamps). Routing every number through a mono face is the single most important convention here — it's what makes financial data feel precise and tabular rather than editorial. Fall back to **Inter** + **JetBrains Mono** if Geist isn't available.

## Color system

Near-monochrome with restraint: shadcn's whole aesthetic is *not* colorful.
- Base: `zinc` or `slate` scale (shadcn's defaults) — near-white surface, near-black text, in light mode; near-black surface in dark mode
- One accent used sparingly (a single blue or violet, shadcn's default `--primary`), reserved for primary actions and key highlights only
- Semantic colors ONLY for actual financial semantics: green for gains, red for losses — never decoratively

## Component conventions

- Composed primitives, not monolithic components: `Card` + `CardHeader` + `CardContent`, `Table` built from `TableHeader`/`TableRow`/`TableCell`, `Tabs` for switching views
- Dense data tables with right-aligned numeric columns, tabular-nums, subtle zebra striping via `bg-muted/50`
- Small multiples: several compact stat cards (`Card` with a label, a big mono number, and a small colored delta) rather than one big hero stat
- Command palette (`cmdk`-based) or a `DropdownMenu` for quick actions — shadcn's ecosystem leans on these
- Charts: minimal gridlines, no unnecessary legends, tooltips on hover only

## Signature interaction

A live-feeling data table or chart with a keyboard-accessible command palette (⌘K) for navigation/search — this is the "professional software" tell that separates it from a generic dashboard template.

## Avoid

- Don't add gradients, glows, or decorative color — shadcn Finance should look almost boring at first glance, with all the craft in spacing/alignment/type
- Don't use rounded-full or heavily rounded corners everywhere; shadcn's default radius is small and consistent (`rounded-md`, `rounded-lg` at most)
- Don't let regular text carry numbers — always route numeric data through the mono face
- Don't reuse DaisyUI or Bootstrap's component class names/markup patterns; keep to shadcn's composition style (multiple small components wired together, not single big classes)
