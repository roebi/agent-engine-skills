---
name: manage-memory-en
description: >
  Reads and writes the Handover-State.md file to persist agent execution
  state across sessions, enabling the Overtake Loop pattern for long-running
  tasks. Use when context approaches ~80% capacity, when a session ends mid-task,
  or when phrases like "save state", "write handover", "resume from last step",
  "overtake loop", or "update Handover-State" appear.
license: CC BY-NC-SA 4.0
metadata:
  author: roebi
  skill-class: OneStepProcess
  crud-verb: update
  topic: memory
  part-of: agent-engine-en
  spec: https://agentskills.io/specification
---

# Manage Memory

Persists and restores agent execution state via `Handover-State.md`,
supporting multi-session task continuity (Overtake Loop pattern).

## File: Handover-State.md schema

```markdown
# Handover State

## Intent
<copy of the Intent block from perceive-input-en>

## CompletedSteps
- [PASS] 1. <step text>   (skill: <skill-used>)
- [PASS] 2. <step text>   (skill: <skill-used>)

## PendingSteps
- [ ] 3. <step text>   [skill-hint: <name>]
- [ ] 4. <step text>   [skill-hint: <name>]

## ResumptionContext
<Any notes the next session needs to continue correctly.
 Include file paths of artifacts created so far.>

## LastUpdated
<ISO 8601 timestamp>
```

## Write mode (save state)

Triggered when:
- Context usage hits ~80%, OR
- The current session is ending before task completion.

Steps:
1. Collect all `StepResult` blocks with `Verdict: PASS`.
2. Collect remaining `StepList` items not yet executed.
3. Write `Handover-State.md` to the working directory root.
4. Summarise artifacts created so far in `ResumptionContext`.
5. Confirm write with a one-line status message.

## Read mode (resume state)

Triggered when:
- A `Handover-State.md` is present at session start.

Steps:
1. Read `Handover-State.md`.
2. Pass `Intent` to `perceive-input-en` as context (skip re-parsing).
3. Reconstruct `StepList` from `PendingSteps` only.
4. Pass `ResumptionContext` to the first `execute-skill-en` call.
5. Continue the execute loop from the first pending step.

## Notes

- Always overwrite (not append) `Handover-State.md` on each write.
- `LastUpdated` must be an ISO 8601 UTC timestamp.
- If `Handover-State.md` is corrupt or unreadable, start fresh and log a warning.

## References

- `references/handover-state-reference.md` — full file example, write/read triggers,
  consistency rules, and clean-up protocol
