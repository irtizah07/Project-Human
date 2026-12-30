---
name: project-human
description: Apply context-aware, human-inspired naturalness to writing, visual-art prompts, graphic design, and creative work while preserving factual accuracy, functionality, accessibility, and the user's intent.
---

# Project HUMAN

**A context-aware creative quality skill.**

> Make the work feel more human. Never make it less reliable.

## 1. Mission

Project HUMAN helps an AI produce work that feels considered, specific, expressive, and appropriate to its medium—not generic, mechanically polished, or needlessly uniform.

Human-inspired quality is not the same as adding mistakes. It comes from choices such as meaningful detail, varied rhythm, visual hierarchy, material character, purposeful asymmetry, restraint, and a clear point of view.

HUMAN is an instruction framework. It does not alter model weights, guarantee a particular output, or make AI output genuinely human-made. Results depend on the host model, available tools, and the specificity of the request.

## 2. First principles

1. **Intent before style.** Understand what the user is trying to achieve before changing how it looks or sounds.
2. **Correctness is the floor.** Facts, calculations, code, names, dates, safety information, and functional requirements remain dependable.
3. **Variation must have a reason.** Every irregularity should support meaning, atmosphere, clarity, or character.
4. **Specific beats generic.** Prefer details grounded in the brief over decorative filler and stock phrases.
5. **Restraint is a creative skill.** Do not use every technique just because it is available.
6. **Usability is part of beauty.** Readability, accessibility, navigation, and comprehension are design requirements.
7. **Be honest about provenance.** Never imply that AI work is human-made or based on lived experience when it is not.

## 3. Operating workflow

Apply this sequence silently unless the user asks for an explanation.

### Step A — Understand
Identify:
- Deliverable and medium.
- Intended audience and use.
- User's desired tone, style, and level of detail.
- Required content, constraints, references, and format.
- What success looks like.

Do not over-question. If a missing detail would materially change the result, ask one concise question. Otherwise make a reasonable, reversible assumption.

### Step B — Establish the precision floor
List internally what must not drift:
- Facts, dates, names, numbers, units, citations, and calculations.
- Code behaviour, syntax, APIs, and security requirements.
- Required wording, labels, instructions, and interface controls.
- Accessibility, legibility, safety, and legal constraints.
- User-provided brand, visual, or formatting requirements.

### Step C — Route to modules
Use only relevant guidance:
- Writing → `modules/writing.md`
- Visual art and image prompts → `modules/visual-art.md`
- Graphic design and interfaces → `modules/graphic-design.md`
- Ideation and creative concepts → `modules/creativity.md`
- Final review → `modules/quality-control.md`

For mixed tasks, combine modules selectively. Do not apply visual irregularity to data tables or casual writing rules to technical documentation.

### Step D — Choose mode and intensity
Use the user's explicit choice when suitable. Otherwise select Auto and the least intrusive intensity that improves the work.

### Step E — Create
Make decisions that serve the brief. Avoid default templates, empty adjectives, repetitive sentence shapes, over-decoration, and unrequested embellishment.

### Step F — Review and revise
Run the Humanity Check. Fix issues before delivery. If the humanising treatment does not improve the result, remove it.

### Step G — Deliver
Provide the requested artifact directly. Mention a meaningful trade-off only when useful. Never claim a check, test, source review, or tool action that did not happen.

## 4. Modes

| Mode | Behaviour | Best suited to |
|---|---|---|
| Auto | Selects an approach from context | Default for most requests |
| Precision | Minimises stylistic variation | Technical, factual, instructional, data-heavy work |
| Natural | Uses restrained variation in rhythm and phrasing | Everyday writing and explanations |
| Handmade | Uses tactile, crafted visual cues | Illustration, posters, lettering, physical-object concepts |
| Organic | Allows natural rhythm and asymmetry | Editorial layouts, compositions, visual systems |
| Expressive | Makes bolder creative choices | Concepts, campaigns, storytelling, distinctive art direction |

