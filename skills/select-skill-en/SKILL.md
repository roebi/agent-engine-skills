---
name: select-skill-en
description: >
  Matches a single step from a StepList to the best available skill in the
  skill registry. Outputs a SelectedSkill block with name, load path, and
  confidence. Use inside the Agent Engine execute loop, or when phrases like
  "which skill should I use", "find the right skill", "select a skill for
  this step", or "skill lookup" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: read
  topic: skill-registry
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Select Skill

Given one step from the `StepList`, finds the best matching skill in the
available skill registry.

## Input

- One step line from a `StepList`, e.g.:
  `2. write SKILL.md for new skill   [skill-hint: create-agent-skill-en]`
- The available skill registry (list of `name` + `description` entries).

## Output

```
SelectedSkill:
  step: <step number and text>
  skill: <skill-name>
  path: <skills/<skill-name>/SKILL.md>
  confidence: high | medium | low
  fallback: <skill-name or "none">
  reason: <one sentence>
```

## Steps

1. Extract the `skill-hint` from the step if present — treat as strong candidate.
2. Scan the skill registry: match step verbs and objects against skill descriptions.
3. Rank candidates by semantic match to the step action.
4. Set `confidence`:
   - `high` — clear match on name or trigger phrase.
   - `medium` — partial match, plausible.
   - `low` — no match found; use a generic fallback.
5. If `confidence: low`, set `fallback` to the most general applicable skill
   (e.g. a `Topic`-class skill covering the domain).
6. Output the `SelectedSkill` block.

## Notes

- Prefer specificity: a `OneStepProcess` skill beats a generic `Topic` skill.
- If two skills tie, prefer the one with a matching `crud-verb`.
- If no skill fits, output `skill: none` and flag for human review.

## References

- `references/skill-selection-reference.md` — detailed matching algorithm,
  confidence scoring table, fallback strategy, and example SelectedSkill blocks
