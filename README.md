# Blank Collar AI Canvas

> A repeatable workshop canvas that turns a raw AI idea into a buildable, evaluatable plan, then produces a defensible go, no go, or paused decision with named owners.

Built and maintained by [The Blank Collar](https://theblankcollar.com).

---

## What this is

A skill file (`SKILL.md`) that any modern AI assistant can load to facilitate a structured workshop on whether to build an AI product, AI feature, or AI startup idea. It works in three modes: a 30 to 45 minute solo scan, a 90 minute team workshop, or a 180 to 360 minute corporate innovation sprint.

The framework is built around three pillars: **Pick** the right idea, **Build** it to be reliable, **Sell** it through manufactured trust. Fifteen blocks cover everything from pain validation and TAM reframing to skills mapping, agent boundaries, memory architecture, eval design, the 999 of 1,000 reliability climb, trust artifacts, pricing, and distribution wedge.

The output is always the same shape: a filled canvas, a five dimension score from 5 to 25, a written decision (stop, pause with a 30 day spike, go with discipline, go fast), and a named owner for every commitment.

## Why it exists

Most AI ideas fail at the same places. The team skips the workflow decomposition. Reliability stalls at 70 percent and quietly gets shelved. Trust is treated as a marketing problem instead of a product problem. Pricing leaves 90 percent of the value on the table because someone defaulted to per seat. Distribution is "we will figure it out later." This canvas exists to surface those failure modes early, before months of work get committed.

It is opinionated on purpose. Defaults exist. Linear pipelines beat agents until you have a measured reason otherwise. MCP beats custom integrations where available. Organization memory is where switching cost moats compound. The 999 of 1,000 climb is real and most teams quit at 70. The canvas refuses to advance past blocks where the answer is too soft.

## Who this is for

- Founders deciding whether to start, pivot, or kill an AI product line.
- Product leaders inside companies running quarterly innovation reviews.
- Innovation and strategy teams running structured AI build versus buy decisions.
- Investors stress testing their portfolio companies' AI roadmaps.
- Workshop facilitators who want a defensible framework instead of a generic canvas.

## Install

The repository contains a single canonical file: `SKILL.md`. Drop it into your AI assistant's skills directory.

### For Claude (skills feature)

Place the file at:

```
<your skills directory>/blankcollar-aicanvas/SKILL.md
```

For local Claude environments, this is typically `~/.claude/skills/` or the project specific skills folder. Once installed, the skill activates when you type a triggering phrase like "help me evaluate this AI idea" or "should I build this".

### For other AI assistants

The skill file is plain markdown with a YAML frontmatter block (name, description). Most assistants that support skills, system prompts, or custom instructions can use it directly. Either:

1. Copy the file content into your assistant's system prompt or custom instructions field.
2. Or reference it as a project file your assistant reads on session start.

The framework itself is assistant agnostic. You can also run it manually as a human facilitator without any AI involvement.

## Quick start

Once installed, trigger the skill by stating intent:

- "Help me evaluate this AI idea I have."
- "Run a 90 minute workshop on whether we should build X."
- "I want to stress test our compliance AI product before we commit."
- "Should I pursue this or kill it?"

The assistant will:

1. Confirm the workshop mode (Quick scan, Validation, Corporate sprint).
2. Lay out the fifteen block map.
3. Walk you block by block, refusing to advance past vague answers.
4. Score the five decision dimensions privately, then reveal.
5. Deliver a structured decision artifact with named owners and a 90 day plan.

## The framework, at a glance

```
TIER 1 · PICK
1. Paid For Reality        2. Archetype (Assist / Replace / Unthinkable)
3. TAM Reframe             4. Trust Stakes

TIER 2 · BUILD
5. Workflow Decomposition  6. Skills Map
7. Agent Boundaries        8. Tool and MCP Stack
9. Memory Architecture     10. Eval Plan (What does GREAT look like)
11. The 999 of 1,000 Path

TIER 3 · SELL
12. Trust Artifacts        13. Onboarding and Integration
14. Pricing Mechanism      15. Distribution Wedge

DECISION
Five dimensions scored privately, median revealed, written commitment.
```

Tier order is enforced. A muddy answer at Tier 1 produces wasted weeks at Tier 2.

## Example session

A founder evaluating an AI compliance product for SMEs runs the canvas in 110 minutes. The session surfaces that the buyer is the COO not the CIO, the archetype is Replace (not Assist), the labor cost TAM is 19 billion euros (not the 400 million in legacy software TAM), the reliability bar is 999 of 1,000 because of fines exposure, and the wedge is a head to head benchmark against three named consultancies. Score totals 18 of 25. Decision: Go with discipline. Three named owners, three commitments by week four, three by week eight, decision review on a fixed date. The team leaves the room aligned. That outcome is the point.

## Adapting the canvas

The canvas is designed for AI products. For non AI software, the AI specific blocks (6, 7, 8, 9, 10, 11) can be skipped or replaced with regular product blocks, and the rest of the framework still functions.

For corporate use, add an executive sponsor briefing at the start, a compliance and risk station between Tier 2 and Tier 3, and a make versus buy versus partner round before commit. The full corporate sprint variant is documented inside `SKILL.md`.

## License

Released under a modified MIT license with attribution requirement. See `LICENSE` for the full text. Short version: you can use it, modify it, redistribute it, and build commercial offerings around it. Public uses must include visible attribution to The Blank Collar.

## About The Blank Collar

The Blank Collar is an AI transformation consultancy and agency. Our guiding philosophy is "work is for bots, life is for humans." We build the tools, the skills, and the operating systems that let humans hand off the work that does not need to be human.

Visit us at [theblankcollar.com](https://theblankcollar.com).

## Contributing

Issues and pull requests welcome. The framework is intentionally opinionated, so changes that soften the defaults will be discussed carefully. Changes that sharpen them, add evidence, or improve facilitator clarity are most welcome.

## Versioning

This is version 1.0 of the canvas. Breaking changes will be versioned in `SKILL.md` frontmatter. Cosmetic improvements will not.
