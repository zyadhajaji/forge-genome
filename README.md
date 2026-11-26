# Forge Genome

> **Looking for a version that needs no server?** [Forge Skills](https://github.com/zyadhajaji/forge-skills) includes `motion-genome`: 52 open motion techniques with timings and an accessibility contract, plus an audit script. This repo remains the skill for the Forge MCP server.

Forge Genome is an agent skill for designing motion and interaction with intent. It gives your coding agent a genome of about 40 techniques distilled from 369 studied web components: how each effect works, the timings and easings that real components use, what each pairs with, how to push it somewhere new, and its accessibility contract. Your agent uses it to create original work, never to paste library code.

## How it works

When you design a site, invent a signature effect, or choose motion for buttons, cards, headlines, heroes, galleries or scroll stories, your agent follows five steps:

1. **Learn the brief's mechanisms.** `forge_teach` returns technique cards for your audience, feeling and sections, including timing ranges and unexplored combinations.
2. **Decide the signature.** One memorable moment per page, plus one or two quiet supporting effects, each with a written reason to exist.
3. **Invent before coding.** `forge_invent` generates an effect for a subject and mood, `forge_mutate` evolves the best one, and `forge_rate` teaches the genome your taste.
4. **Build it yourself.** The agent implements the mechanism in your site's own palette, type, spacing and copy, reusing the effect's genes (parameters, duration, easing), not its markup.
5. **Audit.** `forge_audit` runs on every page until every error and as many warnings as possible are fixed.

It can also reverse engineer a reference site into a `DESIGN.md` (palette roles, typography, components, layout and motion language) with a Forge reinterpretation that keeps the feeling and changes everything else. You can teach it new effects you admire with `forge_learn`.

## Requirements

This skill drives the **Forge MCP server** from [Forge the Motion](https://forgethemotion.com). Add the `forge` server to your agent before using the skill. Full site generation (`forge_generate_site`) also needs `FTM_API_URL` and `FTM_API_KEY` from a Forge the Motion account.

## Installation

### Claude Code (plugin marketplace)

```bash
/plugin marketplace add zyadhajaji/forge-genome
```

```bash
/plugin install forge-genome@forge-genome
```

### Claude Code (manual)

```bash
git clone https://github.com/zyadhajaji/forge-genome.git
cp -r forge-genome/skills/forge-genome ~/.claude/skills/
```

### Codex, Cursor and other agents

Copy `skills/forge-genome` into your agent's skills folder (for Codex, `~/.codex/skills/`), or point the agent at `skills/forge-genome/SKILL.md`. Any MCP-capable client can connect to the Forge server.

### Verify installation

Ask your agent to "Invent a signature hero effect for a calm, premium skincare brand". It should call `forge_teach` and `forge_invent` before writing code.

## What's inside

- `skills/forge-genome/SKILL.md`: the workflow, reference-site rules, genome teaching and the non-negotiables enforced by the audit.

## Non-negotiables

- Every hover state has a `:focus-visible` twin. Never hide the cursor or remove outlines without a replacement.
- Every animation has a `prefers-reduced-motion` path that ends with content fully visible.
- Animate transform, opacity, filter, clip-path or registered custom properties, never layout properties.
- Route pointer input into CSS variables once and do the visuals in CSS.
- No default purple gradients, no `transition: all`, at most one ambient loop.

## Pairs well with

- [build-awwwards-quality-sites](https://github.com/zyadhajaji/build-awwwards-quality-sites)
- [no-ai-design-slop](https://github.com/zyadhajaji/no-ai-design-slop)
- [forgethemotion-skill](https://github.com/zyadhajaji/forgethemotion-skill) for full site generation

## Updating

```bash
/plugin update forge-genome
```

## License

MIT License. See the [LICENSE](LICENSE) file for details.
