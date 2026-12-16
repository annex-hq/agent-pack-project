# project

```
/plugin install project --marketplace annex-hq/agent-pack-project
```

Prepare a project before any code. The preparation documents live in a directory of their
own, next to the code repository, never inside it. It is compatible with Claude Code and
Cursor.

## Skills

| Skill                                  | Use when                              |
| -------------------------------------- | ------------------------------------- |
| [project-framing](skills/project-framing/SKILL.md)     | The user invokes `/project:project-framing`   |
| [project-decisions](skills/project-decisions/SKILL.md) | The user invokes `/project:project-decisions` |
| [project-design](skills/project-design/SKILL.md)       | The user invokes `/project:project-design`    |
| [project-backlog](skills/project-backlog/SKILL.md)     | The user invokes `/project:project-backlog`   |

Run them in this order:

1. `project-framing` writes the brief: the problem, who it is for, what is out of scope, measurable
   success criteria, capabilities, hypotheses and risks, and the level of each later stage.
2. `project-decisions` records the structuring decisions with the alternatives rejected, and
   verifies the technical hypotheses with throwaway spikes.
3. `project-design` defines identity, tokens, base components and key journeys, when the project
   has an interface.
4. `project-backlog` writes the roadmap, creates the GitHub issues of the current increment from a
   catalogue of foundation tickets, and writes one brief file per feature.

None of them runs on its own. None writes into the code repository except `project-backlog`, which
creates issues there.

## What it hands over

The issues and the feature brief files follow the
[issue handoff contract](contracts/issue-handoff.md). Whatever builds the issues relies on
that text alone: the plugin works with any builder that meets it, and a builder meets it
with an issue written by hand.
