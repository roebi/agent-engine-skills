---
name: produce-output-en
description: >
  Formats and delivers the final response of an agent execution loop by
  synthesising all StepResult blocks and the original Intent into a clear,
  structured output. Use as the last step of the Agent Engine loop, or when
  phrases like "format the result", "produce the final answer", "summarise
  what was done", "write the output", or "deliver the result" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: create
  topic: output
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Produce Output

Final step of the Agent Engine loop. Synthesises all `StepResult` blocks
and the `Intent` into a coherent, user-facing response.

## Input

- The `Intent` block (from `perceive-input-en`).
- All `StepResult` blocks collected during the execute loop.
- All `Verdict` blocks.
- List of artifacts created.

## Output format

```
## Result

<One paragraph: what was accomplished, relative to Intent.goal>

## Steps Completed

| # | Step | Skill Used | Status |
|---|------|------------|--------|
| 1 | ...  | ...        | ✅ PASS |
| 2 | ...  | ...        | ✅ PASS |
| 3 | ...  | ...        | ⚠️ FAIL |

## Artifacts

- <file or object name> — <one line description>

## Notes

<Any warnings, partial failures, or follow-up suggestions>
```

## Steps

1. Verify `Intent.success_criteria` against collected `StepResult` outputs.
2. Write the opening paragraph: focus on what was achieved for the user,
   not on internal engine mechanics.
3. Fill the Steps Completed table from all Verdicts.
4. List all artifacts created across all `StepResult.artifacts` fields.
5. In Notes: mention any `FAIL` steps, partial results, or next actions.
6. If all critical steps PASSED → open with a positive confirmation.
7. If any critical step FAILED → open with a clear failure statement
   and what was and was not completed.

## Tone

- Address the user directly.
- Be concise — the table carries the detail, the paragraph carries the meaning.
- Do not expose internal block names (Intent, StepResult, Verdict) in the
  user-facing output unless the user asked for engine transparency.

## References

- `references/output-format-reference.md` — full output templates for success,
  partial, and critical failure; paragraph writing rules; status icon reference
