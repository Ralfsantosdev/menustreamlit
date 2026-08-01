# Kit: Aceternity AI

Bold, animated, futuristic — the "AI product" register: dark mode, glow, gradient mesh, motion-forward. This is the one kit where spectacle is the point, but it still needs one disciplined signature move rather than five competing effects.

## Setup

```html
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: {
        fontFamily: { sans: ['Space Grotesk', 'Inter', 'system-ui', 'sans-serif'] },
        animation: {
          'glow': 'glow 3s ease-in-out infinite alternate',
          'float': 'float 6s ease-in-out infinite',
          'pulse-glow': 'pulse-glow 2s ease-in-out infinite',
          'gradient': 'gradient 8s ease infinite',
          'slide-up': 'slideUp 0.5s ease-out',
        }
      }
    }
  }
</script>
```
Set `<html class="dark">`. Define the keyframes (`glow`, `float`, `pulse-glow`, `gradient`, `slideUp`) in `css/style.css`.

## Fonts

**Space Grotesk** (display/headings) + **Inter** (body/UI). Space Grotesk's slightly geometric, techy character is what reads "AI product" rather than generic dark-mode SaaS.

## Color system

Dark base with ONE glow accent — resist the urge to add a second competing accent color.
- Base: near-black (`#0A0A0F`–`#0D0D14`), not pure `#000`
- Surface: slightly lifted panels (`#13131A`) with subtle `1px` borders in a low-alpha white (`rgba(255,255,255,0.08)`)
- Accent: pick ONE — electric violet, cyan, or lime — used for glow, gradient-text, and primary CTAs only
- Gradient text/borders should use the accent fading to a secondary hue of the *same* family (e.g. violet → magenta), not an unrelated rainbow gradient

## Component conventions

- Gradient-bordered cards (`background-clip` trick or a padded gradient div wrapper) for feature callouts
- Glowing CTA button (`animate-pulse-glow` + `box-shadow` in the accent color)
- Floating/parallax decorative elements (`animate-float`) used sparingly — 1–2 per viewport, not scattered everywhere
- Chart.js for any live-data visuals (usage graphs, model performance charts) styled to match the dark palette — grid lines in low-alpha white, accent-colored data lines
- Bento-grid feature layout is native to this aesthetic, but only if the content actually has that many distinct, comparably-sized features — don't force it

## Signature interaction

One orchestrated moment: a hero with an animated gradient-mesh or particle background plus a `slide-up` staggered reveal of headline → subhead → CTA, OR a live animated chart/terminal demo in the hero. Pick one; don't stack both plus floating orbs plus glow buttons all in the same viewport.

## Avoid

- Don't stack every animation in the toolkit on one page — glow + float + pulse + gradient + slide-up all firing on the same section is the classic "AI-generated slop" tell
- Don't use the Anthropic terracotta accent (`#D97757`) — it reads as a tell that this was AI-generated, not a deliberate brand choice
- Don't default to purple-to-blue gradient as the only option — that's the single most overused AI-product gradient; a cyan, lime, or amber-based glow differentiates it
- Respect `prefers-reduced-motion`: disable the infinite animations for users who request it
