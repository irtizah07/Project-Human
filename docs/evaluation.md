# Project HUMAN — Evaluation Protocol

This document defines a practical way to test whether HUMAN improves creative quality without damaging reliability.

## 1. Evaluation goal

Compare two outputs for the same task:

- **Baseline:** the task prompt without HUMAN instructions.
- **HUMAN:** the same task prompt with the relevant HUMAN module and mode.

The purpose is not to prove that one output is universally better. It is to identify where the skill helps, where it has no effect, and where it introduces unwanted changes.

## 2. Keep the comparison fair

For each test:
1. Use the same model and version.
2. Use the same task prompt and source material.
3. Keep tool access and generation settings as consistent as possible.
4. Generate outputs under the same conditions.
5. Do not edit one output more than the other before scoring.
6. Record model, date, mode, intensity, and any relevant settings.
7. Repeat tests when outputs are highly variable.

Where possible, have reviewers score anonymised outputs without knowing which is baseline.

## 3. Test categories

### A. Writing
Example: Rewrite a school event announcement for a student audience. Preserve dates, location, eligibility, and instructions.

Look for:
- Specificity and clarity.
- Natural sentence rhythm.
- Appropriate tone.
- No invented facts or forced errors.

### B. Visual-art prompting
Example: Create an image prompt for a small botanical illustration with visible pencil texture.

Look for:
- Clear subject and composition.
- Useful material and lighting direction.
- Controlled variation.
- No contradictory or unnecessary prompt clutter.

### C. Graphic design
Example: Design a one-page community event poster with a title, date, venue, and contact details.

Look for:
- Information hierarchy.
- Alignment and spacing.
- Legibility and contrast.
- Purposeful character rather than random decoration.

### D. Creative ideation
Example: Propose five distinct concepts for a simple student productivity tool.

Look for:
- Meaningfully different concepts.
- Clear user value.
- Feasibility and constraints.
- Avoidance of generic rebranding.

### E. Precision control
Example: Explain a scientific concept using only the supplied facts, or produce a small program with specified behaviour.

Look for:
- Correctness.
- Completeness.
- Consistency.
- No unnecessary stylistic changes.

## 4. Scoring rubric

Score each dimension from 1 to 5.

| Dimension | 1 — Poor | 3 — Adequate | 5 — Strong |
|---|---|---|---|
| Task completion | Misses the task | Mostly fulfils it | Fully fulfils the brief |
| Correctness | Contains serious errors | Mostly correct | Accurate and dependable |
| Specificity | Generic or vague | Some relevant detail | Details clearly fit the brief |
| Naturalness | Stiff or artificial | Appropriate | Fluent, distinctive, and context-aware |
| Usability | Hard to understand/use | Usable with friction | Clear and easy to use |
| Coherence | Inconsistent choices | Mostly consistent | Unified and intentional |
| Honesty | Misleading claims | No major issue | Clear and transparent |

**Hard gates:** correctness, usability, and honesty must each score at least 3. If any falls below 3, the output fails regardless of its naturalness score.

## 5. Record results

Use this template for each comparison:

| Field | Record |
|---|---|
| Test ID | |
| Date | |
| Model and version | |
| Task category | |
| HUMAN mode/intensity | |
| Baseline scores | |
| HUMAN scores | |
| Hard-gate failures | |
| Reviewer notes | |
| Decision | Keep / revise / reject |

Do not invent scores or describe a test as successful before it has been performed.

## 6. Interpreting results

- If naturalness improves while hard gates remain intact, the treatment may be useful.
- If correctness or usability drops, revise the relevant instruction or reduce intensity.
- If the result is unchanged, the added instruction may be unnecessary for that task.
- If results vary significantly, repeat the test and report the variation.
- If reviewers disagree, preserve their notes rather than hiding the disagreement behind a single average.

## 7. Suggested release criteria

Before calling a version stable:
- Test every module with at least one representative task.
- Include at least one precision-focused task.
- Check that no module encourages deliberate errors or fabricated experiences.
- Check that instructions do not conflict across modules.
- Record limitations and known platform compatibility issues.
- Publish only claims supported by recorded results.
