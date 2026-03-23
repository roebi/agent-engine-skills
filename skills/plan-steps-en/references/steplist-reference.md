# Plan Steps — Extended Reference

## StepList format rules

```
StepList:
  1. <verb> <object>   [skill-hint: <skill-name>]   [critical]
  2. <verb> <object>   [skill-hint: <skill-name>]
  ...
```

- Every step starts with an **action verb** (create, write, run, validate, push, ...).
- One atomic action per step — no "and", no "then".
- `[skill-hint]` is optional but strongly recommended when a specific skill matches.
- `[critical]` marks steps where failure must halt the entire engine.

## What makes a step atomic?

A step is atomic if:
- It can be delegated to a single skill invocation.
- Its output can be fully captured in one `StepResult`.
- It does not silently depend on a sub-step hidden inside it.

If a step needs two skills → split it into two steps.

## Criticality guide

Mark `[critical]` when:
- Later steps cannot proceed without this step's output (hard dependency).
- Failure would leave the system in a broken or inconsistent state.
- The step involves irreversible changes (git push, file delete, API call).

Do NOT mark `[critical]` when:
- The step is a quality enhancement (linting, optional validation).
- Failure can be noted and the task still delivers meaningful value.

## Topological ordering

Steps must be ordered so that each step only depends on outputs
of earlier steps. Check before finalising:

1. List each step's **inputs** (what it needs).
2. List each step's **outputs** (what it produces).
3. Verify: every required input is produced by an earlier step or already exists.

## Skill hint selection

Use `skill-hint` when the step clearly maps to a known skill name.
If uncertain, omit rather than guess — `select-skill-en` will find the best match.

| Step verb/object pattern         | Likely skill-hint                  |
|----------------------------------|------------------------------------|
| create / write SKILL.md          | create-agent-skill-en              |
| validate skill                   | (skills-ref CLI, no skill yet)     |
| push to GitHub                   | (git CLI, no skill yet)            |
| perceive / parse input           | perceive-input-en                  |
| plan / decompose task            | plan-steps-en                      |
| write Handover-State             | manage-memory-en                   |

## Example StepList

```
StepList:
  1. create directory structure for agent-engine-skills repo   [skill-hint: create-agent-skill-en]   [critical]
  2. write SKILL.md for agent-engine-en   [skill-hint: create-agent-skill-en]   [critical]
  3. write SKILL.md for perceive-input-en   [skill-hint: create-agent-skill-en]
  4. write SKILL.md for plan-steps-en   [skill-hint: create-agent-skill-en]
  5. write SKILL.md for select-skill-en   [skill-hint: create-agent-skill-en]
  6. write SKILL.md for execute-skill-en   [skill-hint: create-agent-skill-en]
  7. write SKILL.md for evaluate-result-en   [skill-hint: create-agent-skill-en]
  8. write SKILL.md for manage-memory-en   [skill-hint: create-agent-skill-en]
  9. write SKILL.md for produce-output-en   [skill-hint: create-agent-skill-en]
  10. write README.md for repo root
  11. validate all SKILL.md files   [critical]
```
