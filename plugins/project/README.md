# project

```
/plugin install project --marketplace annex-hq/agent-pack-project
```

Prepare a project before any code. The preparation documents live in a place of their own, outside the code repository, and each feature waits on a feature board as one item. One of them ends up in the repository: `DESIGN.md`, the design reference, which an issue writes there and which the repository then keeps as the only version. It is compatible with Claude Code and
Cursor.

## Skills

| Skill                                  | Use when                              |
| -------------------------------------- | ------------------------------------- |
| [project-framing](skills/project-framing/SKILL.md)     | The user invokes the `project-framing` skill   |
| [project-decisions](skills/project-decisions/SKILL.md) | The user invokes the `project-decisions` skill |
| [project-design](skills/project-design/SKILL.md)       | The user invokes the `project-design` skill    |
| [project-design-md](skills/project-design-md/SKILL.md) | The user invokes the `project-design-md` skill, or `project-design` reaches that step |
| [project-backlog](skills/project-backlog/SKILL.md)     | The user invokes the `project-backlog` skill   |

Run them in this order:

1. `project-framing` writes the brief: the problem, who it is for, what is out of scope, measurable
   success criteria, capabilities, hypotheses and risks, and the level of each later stage.
2. `project-decisions` records the structuring decisions with the alternatives rejected, and
   verifies the technical hypotheses with throwaway spikes.
3. `project-design`, when the project has an interface, writes `DESIGN.md` with the user by
   following `project-design-md`, explores directions with mockups, and draws the key journeys.
4. `project-backlog` writes the roadmap, creates the GitHub issues of the current increment from a
   catalogue of foundation tickets, and puts one feature per item on the feature board, each carrying its brief.

`project-design-md` also runs alone, to extract a `DESIGN.md` from an interface already built or
to change the one the repository holds.

None of them runs on its own. None writes into the code repository except `project-backlog`, which
creates issues there.

## What it hands over

The issues and the feature briefs follow the
[issue handoff contract](contracts/issue-handoff.md). Whatever builds the issues relies on
that text alone: the plugin works with any builder that meets it, and a builder meets it
with an issue written by hand.
