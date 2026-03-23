# Execute Skill — Extended Reference

## StepResult field guide

### `status` values

| Value     | Meaning                                                          |
|-----------|------------------------------------------------------------------|
| `success` | Skill completed fully, output meets step requirements            |
| `partial` | Output exists but is incomplete, has placeholders, or has warnings |
| `failed`  | No usable output produced, or a hard error occurred              |

### `output`
- Include the full raw output of the skill invocation.
- For file-creation steps: include the file path and a short content summary.
- For command steps: include stdout/stderr snippets (truncate at ~50 lines).
- For text-generation steps: include the generated text in full.

### `artifacts`
List every file or object created or modified by this step:
```
artifacts:
  - skills/perceive-input-en/SKILL.md   (created)
  - skills/perceive-input-en/references/intent-block-reference.md   (created)
```
Empty list `[]` if no files were touched.

### `notes`
Record anything the evaluator or next step should know:
- Warnings from the skill.
- Side effects (directories created, env vars set).
- Assumptions made due to missing input.

## Pre-execution checklist

Before invoking the skill, verify:

- [ ] `SelectedSkill.path` resolves to a readable SKILL.md.
- [ ] `SelectedSkill.confidence` is not `low` (if low, flag before proceeding).
- [ ] The skill's `compatibility` requirements are met (binaries, network, credentials).
- [ ] For destructive operations: a `--dry-run` was run first, or the step is marked `[critical]` and the user confirmed.

## Handling missing skills

If `SelectedSkill.skill == none`:
1. Do not attempt execution.
2. Set `status: failed`.
3. Set `notes` to: `"No matching skill found. Human review required."`
4. Pass to `evaluate-result-en` — it will issue a `FAIL` verdict.

## Context passing between steps

Pass prior `StepResult.output` values when:
- The current step's skill explicitly needs earlier output as input.
- The current step modifies a file created in an earlier step.

Do NOT pass all prior outputs blindly — select only what is relevant
to keep context lean (KISS principle).

## Example StepResult blocks

### Success
```
StepResult:
  step: 3. write SKILL.md for perceive-input-en
  skill-used: create-agent-skill-en
  status: success
  output: |
    Created skills/perceive-input-en/SKILL.md (47 lines).
    Frontmatter: name, description, license, metadata all present.
    Body: When to use, Steps, Quality checks sections written.
  artifacts:
    - skills/perceive-input-en/SKILL.md   (created)
  notes:
```

### Partial
```
StepResult:
  step: 11. validate all SKILL.md files
  skill-used: (skills-ref CLI)
  status: partial
  output: |
    7/8 skills validated OK.
    FAIL: skills/select-skill-en/SKILL.md — missing `name` field in frontmatter.
  artifacts: []
  notes: "One skill failed validation. Retry with corrected frontmatter."
```

### Failed
```
StepResult:
  step: 12. push repo to GitHub
  skill-used: (git CLI)
  status: failed
  output: |
    fatal: repository 'https://github.com/roebi/agent-engine-skills.git' not found
  artifacts: []
  notes: "Repo does not exist yet on GitHub. Create it first via gh repo create."
```
