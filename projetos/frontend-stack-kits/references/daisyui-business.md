# Kit: DaisyUI Business

Warm, approachable, corporate-but-friendly SaaS/business marketing site — the kind of site a mid-size B2B company would actually ship, not a hackathon demo.

## Setup

```html
<link href="https://cdn.jsdelivr.net/npm/daisyui@4.12.10/dist/full.min.css" rel="stylesheet" type="text/css">
<script src="https://cdn.tailwindcss.com"></script>
```
Pick a DaisyUI built-in theme as a *starting point only* (e.g. `data-theme="corporate"` or `"nord"` on `<html>`), then override its CSS variables — using a stock theme unmodified is the single biggest tell of a DaisyUI template.

## Fonts

Pairing: **Manrope** (headings) + **Public Sans** (body). Both are humanist, approachable sans faces distinct from the Inter/system-ui default — this is what makes it read "business," not "developer tool."

## Color system

Warm-neutral base, one confident accent (not the default DaisyUI purple/violet).
- Base: warm off-white/cream (`#FBFAF7`) rather than stark white
- Accent: pick something with actual brand personality — a deep teal, a burnt orange, a forest green — set via DaisyUI's `--p` (primary) CSS variable override
- Text: warm dark gray/near-black rather than pure black

## Component conventions

- Use actual DaisyUI component classes: `.btn`, `.card`, `.navbar`, `.badge`, `.stats`, `.timeline`, `.hero`, `.footer`, `.collapse` (for FAQs) — DaisyUI's value proposition is these semantic classes, so use them instead of raw Tailwind divs
- `.stats` component for social proof/metrics rows
- `.hero` with a real thesis statement, not filler "Welcome to our platform" copy
- Pricing section: DaisyUI `.card` grid with one card visually emphasized (`.card-bordered` + accent border or a "Most popular" `.badge`)
- Testimonials: `.chat` bubble component repurposed, or simple `.card` with avatar

## Signature interaction

A `.collapse`-based FAQ accordion, or a pricing toggle (monthly/annual) that swaps numbers with a small transition — business sites earn trust through clarity, not spectacle, so keep motion subtle: fades and height transitions, not parallax or 3D.

## Avoid

- Don't ship a DaisyUI stock theme (`light`, `dark`, `cupcake`, `synthwave`, etc.) without overriding the primary/accent variables — that's the fastest way to look like every other DaisyUI tutorial site
- Don't use the default DaisyUI purple/indigo primary
- Don't add Aceternity-style glow/gradient-mesh backgrounds — business sites here should feel calmer than an AI-product site
- Avoid excessive shadow/blur (glassmorphism) — DaisyUI business sites read best with flat/bordered surfaces
