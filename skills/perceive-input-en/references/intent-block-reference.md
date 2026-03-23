# Perceive Input — Extended Reference

## Intent block field guide

### `goal`
- One sentence, starts with an action verb.
- Describes the end state, not the process.
- Bad:  `"We need to work on the skill files."`
- Good: `"Create three new agent skills and push them to GitHub."`

### `constraints`
- Hard limits that must not be violated.
- Examples: file format, target directory, tool restrictions, deadline, language.
- If none are stated, write `constraints: []`.

### `context`
- Background the agent needs to act correctly.
- Include: current working directory, existing files, prior session summary,
  domain-specific terms, or any `ResumptionContext` from `Handover-State.md`.
- Keep to the minimum needed — do not dump unrelated history.

### `success_criteria`
- Observable, testable end state.
- Must be verifiable without ambiguity.
- Bad:  `"It should look good."`
- Good: `"All three SKILL.md files pass skills-ref validate with exit code 0."`

## Ambiguity handling

When the input is ambiguous on the primary goal, ask **one** clarifying question
before writing the Intent block. Do not ask multiple questions at once.

Priority order for resolving ambiguity:
1. `Handover-State.md` — does it already define the goal?
2. Explicit user statement — is there a direct instruction?
3. Implicit context — can the goal be inferred safely?
4. Ask — only if none of the above resolves it.

## Resumption from Handover-State.md

When `Handover-State.md` is present:
1. Copy `Intent` verbatim from the file — do not re-parse.
2. Merge `ResumptionContext` into the `context` field.
3. Mark the Intent block with `resumed: true`.

```
Intent:
  goal: <copied from Handover-State.md>
  constraints: [<copied>]
  context: <original context> + <ResumptionContext appended>
  success_criteria: <copied>
  resumed: true
```

## Example Intent blocks

### Fresh task
```
Intent:
  goal: Scaffold the agent-engine-skills repository with all eight skill directories.
  constraints:
    - Follow agentskills.io specification
    - License all skills CC BY-NC-SA 4.0
    - Author field must be roebi
  context: >
    Working in /home/claude/agent-engine-skills.
    Skill class model uses: Process, OneStepProcess, Role, Topic.
  success_criteria: >
    All eight SKILL.md files exist and pass skills-ref validate.
  resumed: false
```

### Resumed task
```
Intent:
  goal: Scaffold the agent-engine-skills repository with all eight skill directories.
  constraints: [...]
  context: >
    Steps 1–4 completed. skills/ directory exists with four SKILL.md files.
    Remaining: execute-skill-en, evaluate-result-en, manage-memory-en, produce-output-en.
  success_criteria: >
    All eight SKILL.md files exist and pass skills-ref validate.
  resumed: true
```
