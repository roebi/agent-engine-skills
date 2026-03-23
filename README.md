# agent-engine-skills

> An Agent Engine built entirely from composable Agent Skills.

[![agentskills.io](https://img.shields.io/badge/spec-agentskills.io-blue)](https://agentskills.io/specification)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## What is this?

The Agent Engine is a `Process`-class skill that orchestrates seven
`OneStepProcess` sub-skills into a complete autonomous execution loop.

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
  ┌──────────────────────────────────────┐
  │  for each step:                      │
  │  [ select-skill-en ]                 │
  │        │                             │
  │        ▼                             │
  │  [ execute-skill-en ]                │
  │        │                             │
  │        ▼                             │
  │  [ evaluate-result-en ] ──retry──►   │
  └──────────────────────────────────────┘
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

## Skills in this repo

| Skill | Class | Role |
|---|---|---|
| [`agent-engine-en`](skills/agent-engine-en/SKILL.md) | Process | Main orchestrator |
| [`perceive-input-en`](skills/perceive-input-en/SKILL.md) | OneStepProcess | Parse input → Intent |
| [`plan-steps-en`](skills/plan-steps-en/SKILL.md) | OneStepProcess | Intent → StepList |
| [`select-skill-en`](skills/select-skill-en/SKILL.md) | OneStepProcess | Step → SelectedSkill |
| [`execute-skill-en`](skills/execute-skill-en/SKILL.md) | OneStepProcess | Run skill → StepResult |
| [`evaluate-result-en`](skills/evaluate-result-en/SKILL.md) | OneStepProcess | StepResult → Verdict |
| [`manage-memory-en`](skills/manage-memory-en/SKILL.md) | OneStepProcess | Read/write Handover-State.md |
| [`produce-output-en`](skills/produce-output-en/SKILL.md) | OneStepProcess | StepResults → final output |

## Key patterns

**Overtake Loop** — when context hits ~80%, `manage-memory-en` writes
`Handover-State.md`. A fresh session reads it and resumes from the last
completed step. Full details in
[`skills/agent-engine-en/references/overtake-loop.md`](skills/agent-engine-en/references/overtake-loop.md).

## Specification

All skills follow the [agentskills.io open specification](https://agentskills.io/specification).

## License

Documentation and skills: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)  
Author: [roebi](https://github.com/roebi)
