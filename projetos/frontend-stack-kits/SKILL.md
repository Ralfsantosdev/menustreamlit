---
name: frontend-stack-kits
description: >
  Use this skill whenever the user wants to build several visually distinct frontends, landing pages, or dashboards at once (e.g. "make me 4 different versions of this site", "give me different styles to compare", "build variants using different UI kits"), or explicitly names a stack like Bootstrap, DaisyUI, shadcn/ui, or Aceternity-style animated UI. Core idea of this skill - visual distinctiveness between variants comes from picking genuinely different technology stacks (component library, font pairing, animation approach, color system), not from asking the model to "be more creative" with the same stack. Always trigger this when the user wants multiple parallel frontend demos, a comparison of UI kits, or a stack-specific build (ERP/dashboard in Bootstrap, business site in DaisyUI, finance dashboard in shadcn, animated AI product in Aceternity-style Tailwind). Do not use for single, stack-agnostic pages; pair with the frontend-design skill for that.
---

# Frontend Stack Kits

## The thesis

When several pages come out of an LLM looking similar — same rounded cards, same indigo-to-purple gradient, same Inter font, same fade-up-on-scroll — the cause is almost never "the model isn't creative enough." It's that every page was built on the same stack: same CSS framework, same default font stack, same handful of Tailwind utility patterns. Visual sameness is a stack problem, solvable by choosing a genuinely different stack per variant, not a prompting problem.

This skill exists to build multiple frontends **in parallel, each pinned to a different real-world stack**, so the variance between them comes from the tools, not from asking the model to try harder. If the user wants N different-looking builds of the same brief, build N of them, each strictly inside one kit below, and don't let conventions leak between them.

## Workflow

1. **Figure out how many variants and what the page/product actually is.** Ground every variant in the same real content/subject (see the `frontend-design` skill for grounding + copy guidance) — the subject stays constant, the stack changes.
2. **Assign one kit per variant** from the table below (or a stack the user names explicitly). Don't reuse a kit across variants in the same batch.
3. **Read the matching `references/<kit>.md` file before writing any code for that variant.** Each file gives: CDN/import setup, font pairing, color system, component conventions, animation approach, and things to explicitly avoid (so it doesn't drift back toward generic Tailwind defaults).
4. **Build each variant as a self-contained folder with exactly this structure** — no exceptions, no extra top-level files, no flattening:

   ```
   NN-<kit-slug>/
   ├── css/
   │   └── style.css        (kit-specific tokens: fonts, colors, keyframes, component overrides)
   ├── js/
   │   └── (chart configs, interactions, form logic — kit-specific; keep this folder even if a
   │        variant needs very little script, e.g. Bootstrap's own bundle handles most JS)
   └── index.html            (CDN/import tags per the kit's Setup section, markup using that
                               kit's real components)
   ```
   Every variant folder has exactly three top-level entries: `css/`, `js/`, `index.html` — matching the reference project's pattern (`01-bootstrap-erp`, `02-daisyui-business`, `03-shadcn-finance`, `04-aceternity-ai`). Don't add a `components/` folder, don't inline all CSS into `index.html`, don't skip the `js/` folder — keep the three-part shape identical across every variant so they're trivially easy to compare side by side.
   Name folders `NN-<kit-slug>` (e.g. `01-bootstrap-erp`, `02-daisyui-business`, `03-shadcn-finance`, `04-aceternity-ai`) unless the user specifies otherwise.
5. **Do a cross-variant check at the end**: confirm both (a) visual/stack distinctiveness — no two variants read as the same template — and (b) that every folder still has the exact `css/` + `js/` + `index.html` shape from step 4. If two variants both ended up as "dark background, one glowing accent, rounded cards," that's the generic-AI-look failure mode — go back and push harder on the kit's actual conventions (see each reference file's "avoid" section).

## Available kits

| Kit | Best for | File |
|---|---|---|
| Bootstrap ERP | Enterprise/internal tools, admin panels, ERP, data-dense back-office UIs | `references/bootstrap-erp.md` |
| DaisyUI Business | Marketing sites, SaaS landing pages, business/corporate sites | `references/daisyui-business.md` |
| shadcn Finance | Fintech dashboards, analytics, anything needing a precise, restrained, "professional software" feel | `references/shadcn-finance.md` |
| Aceternity AI | AI product sites, dev-tool landing pages, anything wanting a bold animated/futuristic feel | `references/aceternity-ai.md` |

If the user names a stack not listed here (e.g. Material UI, Chakra, Bulma, Ant Design), don't force one of the above — apply the same method (real component library + a deliberate font pairing + that ecosystem's actual conventions) and note you're improvising a new kit; offer to write it up as a new reference file if they'll want it again.

## Non-negotiables across every kit

- **No mixing.** If a variant is DaisyUI, it doesn't quietly get shadcn's Radix-style focus rings or Aceternity's glow animations. Cross-contamination is what makes multi-variant builds converge on one look.
- **Fonts are load-bearing.** Every kit below names a specific font pairing. Never fall back to system-ui/Inter-for-everything across variants — that alone erases most of the visual difference between stacks.
- **Real components, not re-skinned divs.** Use each library's actual component patterns (Bootstrap's card/navbar/table markup, DaisyUI's component classes, shadcn's composed primitives, Aceternity's motion-wrapped primitives) rather than building generic divs and only swapping colors.
- **State the plan before coding**, one line per variant: stack, font pairing, accent color, one signature interaction/animation. This is the same discipline as the `frontend-design` skill's brainstorm-before-build step, just run once per variant.

## Relationship to the `frontend-design` skill

Use `frontend-design` for the per-variant creative judgment (what's this page's thesis, what copy does it need, what's its one signature moment). Use this skill to make sure that judgment gets expressed through genuinely different technical stacks rather than the same stack five times with different Tailwind classes swapped in.
