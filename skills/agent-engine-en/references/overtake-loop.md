# Overtake Loop Pattern

The Overtake Loop enables long-running agent tasks to span multiple
LLM sessions without losing progress.

## Why it is needed

LLM context windows fill up. At ~80% capacity, the agent can no longer
reliably hold the full task history. Instead of failing or truncating,
the agent hands off cleanly to a fresh session.

## How it works

```
Session A                      Session B
─────────────────────          ─────────────────────
perceive → plan → execute      read Handover-State.md
  step 1 ✅                      → resume from step 4
  step 2 ✅                    execute
  step 3 ✅                      step 4 ✅
  [~80% context]                 step 5 ✅
  manage-memory-en WRITE         produce-output-en
  → Handover-State.md       
```

## Trigger condition

Monitor context usage. When the running estimate reaches **~80%**:
1. Finish the current step cleanly (do not mid-step).
2. Call `manage-memory-en` in write mode.
3. Inform the user: "Context limit approaching. State saved to
   `Handover-State.md`. Start a new session and load this file to continue."

## Resumption

In the new session:
1. `Handover-State.md` is detected by `perceive-input-en`.
2. `manage-memory-en` reads it in read mode.
3. The execute loop resumes from the first `PendingStep`.

## Key invariants

- `Handover-State.md` must always be consistent (no partial writes).
- Completed steps are never re-executed (idempotency assumption).
- The `Intent` block is preserved verbatim across sessions.
