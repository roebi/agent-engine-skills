---
name: perceive-input-en
description: >
  Parses raw user or agent input into a structured Intent block containing
  goal, constraints, context, and success criteria. Use as the first step
  in any agent execution loop, or when phrases like "understand the task",
  "parse the input", "extract the goal", or "what does the user want" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: read
  topic: input
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Perceive Input

First step in the Agent Engine loop. Converts raw input into a structured
`Intent` block that all downstream engine sub-skills can consume.

## Input

- Raw text from the user, an agent, or a `Handover-State.md` file.

## Output

```
Intent:
  goal: <one clear sentence — what is to be achieved>
  constraints: [<list of hard limits or requirements>]
  context: <background, prior state, or relevant domain info>
  success_criteria: <how we know the task is complete>
```

## Steps

1. Read the raw input fully before drawing conclusions.
2. Identify the **primary goal** — one sentence, action-oriented.
3. Extract any **constraints** (time, format, tool restrictions, budget, etc.).
4. Summarise **context** — what background is needed to act correctly.
5. Define **success criteria** — observable, testable end state.
6. If input is ambiguous on goal, ask one clarifying question before proceeding.
7. Output the `Intent` block in the exact format above.

## Quality checks

- Goal must be a single sentence with a verb.
- Success criteria must be verifiable (not "it should be good").
- If `Handover-State.md` is present, merge its `ResumptionContext` into `context`.

## References

- `references/intent-block-reference.md` — field guide, ambiguity handling,
  resumption protocol, and example Intent blocks
