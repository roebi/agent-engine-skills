---
name: plan-steps-en
description: >
  Decomposes a structured Intent block into an ordered, numbered StepList
  where each step is an atomic, actionable unit with an optional skill hint.
  Use as the second step in the Agent Engine loop, or when phrases like
  "break this down", "make a plan", "list the steps", or "decompose the task"
  appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: create
  topic: plan
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Plan Steps

Receives the `Intent` block from `perceive-input-en` and produces a
numbered `StepList` where every step is atomic and independently executable.

## Input

An `Intent` block (from `perceive-input-en`).

## Output

```
StepList:
  1. <verb> <object>   [skill-hint: <candidate-skill-name>]
  2. <verb> <object>   [skill-hint: <candidate-skill-name>]
  ...
```

## Steps

1. Read the `Intent.goal` and `Intent.constraints`.
2. Identify the **minimum** number of steps to reach `success_criteria`.
3. Each step must:
   - Start with an action verb.
   - Describe one atomic action (no "and").
   - Include a `skill-hint` if a specific skill is likely needed.
4. Mark steps `[critical]` if failure means the whole task must halt.
5. Order steps so each depends only on outputs of earlier steps (topological).
6. Output the `StepList` in the exact format above.

## Principles

- KISS: prefer fewer, simpler steps over many granular ones.
- Steps should be resumable (support the Overtake Loop pattern).
- Avoid steps that cannot be independently evaluated.

## References

- `references/steplist-reference.md` — format rules, atomicity guide,
  criticality guide, topological ordering, and example StepList
