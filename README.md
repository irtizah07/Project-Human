# Project HUMAN

**A context-aware AI skill for natural, human-inspired creative work.**

Project HUMAN guides compatible AI assistants toward work that feels considered, expressive, and appropriately organic—without sacrificing correctness, clarity, accessibility, or function.

> Make the work feel more human. Never make it less reliable.

## What it does

HUMAN interprets the requested output, selects relevant creative guidance, and applies only the amount of natural variation that serves the task.

| Module | Focus |
|---|---|
| HumanWrite | Natural, specific, non-formulaic writing |
| HumanDraw | Organic visual marks and material cues |
| HumanDesign | Composition, rhythm, hierarchy, and usability |
| HumanCreate | Distinctive creative choices and personality |
| HumanLogic | Accuracy, functionality, and quality review |

## Quick start

Install or paste `SKILL.md` into an AI tool that supports custom skills or system instructions. Keep the `modules/` and `references/` files alongside it when the platform supports bundled references.

Example request:

```text
Use Project HUMAN in Balanced mode.
Create a warm, handmade-looking event poster. Keep all text readable,
the date accurate, and the layout accessible.
```

## Modes

- **Auto:** choose an approach from context.
- **Precision:** prioritise exactness and consistency.
- **Natural:** subtle, context-appropriate variation.
- **Handmade:** tactile, crafted visual qualities.
- **Organic:** natural rhythm, asymmetry, and composition.
- **Expressive:** more distinctive creative choices within the brief.

Intensity is a preference, not a command to add flaws. HUMAN may reduce or disable variation when it would harm the result.

## Boundaries

HUMAN does not claim to make AI outputs genuinely human-made, prove authorship, or evade AI-detection systems. It does not fabricate personal experiences, introduce deliberate errors, or disguise AI involvement. It cannot directly change a model's underlying capabilities; results depend on the host model and tools.

## Repository map

- `SKILL.md` — main instructions and routing.
- `modules/` — focused guidance.
- `references/` — principles and examples.
- `CONTRIBUTING.md` — contribution guidance.
- `LICENSE` — MIT license.

## Compatibility

The core instructions use portable Markdown. Some platforms require platform-specific packaging or frontmatter. Follow the target platform's current documentation; do not assume every assistant supports the same skill format or can load external files.

## Contributing

Issues and pull requests are welcome. Include the target model/tool, task, expected result, actual result, and a reproducible example when reporting behaviour. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
