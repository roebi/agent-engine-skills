# Skill Class Model

Object-oriented taxonomy for all Agent Skills in this ecosystem.

## Class hierarchy

```
Skill (base)
├── Role
├── Topic
└── Process
    └── OneStepProcess
```

## Class definitions

### Skill (base)
Abstract base. All skills have: `name`, `description`, `license`, `metadata`.

### Role
A persona or behavioural mode the agent adopts.
Example: `teacher-en`, `creative-mentor-en`

### Topic
Domain knowledge the agent can draw on.
Example: `git-workflow-en`, `python-packaging-en`

### Process
An ordered sequence of steps to accomplish a goal.
Example: `agent-engine-en`, `create-python-project-github-en`

### OneStepProcess
A single atomic action within a Process.
All seven engine sub-skills are `OneStepProcess`.
Example: `perceive-input-en`, `execute-skill-en`

## Metadata fields

```yaml
metadata:
  skill-class: Role | Topic | Process | OneStepProcess
  crud-verb: create | read | update | delete   # primary action
  topic: <domain noun>                         # for Topic/Process skills
  requires-role: <role-skill-name>             # optional
  part-of: <parent-process-skill-name>         # for OneStepProcess
```

## Naming convention

| Class          | Pattern                          | Example                        |
|----------------|----------------------------------|--------------------------------|
| Role           | `role-<name>-en`                 | `role-teacher-en`              |
| Topic          | `<topic>-en`                     | `git-workflow-en`              |
| Process        | `<crud-verb>-<topic>-en`         | `create-agent-skill-en`        |
| OneStepProcess | `<crud-verb>-<topic>-en`         | `perceive-input-en`            |
