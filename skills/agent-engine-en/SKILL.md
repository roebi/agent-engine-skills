---
name: agent-engine-en
description: >
  Orchestrates a full agent execution loop by composing the seven engine
  sub-skills: perceive-input-en, plan-steps-en, select-skill-en,
  execute-skill-en, evaluate-result-en, manage-memory-en, and
  produce-output-en. Activate when the user or a calling agent wants to
  run a complete autonomous task end-to-end, or when phrases like
  "run the agent loop", "execute this task autonomously", "agent engine",
  or "do this step by step with skills" are used.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: Process
  spec: https://agentskills.io/specification
  repo: https://github.com/roebi/agent-engine-skills
---

# Agent Engine

The Agent Engine is a `Process`-class skill that composes the seven
engine sub-skills into one autonomous execution loop.

```
INPUT
  │
  ▼
[ perceive-input-en ]   ← understand the task
  │
  ▼
[ plan-steps-en ]       ← decompose into ordered steps
  │
  ▼
  ┌─────────────────────────────────────┐
  │  for each step:                     │
  │  [ select-skill-en ]                │
  │        │                            │
  │        ▼                            │
  │  [ execute-skill-en ]               │
  │        │                            │
  │        ▼                            │
  │  [ evaluate-result-en ] ──retry──►  │
  └─────────────────────────────────────┘
  │
  ▼
[ manage-memory-en ]    ← persist state / handover
  │
  ▼
[ produce-output-en ]   ← format final answer
  │
  ▼
OUTPUT
```

## Sub-skill manifest

| Sub-skill               | Skill Class    | Role in engine                          |
|-------------------------|----------------|-----------------------------------------|
| `perceive-input-en`     | OneStepProcess | Parse raw input into structured intent  |
| `plan-steps-en`         | OneStepProcess | Produce ordered step list               |
| `select-skill-en`       | OneStepProcess | Match each step to a skill              |
| `execute-skill-en`      | OneStepProcess | Run the selected skill, capture output  |
| `evaluate-result-en`    | OneStepProcess | Assess output, decide continue or retry |
| `manage-memory-en`      | OneStepProcess | Read/write Handover-State.md            |
| `produce-output-en`     | OneStepProcess | Format and deliver final response       |

## Execution protocol

### 1. Load sub-skills
Before starting, confirm all seven sub-skills are available in the
skill registry. If any are missing, report which ones and halt.

### 2. Perceive
Invoke `perceive-input-en` on the raw user input.
Expected output: a structured `Intent` block:
```
Intent:
  goal: <one sentence>
  constraints: [...]
  context: <relevant background>
  success_criteria: <how to know we are done>
```

### 3. Plan
Invoke `plan-steps-en` with the `Intent` block.
Expected output: a numbered `StepList`:
```
StepList:
  1. <verb> <object>   [skill-hint: <name>]
  2. ...
```

### 4. Execute loop
For each step in `StepList`:
  a. Invoke `select-skill-en` → get `SelectedSkill`
  b. Invoke `execute-skill-en` with step + `SelectedSkill` → get `StepResult`
  c. Invoke `evaluate-result-en` with `StepResult` → get `Verdict`
     - `PASS`  → continue to next step
     - `RETRY` → repeat step (max 2 retries, then `FAIL`)
     - `FAIL`  → log reason, skip or halt depending on step criticality

### 5. Memory
After the loop (or on context-capacity warning ~80%), invoke
`manage-memory-en` to write or update `Handover-State.md`.
This enables the Overtake Loop pattern for long-running tasks.

### 6. Produce output
Invoke `produce-output-en` with the full `StepResult` list and
`Intent`. Deliver structured, readable final output.

## Overtake Loop pattern

When context approaches ~80% capacity mid-loop:
1. Call `manage-memory-en` → write `Handover-State.md`
2. Start a fresh agent session
3. Fresh session reads `Handover-State.md` → resumes from last `PASS` step

See `references/overtake-loop.md` for details.

## References

- `references/overtake-loop.md` — multi-session handover pattern
- `references/skill-class-model.md` — OO taxonomy for all skill types
