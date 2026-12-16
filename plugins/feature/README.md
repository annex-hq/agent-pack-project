# feature

```
/plugin install feature --marketplace annex-hq/agent-pack-project
```

Take one feature from its options to a pull request: settle the decisions, then publish the
tickets and build them. Install it in the project where the feature is built. It is
compatible with Claude Code and Cursor.

## Running a skill

On Claude Code a skill runs as `/feature:<skill>`; on Cursor it runs as `/<skill>`. The
examples below use the Claude Code form.

## From a ticket to a pull request

1. Type `/feature:grill` and answer until the need is settled.
2. Put its final record in a GitHub issue.
3. Open a new session: the interview left in the context is read again at every request of
   the run.
4. Type `/feature:ship-github-issue <issue url>`.
5. Review and merge the pull request.

`ship-github-issue` checks the access, the repository and the issue, drafts the tickets, has a fresh
agent review the plan, publishes them as sub-issues, builds them by following `implement`,
and opens one pull request. It cuts a need into several tickets only for results delivered
separately, a shared structure or a part too big for one run: a single ticket is built with
no sub-issue and no plan review. An issue that has sub-issues, or already is a ticket with
checkable acceptance criteria, is built as it is. It asks no confirmation. It stops on a
decision the issue does not hold or on a blocker, with the question as a comment on the
issue; type the same command again once answered. It needs `gh` authenticated with the
`project` scope and write access to the repository. A
permission mode that lets commands run without asking keeps the run unattended.

## Features on Linear

For a project whose features live in Linear. Two commands, nothing to prepare in the
repository:

1. `/feature:linear-add <idea>` records the idea in the `Backlog`.
2. `/feature:linear-work [item]` moves a feature forward from where it stands: the analysis
   of `grill` (`Grilled`), the spec of `to-spec` (`Specified`), then a GitHub issue holding
   that spec (`In Progress`). Without an item, it proposes the next one.

The analysis is saved on the item after each round, so the same command resumes it in a new
session. Approving the spec also opens the GitHub issue, unless you ask to keep it in Linear.
An item turns `Done` once its change is in production, checked at the next command. The
first time, give the Linear project's link; the project description then names the
repository. The team needs the statuses `Backlog`, `Grilled`, `Specified`, `In Progress` and
`Done`: the commands name the missing ones, which you add in Linear. It needs a Linear
connector and `gh`.

## Preparing a project for unattended runs

Type `/feature:init-ship` once in a project where issues are built with nobody watching. It
writes `agent-setup.json` at the root, naming two commands in whatever language the project
uses:

```json
{
  "setup": "scripts/setup",
  "check": "scripts/check-env"
}
```

`setup` prepares a fresh worktree, untracked local files included; `check` tests that the
variables, accesses and services the project needs are there and valid. Both run from the
root of the worktree, never prompt, print no secret, and exit non-zero with what is missing
and how to fix it. Whatever launches the runs, which is not part of this plugin, runs `check`
before starting the agent; `ship-github-issue` and `implement` do not run it. They run `setup` in the
worktrees they create, as the project's instructions say. The skill proves both commands in
a fresh worktree, adds the rule to the project's `AGENTS.md`, and commits nothing.

## Skills

| Skill                                                  | Use when                                                                |
| ------------------------------------------------------ | ----------------------------------------------------------------------- |
| [explore](skills/explore/SKILL.md)                     | The user invokes `/feature:explore`                                     |
| [grill](skills/grill/SKILL.md)                         | The user invokes `/feature:grill`                                       |
| [init-ship](skills/init-ship/SKILL.md)                 | The user invokes `/feature:init-ship`                                   |
| [ship-github-issue](skills/ship-github-issue/SKILL.md) | The user invokes `/feature:ship-github-issue <issue> [--base <branch>]` |
| [implement](skills/implement/SKILL.md)                 | The user invokes `/feature:implement <tickets>`                         |
| [linear-add](skills/linear-add/SKILL.md)               | The user invokes `/feature:linear-add <idea>`                           |
| [linear-work](skills/linear-work/SKILL.md)             | The user invokes `/feature:linear-work [item]`                          |
| [plan](skills/plan/SKILL.md)                           | The user invokes `/feature:plan <idea>`                                 |
| [to-spec](skills/to-spec/SKILL.md)                     | The user invokes `/feature:to-spec`                                     |
| [to-tickets](skills/to-tickets/SKILL.md)               | The user invokes `/feature:to-tickets`                                  |

`explore` reads the repo, labels current choices as choices, and proposes at least one
option that leaves a prior choice. It does not edit files. It does not run on its own.
It is not part of `/feature:plan`.

`grill`, `to-spec` and `to-tickets` turn an idea into a feature spec and self-contained
tickets, one confirmed step at a time, and know nothing of any development system.
`/feature:plan` chains them. Every skill here runs only when typed.

`implement` builds tickets from any source into a verified feature branch, one commit per
ticket; it pushes nothing and updates no tracker. With several tickets it delegates the code
to sub-agents, reviews each diff and runs the ticket's tests before merging it. It chooses
neither the model nor the effort of a sub-agent. The whole suite runs before the first
ticket, to know what already fails, and again at the end, then a fresh agent reviews the
assembled feature, the defects of its code included. Each review, of the plan or of the
feature, is one full pass and at most one on the corrections, and only a defect that would
make the build wrong blocks. Tests that call a model run once, after the last correction, on
the session's model, with one more run of the failed cases. It never weakens or skips a test
to get it to pass. Its result lists every acceptance criterion with its state (`verified`,
`deviation` or `unmet`) and its evidence. Its worktrees outlast the session. Run again, it resumes the earlier
work.

On GitHub, `ship-github-issue` adds what surrounds the build. It creates the feature's worktree before it
reads the code, so the branch and uncommitted work of the checkout it is typed in do not
matter. It assigns the issues, pushes the feature
branch after each ticket, keeps one comment saying where to resume, ticks the verified
acceptance criteria in one edit before the pull request opens and reports the others with
their state, moves the project status when there is one, comments otherwise only for
its plan, its review sheet, a blocker or a deviation, and stops after two CI fixes that
leave a check red. It treats as specification only what owners, members and collaborators of
the repository wrote.

While it runs, `ship-github-issue` writes telemetry markers, short `[telemetry …]` lines: one in its
replies when a step starts and when the run ends, and one at the top of each brief and
follow-up sent to a sub-agent. A telemetry service can read them to measure the run.

Shared rules and reviews are in [feature-planning/](feature-planning/):
[CONVENTIONS.md](feature-planning/CONVENTIONS.md), [REVIEW.md](feature-planning/REVIEW.md), [slicing.md](feature-planning/slicing.md). How the
skills are layered, and what a change must respect, is in
[ARCHITECTURE.md](ARCHITECTURE.md).
