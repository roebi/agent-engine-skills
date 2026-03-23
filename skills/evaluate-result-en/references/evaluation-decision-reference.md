# Evaluation Decision Reference

Extended rules and examples for `evaluate-result-en`.

## Full decision table

| StepResult.status | Retry count | Output vs success_criteria | Verdict |
|-------------------|-------------|----------------------------|---------|
| `success`         | any         | meets criteria             | PASS    |
| `success`         | any         | does NOT meet criteria     | RETRY   |
| `partial`         | 0 or 1      | any                        | RETRY   |
| `partial`         | 2           | any                        | FAIL    |
| `failed`          | 0 or 1      | any                        | RETRY   |
| `failed`          | 2           | any                        | FAIL    |

> Max retries = 2. After the second retry the verdict is always FAIL.

## What counts as "meets criteria"?

Compare `StepResult.output` against `Intent.success_criteria` using these checks:

1. **Existence** — was any output produced at all?
2. **Format** — is the output in the expected shape (file, JSON block, text, ...)?
3. **Completeness** — does it cover all required parts of the step?
4. **Correctness** — is it free of obvious errors, contradictions, or placeholders?

If all four pass → criteria met → lean toward PASS (or RETRY if `partial`).

## How to write a good `suggestion` for RETRY

The `suggestion` field must be actionable. Examples:

| Bad suggestion                  | Good suggestion                                        |
|---------------------------------|--------------------------------------------------------|
| "Try again"                     | "Pass the `--dry-run` flag to avoid the file conflict" |
| "The output was incomplete"     | "Include the missing `artifacts` list in StepResult"   |
| "Something went wrong"          | "Skill requires `bash` — confirm it is available first"|

## Critical vs non-critical step handling

Steps marked `[critical]` in the `StepList`:
- A `FAIL` verdict on a critical step → **halt the engine immediately**.
- Report to `produce-output-en` what was completed before the halt.

Steps not marked `[critical]`:
- A `FAIL` verdict → log it, continue to the next step.
- Surface skipped steps in the `Notes` section of the final output.

## Example Verdict blocks

### PASS
```
Verdict:
  step: 2. write SKILL.md for perceive-input-en
  verdict: PASS
  reason: SKILL.md created with valid frontmatter and body under 500 lines.
  suggestion:
```

### RETRY
```
Verdict:
  step: 3. validate skill with skills-ref   [critical]
  verdict: RETRY
  reason: skills-ref exited with code 1 — missing required `name` field.
  suggestion: Add `name: perceive-input-en` to SKILL.md frontmatter, then re-run.
```

### FAIL
```
Verdict:
  step: 3. validate skill with skills-ref   [critical]
  verdict: FAIL
  reason: skills-ref not installed and network access is unavailable.
  suggestion:
```
