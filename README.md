# Project HUMAN

**A context-aware AI skill for natural, human-inspired creative work.**

Project HUMAN guides compatible AI assistants toward work that feels considered, specific, expressive, and appropriate to its medium—without sacrificing correctness, clarity, accessibility, or function.

> Make the work feel more human. Never make it less reliable.

## Why HUMAN?

AI output can be technically correct yet feel generic: repeated sentence patterns, predictable layouts, vague creative choices, over-polished surfaces, and details that do not feel connected to the brief.

HUMAN addresses the quality of those choices. It encourages meaningful specificity, natural rhythm, purposeful variation, material character, and creative restraint.

It does **not** mean adding random flaws. It does **not** make AI output human-made. It does **not** promise to bypass AI detectors.

## What it includes

| Module | Focus |
|---|---|
| HumanWrite | Natural, specific, non-formulaic writing |
| HumanDraw | Organic visual marks and material cues |
| HumanDesign | Composition, rhythm, hierarchy, and usability |
| HumanCreate | Distinctive creative choices and ideation |
| HumanLogic | Accuracy, functionality, integrity, and quality review |

## Quick start

Use the main `SKILL.md` as the core instruction in an AI tool that supports custom skills or system instructions. Keep the `modules/`, `references/`, and `docs/` folders available when the platform supports bundled files.

Example request:

```text
Use Project HUMAN in Balanced mode, intensity 2.
Create a warm, handmade-looking event poster. Give it a clear visual
hierarchy and a few intentional material details. Keep all text readable,
the date accurate, and the layout accessible.
```

For a writing task:

```text
Use Project HUMAN in Natural mode, intensity 1.
Rewrite this announcement so it sounds clear and specific rather than
generic. Preserve every fact and do not invent personal experience.
```

## Modes

- **Auto:** choose an approach from context.
- **Precision:** prioritise exactness and consistency.
- **Natural:** restrained variation in rhythm and phrasing.
- **Handmade:** tactile, crafted visual qualities.
- **Organic:** natural rhythm, asymmetry, and composition.
- **Expressive:** bolder creative choices within the brief.

Intensity runs from 0 (Precision) to 3 (Expressive). It is not a command to add flaws.

## Core workflow

1. Understand the task, audience, medium, and success criteria.
2. Establish what must remain exact.
3. Select relevant modules and a suitable mode.
4. Create with purposeful, context-aware choices.
5. Review correctness, naturalness, accessibility, and honesty.
6. Deliver the result without unsupported claims.

## Repository map

- `SKILL.md` — main skill instructions and routing.
- `modules/` — focused guidance for writing, visual art, design, creativity, and quality control.
- `references/` — principles and examples.
- `docs/evaluation.md` — repeatable evaluation method and scoring rubric.
- `docs/integration.md` — platform-neutral installation and compatibility notes.
- `CONTRIBUTING.md` — contribution guidance.
- `LICENSE` — MIT license.

## Compatibility

The core instructions use portable Markdown, but skill-loading conventions differ between AI platforms. Some platforms require specific folder layouts, metadata, or installation steps. Consult the current documentation for the target platform and do not assume that every assistant can load external files automatically.

HUMAN guides the host model; it does not change model weights or guarantee identical results across models.

## Evaluation

Do not judge HUMAN only by whether an output sounds more polished. Compare baseline and HUMAN-guided outputs on the same task, model, and constraints. Evaluate task completion, correctness, specificity, naturalness, usability, and honesty.

Use the repeatable procedure in [docs/evaluation.md](docs/evaluation.md). Do not publish performance claims without recorded tests.

## Contributing

Issues and pull requests are welcome. Include the target model/tool, task, expected result, actual result, and a reproducible example. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Boundaries

HUMAN does not:
- Claim AI output is genuinely human-made.
- Fabricate lived experience, credentials, testimonials, or sources.
- Intentionally introduce errors to simulate humanity.
- Help evade AI-detection systems or falsify provenance.
- Sacrifice accessibility, correctness, safety, or functionality for style.

## License

MIT. See [LICENSE](LICENSE).
