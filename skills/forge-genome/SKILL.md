---
name: forge-genome
description: Build, upgrade or review websites with the Forge technique genome (mechanisms learned from 369 studied motion/interaction components). Use when designing a site, inventing a signature effect, choosing motion for buttons/cards/headlines/heroes/galleries/scroll stories, reverse engineering a reference site's design system, or auditing UI code for accessibility, motion safety and AI-design slop. Requires the "forge" MCP server (mcp/forge-mcp.js).
---

# Forge genome

Forge has studied a library of 369 web components and distilled them into ~40 techniques: how each effect works, the timings and easings the library actually used, what it pairs with, how to push it somewhere new, and its accessibility contract. Use it to create **original** work. Never paste library code.

## Workflow

1. **Learn the brief's mechanisms.** Call `forge_teach` with the brief (audience, feeling, sections). Read every card. Note the corpus timing ranges and the *Unexplored combinations*.
2. **Decide the signature.** One memorable moment per page (hero, gallery, or a CTA), plus 1-2 quiet supporting effects. Write down why each effect exists (hierarchy, story, feedback or state). Drop any you cannot justify.
3. **Invent before you code.** For the signature part call `forge_invent` with `subject` (button, card, headline, hero, gallery, scroll, nav, loader), a `mood`, and optionally `techniques`. Open the preview. Use `forge_mutate` on the best one 2-3 times. `forge_rate` the winner (and anything you dislike) so future inventions learn your taste.
4. **Build it yourself.** Implement the mechanisms in the site's own code and art direction: its palette, type, spacing and copy. Reuse the invented effect's genes (params, duration, easing) as a starting point, not its markup.
5. **Audit.** Run `forge_audit` on every page. Fix all `error` findings and every `warn` you can. Re-run until clean.

## Reference sites

`forge_reverse_engineer {url}` returns a DESIGN.md: palette roles, typography, components, layout, the motion language mapped onto genome techniques, and a **Forge reinterpretation** (closest mood + invent settings). Keep the feeling (temperature, type character, motion tempo) and change composition, copy and the signature effect. Never clone.

## Teaching the genome

When you meet an effect worth remembering (a user's component, a site you admire), call `forge_learn` with its code, a local path, or a URL. Its genes join future statistics, searches and teaching packs.

## Non-negotiables (enforced by forge_audit)

- Every hover state has a `:focus-visible` twin; never hide the cursor; never remove outlines without a replacement.
- Every animation has a `prefers-reduced-motion` path that ends with content fully visible.
- Animate transform, opacity, filter, clip-path or registered custom properties, never layout properties.
- Route pointer input into CSS variables once (`--mx --my --px --py --near`) and do the visuals in CSS.
- No default AI purple gradients, no `transition: all`, at most one ambient loop, glow and gradient text in moderation.

## Full site generation

`forge_generate_site` asks the Forge studio to build a complete site (uses account credits; needs `FTM_API_URL` and `FTM_API_KEY` or the hosted `/mcp` endpoint). Poll `forge_job_status`. The studio's builder already receives a teaching pack for the brief.
