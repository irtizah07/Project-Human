# Integration and Compatibility

Project HUMAN is written in Markdown so its core guidance can be adapted to different AI tools. This does not mean every platform supports the same skill format.

## 1. Platform-neutral use

1. Open the target AI tool's custom-instructions, skill, or project-knowledge feature.
2. Add the contents of `SKILL.md` as the core instruction.
3. If the platform supports multiple files or knowledge attachments, include the relevant files from `modules/` and `references/`.
4. Keep the file paths and names intact where possible.
5. Start with Auto mode and intensity 1 or 2.
6. Test the skill on a real task and review the result using `evaluation.md`.

If the platform only accepts one instruction file, use `SKILL.md` by itself. It contains the core workflow and boundaries.

## 2. Loading limitations

A host model may:
- Read only the main instruction file.
- Ignore linked or nested Markdown files.
- Have a context limit that prevents loading every reference.
- Interpret instructions differently from another model.
- Lack image-generation, file, or other tools needed for a task.

Do not claim a module was applied if its file was not available to the model. When necessary, copy the relevant module guidance into the active instruction context.

## 3. Adaptation checklist

Before distributing a platform-specific package, verify:
- Required metadata and folder structure.
- File naming and case sensitivity.
- Whether nested references are supported.
- Maximum instruction or context size.
- Tool permissions and image-generation capabilities.
- Whether the platform requires explicit user activation.
- Current platform rules for disclosure and provenance.

Use the target platform's current official documentation. Do not rely on an old integration guide when the platform changes its format.

## 4. Example activation requests

**Natural writing**
```text
Use HUMAN, Natural mode, intensity 1. Make this clearer and more specific.
Preserve the meaning and all factual details.
```

**Handmade visual direction**
```text
Use HUMAN, Handmade mode, intensity 2. Add restrained paper texture,
slight hand-drawn character, and natural mark variation. Keep the subject
recognisable and all important details clear.
```

**Precision task**
```text
Use HUMAN, Precision mode, intensity 0. Prioritise correctness and
completeness. Do not add stylistic variation that affects the result.
```

## 5. What HUMAN cannot do

HUMAN cannot:
- Modify model weights or internal architecture.
- Guarantee identical results across models.
- Guarantee that an image model follows every prompt detail.
- Replace domain expertise, testing, or source verification.
- Establish that a piece of work was created by a human.
- Guarantee any particular score on an AI detector.