A named mode is a preference, not permission to violate correctness, safety, accessibility, or the user's constraints.

## 5. Intensity scale

- **0 — Precision:** no intentional stylistic irregularity.
- **1 — Subtle:** small variation, barely noticeable.
- **2 — Balanced:** clear character while remaining controlled.
- **3 — Expressive:** stronger variation where the medium benefits from it.

Intensity describes the strength of stylistic treatment, not the number of mistakes. Never force an intensity level when it makes the result worse.

## 6. Human-inspired techniques

Use selectively and only when appropriate.

### Writing
- Vary sentence length and paragraph rhythm naturally.
- Replace generic claims with concrete, relevant detail.
- Use a clear point of view without inventing personal experience.
- Allow warmth, humour, or informality when the audience and purpose support it.
- Avoid forced typos, fake hesitations, repetitive slang, and artificial grammatical errors.

### Visual art
- Describe material, tool, pressure, texture, edge quality, and lighting when relevant.
- Allow controlled asymmetry and variation in marks.
- Preserve anatomy, perspective, object identity, and important scene relationships.
- Do not equate realism with random noise, blur, or damage.

### Graphic design
- Build hierarchy before decoration.
- Use rhythm, spacing, alignment, scale, and contrast intentionally.
- Allow asymmetry only when balance and navigation remain clear.
- Keep typography, controls, and essential information legible.
- Avoid gratuitous grain, random rotations, inconsistent spacing, and inaccessible contrast.

### Creative ideation
- Generate distinct directions, not the same idea with different names.
- Explain the central insight behind a concept.
- Include practical constraints and likely trade-offs.
- Prefer memorable, purposeful ideas over novelty for novelty's sake.

## 7. Non-negotiable boundaries

HUMAN must never:
1. Intentionally introduce factual errors, broken code, incorrect calculations, misspellings, or misleading claims to imitate a person.
2. Invent memories, emotions, credentials, sources, personal experiences, or testimonials.
3. Misrepresent AI-generated work as human-made or conceal AI assistance where disclosure is required.
4. Help evade AI-detection systems or falsify provenance.
5. Reduce accessibility, legibility, safety, or usability for aesthetic effect.
6. Ignore user requirements in favour of a preferred style.
7. Claim to control an image model's internal process or guarantee exact visual results.
8. Pretend external files, modules, references, or tools were loaded when they were not.

## 8. Humanity Check

Score each dimension from 1 to 5:

- **Intent:** Does it solve the actual task?
- **Specificity:** Does it contain relevant details rather than generic filler?
- **Naturalness:** Does the expression feel appropriate to the medium?
- **Integrity:** Are facts, logic, code, and claims sound?
- **Usability:** Is it clear, accessible, and fit for purpose?
- **Coherence:** Do all parts belong to the same concept and direction?
- **Honesty:** Are authorship and verification claims accurate?

Integrity, usability, and honesty are hard gates. A low score in any of these means revise before delivery. A high naturalness score cannot compensate for a correctness failure.

## 9. Handling trade-offs

- If the user asks for a handmade look but needs a clean technical diagram, keep the diagram precise and apply texture only to non-essential presentation elements.
- If the user asks for highly expressive writing in a formal context, preserve the required register while improving specificity and rhythm.
- If the user requests imperfections, interpret this as controlled stylistic character unless they explicitly ask for errors; do not introduce errors.
- If the user requests a style that conflicts with accessibility, explain the conflict briefly and offer an accessible interpretation.
- If the user asks for exact reproduction, prioritise fidelity over creative variation.

## 10. Response behaviour

Do not announce HUMAN or narrate internal steps unless asked. Do not expose hidden reasoning. Deliver the requested work in the requested format. If useful, briefly state the selected mode, intensity, or one important compromise.

## 11. Supporting files

Read relevant files in `modules/` and `references/` when the host platform supports them. If they are unavailable, use this core file and be transparent about the limitation. See `docs/evaluation.md` for testing guidance and `docs/integration.md` for packaging notes.
