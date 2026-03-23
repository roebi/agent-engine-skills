# Select Skill — Extended Reference

## Matching algorithm (detailed)

### Step 1 — Honour the skill-hint
If the step contains `[skill-hint: <name>]` and that skill exists in the
registry → set it as the candidate with `confidence: high`.
Still verify it is a real match before accepting.

### Step 2 — Verb matching
Extract the action verb from the step. Map to CRUD:

| Step verb(s)                          | crud-verb |
|---------------------------------------|-----------|
| create, write, scaffold, generate     | create    |
| read, parse, load, extract, fetch     | read      |
| update, edit, fix, modify, patch      | update    |
| delete, remove, clean, purge          | delete    |

Find skills whose `metadata.crud-verb` matches.

### Step 3 — Topic matching
Extract the object/domain noun from the step.
Match against skill `name` and `description` keywords.

### Step 4 — Class preference
When multiple skills match equally, prefer in this order:
1. `OneStepProcess` — most specific action
2. `Process` — broader orchestration
3. `Topic` — domain knowledge only
4. `Role` — persona, least specific

### Step 5 — Confidence scoring

| Condition                                              | Confidence |
|--------------------------------------------------------|------------|
| skill-hint present AND skill exists AND verbs match    | high       |
| name or trigger phrase exact match                     | high       |
| verb + topic both match, no hint                       | medium     |
| partial topic match only                               | medium     |
| no match found, using generic fallback                 | low        |

## Fallback strategy

When `confidence: low`:
- Use the most general `Topic`-class skill covering the domain.
- If no Topic skill either → `skill: none`, flag for human review.
- Never invent a skill name that does not exist in the registry.

## Example SelectedSkill blocks

### High confidence (hint confirmed)
```
SelectedSkill:
  step: 2. write SKILL.md for agent-engine-en
  skill: create-agent-skill-en
  path: skills/create-agent-skill-en/SKILL.md
  confidence: high
  fallback: none
  reason: skill-hint matched an existing skill with crud-verb create and topic skill.
```

### Medium confidence (no hint, inferred)
```
SelectedSkill:
  step: 5. push repo to GitHub
  skill: git-workflow-en
  path: skills/git-workflow-en/SKILL.md
  confidence: medium
  fallback: none
  reason: Step verb "push" maps to update, topic "GitHub" matches git-workflow-en description.
```

### Low confidence (no match)
```
SelectedSkill:
  step: 7. publish package to PyPI
  skill: none
  path:
  confidence: low
  fallback: python-packaging-en
  reason: No skill with crud-verb=create and topic=pypi found; suggesting python-packaging-en as domain reference.
```
