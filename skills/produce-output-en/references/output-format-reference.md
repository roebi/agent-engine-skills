# Produce Output — Extended Reference

## Output format variants

### Full success (all critical steps PASSED)

```
## Result

All eight agent engine skills were successfully scaffolded and validated.
The repository is ready to push to GitHub as `roebi/agent-engine-skills`.

## Steps Completed

| # | Step                                  | Skill Used             | Status  |
|---|---------------------------------------|------------------------|---------|
| 1 | create directory structure            | create-agent-skill-en  | ✅ PASS |
| 2 | write SKILL.md for agent-engine-en    | create-agent-skill-en  | ✅ PASS |
| 3 | write SKILL.md for perceive-input-en  | create-agent-skill-en  | ✅ PASS |
...

## Artifacts

- skills/agent-engine-en/SKILL.md — main Process orchestrator
- skills/perceive-input-en/SKILL.md — parses raw input into Intent block
- README.md — repo overview with ASCII diagram

## Notes

All SKILL.md files passed skills-ref validate (exit code 0).
```

### Partial success (non-critical step FAILED)

```
## Result

Seven of eight agent engine skills were scaffolded and validated.
One non-critical step failed (see Notes). The core engine is functional.

## Steps Completed

| # | Step                        | Skill Used            | Status  |
|---|-----------------------------|------------------------|---------|
...
| 11 | validate all SKILL.md files | skills-ref CLI        | ⚠️ FAIL |

## Artifacts

- skills/agent-engine-en/SKILL.md
- ...

## Notes

Step 11 failed: skills-ref is not installed in this environment.
Manual validation recommended: `pip install skills-ref && skills-ref validate ./skills/<n>`.
All other steps completed successfully.
```

### Critical failure (engine halted)

```
## Result

The task could not be completed. A critical step failed and the engine halted.
Partial work has been saved to `Handover-State.md` for resumption.

## Steps Completed

| # | Step                               | Skill Used            | Status  |
|---|------------------------------------|-----------------------|---------|
| 1 | create directory structure         | create-agent-skill-en | ✅ PASS |
| 2 | write SKILL.md for agent-engine-en | create-agent-skill-en | ❌ FAIL |

## Artifacts

- skills/agent-engine-en/ (directory only, SKILL.md incomplete)

## Notes

Step 2 failed after 2 retries: create-agent-skill-en could not access the
agentskills.io specification (network unavailable).
Resume by loading `Handover-State.md` in a new session with network access.
```

## Writing the opening paragraph

Rules:
- Address the user directly ("Your repo is ready" not "The task completed").
- Lead with outcome, not process ("All skills were created" not "I ran the engine").
- One paragraph maximum — tables carry the detail.
- Match the tone to the result: positive for full success, factual for partial/failure.
- Never expose internal block names (Intent, StepResult, Verdict) unless the user
  asked for engine transparency mode.

## Status icon reference

| Verdict | Icon |
|---------|------|
| PASS    | ✅   |
| FAIL    | ❌   |
| PARTIAL | ⚠️   |
| SKIPPED | ⏭️   |
