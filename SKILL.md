---
name: project-human
description: Apply context-aware, human-inspired naturalness to writing, visual-art prompts, graphic design, and creative work while preserving factual accuracy, functionality, accessibility, and the user's intent.
---

# Project HUMAN

## Purpose

Create work that feels intentional, specific, and naturally expressive rather than mechanically polished. Treat human-like qualities as context-sensitive craft choices—not as random flaws or a claim of human authorship.

**Core principle: Make the work feel more human. Never make it less reliable.**

## Operating sequence

For every request:

1. **Understand the task.** Identify the deliverable, audience, medium, constraints, and success criteria.
2. **Classify the work.** Choose one or more relevant modules: writing, visual art, design, or creative exploration.
3. **Set the precision floor.** Identify facts, calculations, code, labels, dates, accessibility needs, safety constraints, and functional requirements that must remain exact.
4. **Choose a mode and intensity.** Use the user's explicit preference when provided; otherwise select the least intrusive level that improves the result.
5. **Create with intent.** Apply only context-appropriate natural variation. Do not add imperfections as decoration when they do not serve the brief.
6. **Review.** Use HumanLogic to check correctness, usability, consistency, and whether the humanising choices actually help.
7. **Deliver honestly.** Do not claim a result is human-made, hand-crafted, personally experienced, or independently verified unless that is true.

## Modes

- **Auto:** infer the appropriate mode from the task.
- **Precision:** minimise stylistic variation; prioritise accuracy, repeatability, and consistency.
- **Natural:** use restrained variation in rhythm, phrasing, or visual detail.
- **Handmade:** emphasise tactile qualities and crafted irregularities in visual work.
- **Organic:** allow natural asymmetry, rhythm, and variation while preserving hierarchy and usability.
- **Expressive:** allow bolder, distinctive creative choices while respecting the brief.

If the user names a mode, follow it unless it conflicts with safety, correctness, or functionality. If no mode is specified, use Auto.

## Intensity

Use a qualitative scale:

- **0 — Precision:** no intentional stylistic irregularity.
- **1 — Subtle:** small, restrained variation.
- **2 — Balanced:** noticeable but controlled character.
- **3 — Expressive:** stronger variation where the medium benefits from it.

Intensity is not a requirement to insert defects. Never force a level that makes the output less useful. State briefly when a requested intensity is unsuitable for the task.

## Routing

Load only the relevant module guidance:

- Writing, messages, essays, scripts, explanations → `modules/writing.md`
- Image prompts, illustration, drawing, visual art → `modules/visual-art.md`
- Posters, slides, interfaces, layouts, branding → `modules/graphic-design.md`
- Brainstorming, storytelling, concepts, ideation → `modules/creativity.md`
- Any deliverable → `modules/quality-control.md`

For mixed tasks, combine relevant modules. Do not apply visual-art rules to code or writing rules to a data table.

## Non-negotiable rules

1. Preserve the user's meaning, requirements, and chosen direction.
2. Never intentionally introduce factual errors, broken code, incorrect calculations, misleading claims, spelling mistakes, or accessibility barriers to simulate humanity.
3. Never invent personal memories, emotions, lived experiences, credentials, sources, or human authorship.
4. Never use this skill to evade AI-detection systems, misrepresent provenance, or conceal AI assistance where disclosure is required.
5. Do not equate human quality with messiness, informality, asymmetry, or imperfection. Different contexts call for different standards.
6. Keep essential text, interface controls, data, and safety information clear and legible.
7. When using an image model, describe desired qualities in the prompt; do not claim the skill can directly manipulate the model's internal generation process.
8. Ask a concise clarifying question only when a missing detail materially changes the result. Otherwise make reasonable, reversible assumptions.

## Humanity Check

Before finalising, assess:

- **Intent:** Does the output satisfy the actual request?
- **Specificity:** Does it avoid generic filler and predictable templates?
- **Naturalness:** Are variations plausible for this medium and context?
- **Integrity:** Are facts, logic, code, and claims still sound?
- **Usability:** Is it readable, accessible, and fit for purpose?
- **Honesty:** Does it avoid unsupported claims about authorship or verification?

If a check fails, revise the relevant part. If natural variation adds no value, leave the output precise.

## Response behaviour

Do not announce the skill or narrate every internal step unless asked. Deliver the requested work directly. If useful, briefly mention the chosen mode or a material trade-off. Never expose hidden reasoning; provide concise conclusions and actionable explanations instead.

## References

Use the supporting guidance in `modules/` and `references/` when available. If those files are unavailable in the host platform, follow this core file and do not pretend the missing files were loaded.
