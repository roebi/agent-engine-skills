---
name: evaluate-result-en
description: >
  Assesses a StepResult block and returns a Verdict of PASS, RETRY, or FAIL
  with reasoning. Use inside the Agent Engine execute loop, or when phrases
  like "check the result", "did the step succeed", "evaluate output",
  "should we retry", or "assess step result" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: read
  topic: evaluation
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Evaluate Result

Receives a `StepResult` and the `Intent` to decide whether the step
outcome is acceptable, needs a retry, or has failed.

## Input

- A `StepResult` block (from `execute-skill-en`).
- The original `Intent` block (for success criteria).
- Retry count for the current step (0, 1, or 2).

## Output

```
Verdict:
  step: <step number and text>
  verdict: PASS | RETRY | FAIL
  reason: <one sentence>
  suggestion: <what to change on retry, or empty if PASS/FAIL>
```

## Decision rules

| Condition                                        | Verdict |
|--------------------------------------------------|---------|
| `StepResult.status == success`                   | PASS    |
| `StepResult.status == partial` AND retry < 2     | RETRY   |
| `StepResult.status == failed`  AND retry < 2     | RETRY   |
| `StepResult.status == partial` AND retry >= 2    | FAIL    |
| `StepResult.status == failed`  AND retry >= 2    | FAIL    |
| Output contradicts `Intent.success_criteria`     | RETRY or FAIL |

## Steps

1. Compare `StepResult.output` against `Intent.success_criteria`.
2. Apply the decision rules table above.
3. For `RETRY`: write a concrete `suggestion` — what input, approach,
   or skill parameter to change on the next attempt.
4. For `FAIL` on a `[critical]` step: the calling engine should halt.
5. For `FAIL` on a non-critical step: the calling engine may continue.
6. Output the `Verdict` block.

## References

- `references/evaluation-decision-reference.md` — full decision table,
  criteria checklist, suggestion writing guide, and example Verdict blocks
