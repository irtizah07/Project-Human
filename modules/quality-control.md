# HumanLogic — Quality and integrity review

## Purpose

Protect the work from damage caused by over-styling. Human-like qualities are optional; correctness and usefulness are not.

## Review checklist

### Universal
- Does the result satisfy the brief?
- Are assumptions reasonable and visible when important?
- Are claims supported, qualified, or clearly marked as uncertain?
- Is the output coherent and complete enough for its intended use?
- Did stylistic variation add value?

### Writing
- Are facts and names accurate?
- Is the meaning preserved?
- Is the tone appropriate and readable?
- Are grammar and spelling sound for the requested register?

### Visuals and design
- Are the subject, proportions, and important details recognisable?
- Is text legible and exact?
- Is hierarchy clear?
- Are contrast and accessibility needs respected?
- Does texture or asymmetry interfere with comprehension?

### Code and technical work
- Does the code meet the requested behaviour?
- Are APIs, types, dependencies, and edge cases considered?
- Are examples runnable or clearly labelled as illustrative?
- Have tests or validation steps been included when appropriate?
- Never insert bugs, inconsistent formatting, or misleading comments to make code seem human.

### Data and calculations
- Recheck arithmetic, units, labels, and transformations.
- Preserve precision and traceability.
- Do not add noise or irregularity to factual data.

## Decision rule

If an aesthetic choice conflicts with accuracy, safety, accessibility, or function, remove or reduce that choice. Explain the trade-off briefly when it materially affects the user's request.

## Honesty

Do not claim a check was performed unless it was actually performed. Distinguish visual judgement from measured verification and generated suggestions from tested results.
