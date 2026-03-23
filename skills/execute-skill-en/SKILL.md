---
name: execute-skill-en
description: >
  Loads and invokes a selected skill for one step in the agent loop, then
  captures the result as a StepResult block. Use inside the Agent Engine
  execute loop, or when phrases like "run this skill", "invoke the skill",
  "execute step", or "apply skill to step" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: create
  topic: skill-execution
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Execute Skill

Loads the skill identified by `select-skill-en`, executes it against the
current step, and wraps the output in a `StepResult` block.

## Input

- A `SelectedSkill` block (from `select-skill-en`).
- The current step text and any relevant prior `StepResult` outputs.
- The full `Intent` block for context.

## Output

```
StepResult:
  step: <step number and text>
  skill-used: <skill-name>
  status: success | partial | failed
  output: |
    <raw output produced by the skill>
  artifacts: [<list of files/objects created, if any>]
  notes: <any warnings or side effects>
```

## Steps

1. Load `SelectedSkill.path` — read the full SKILL.md body.
2. Follow the skill's instructions with the step as the task input.
3. Pass prior `StepResult.output` values as context where relevant.
4. Capture all output — text, files, commands run, code written.
5. Set `status`:
   - `success` — skill produced expected output, no errors.
   - `partial` — output exists but is incomplete or has warnings.
   - `failed`  — skill produced no usable output or threw an error.
6. List all created files/objects in `artifacts`.
7. Output the `StepResult` block.

## Safety rules

- Never execute destructive operations without a `--dry-run` check first.
- If the skill requires credentials or network access not available, set
  `status: failed` and note the missing resource.
- Respect the skill's `compatibility` field — do not run if requirements
  are unmet.

## References

- `references/stepresult-reference.md` — field guide, pre-execution checklist,
  context passing rules, and example StepResult blocks
