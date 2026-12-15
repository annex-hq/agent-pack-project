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
| [framing](skills/framing/SKILL.md)     | The user invokes `/project:framing`   |
| [decisions](skills/decisions/SKILL.md) | The user invokes `/project:decisions` |
| [design](skills/design/SKILL.md)       | The user invokes `/project:design`    |
| [backlog](skills/backlog/SKILL.md)     | The user invokes `/project:backlog`   |

Run them in this order:

1. `framing` writes the brief: the problem, who it is for, what is out of scope, measurable
   success criteria, capabilities, hypotheses and risks, and the level of each later stage.
2. `decisions` records the structuring decisions with the alternatives rejected, and
   verifies the technical hypotheses with throwaway spikes.
3. `design` defines identity, tokens, base components and key journeys, when the project
   has an interface.
4. `backlog` writes the roadmap, creates the GitHub issues of the current increment from a
   catalogue of foundation tickets, and writes one brief file per feature.

None of them runs on its own. None writes into the code repository except `backlog`, which
creates issues there.

## What it hands over

The issues and the feature brief files follow the
[issue handoff contract](contracts/issue-handoff.md). Whatever builds the issues relies on
that text alone: the plugin works with any builder that meets it, and a builder meets it
with an issue written by hand.
