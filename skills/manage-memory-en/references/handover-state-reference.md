# Manage Memory — Extended Reference

## Handover-State.md full example

```markdown
# Handover State

## Intent
goal: Scaffold the agent-engine-skills repository with all eight skill directories.
constraints:
  - Follow agentskills.io specification
  - License all skills CC BY-NC-SA 4.0
  - Author field must be roebi
context: >
  Working in /home/claude/agent-engine-skills.
  Skill class model: Process, OneStepProcess, Role, Topic.
success_criteria: >
  All eight SKILL.md files exist and pass skills-ref validate with exit code 0.

## CompletedSteps
- [PASS] 1. create directory structure   (skill: create-agent-skill-en)
- [PASS] 2. write SKILL.md for agent-engine-en   (skill: create-agent-skill-en)
- [PASS] 3. write SKILL.md for perceive-input-en   (skill: create-agent-skill-en)
- [PASS] 4. write SKILL.md for plan-steps-en   (skill: create-agent-skill-en)

## PendingSteps
- [ ] 5. write SKILL.md for select-skill-en   [skill-hint: create-agent-skill-en]
- [ ] 6. write SKILL.md for execute-skill-en   [skill-hint: create-agent-skill-en]
- [ ] 7. write SKILL.md for evaluate-result-en   [skill-hint: create-agent-skill-en]
- [ ] 8. write SKILL.md for manage-memory-en   [skill-hint: create-agent-skill-en]
- [ ] 9. write SKILL.md for produce-output-en   [skill-hint: create-agent-skill-en]
- [ ] 10. write README.md   
- [ ] 11. validate all SKILL.md files   [critical]

## ResumptionContext
Working directory: /home/claude/agent-engine-skills
Artifacts so far:
  - skills/agent-engine-en/SKILL.md
  - skills/agent-engine-en/references/overtake-loop.md
  - skills/agent-engine-en/references/skill-class-model.md
  - skills/perceive-input-en/SKILL.md
  - skills/plan-steps-en/SKILL.md
Note: references/ subdirectories were created but not yet populated.

## LastUpdated
2026-03-23T10:42:00Z
```

## Write triggers and timing

| Trigger                          | Action                                |
|----------------------------------|---------------------------------------|
| Context usage ~80%               | Write Handover-State.md, then pause   |
| Session ending before completion | Write Handover-State.md               |
| Explicit user request            | Write Handover-State.md               |
| Task fully complete              | Delete Handover-State.md (clean up)   |

## Consistency rules

- Always **overwrite** the full file — never append partial updates.
- Write atomically: compose the full content in memory first, then write once.
- If a write fails mid-way, log the error — do not leave a partial file.
- `LastUpdated` must be ISO 8601 UTC: `YYYY-MM-DDTHH:MM:SSZ`.

## Read triggers

| Condition                                  | Action                              |
|--------------------------------------------|-------------------------------------|
| `Handover-State.md` present at session start | Read and resume from PendingSteps |
| `Handover-State.md` missing                | Start fresh, no resume              |
| `Handover-State.md` corrupt/unreadable     | Log warning, start fresh            |

## Clean-up

When all steps reach `[PASS]` and the task is complete:
1. Confirm success with `produce-output-en`.
2. Delete `Handover-State.md` from the working directory.
3. Log: `"Handover-State.md removed — task complete."`

Keeping stale handover files causes false resumptions in future sessions.
