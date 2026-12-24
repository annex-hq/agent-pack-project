# feature

```
/plugin install feature --marketplace annex-hq/agent-pack-project
```

Take one feature from its options to a pull request: settle the decisions, then publish the
tickets and build them. Install it in the project where the feature is built. It is
compatible with Claude Code and Cursor.

## Running a skill

On Claude Code a skill runs as `/feature:<skill>`; on Cursor it runs as `/<skill>`. The
examples below name the skill; type it the way your host expects.

## From a ticket to a pull request

1. Run `grill` and answer until the need is settled.
2. Run `to-spec` and put the spec in a GitHub issue. The final record of `grill` does as
   well.
3. Open a new session: the interview left in the context is read again at every request of
   the run.
4. Run `ship-github-issue` with the issue URL.
5. Review and merge the pull request.

`ship-github-issue` checks the access, the repository and the issue, drafts the tickets, has a fresh
agent review the plan, publishes them as sub-issues, builds them by following `implement`,
runs the feature review by following `review-feature`, and opens one pull request. It cuts a need into several tickets only for results delivered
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

1. `linear-add` with the idea records it in the `Backlog`.
2. `linear-work` with an optional item moves a feature forward from where it stands: the
   analysis of `grill` (`Grilled`), the spec of `to-spec` (`Specified`), then a GitHub issue
   holding that spec (`In Progress`). Without an item, it proposes the next one.

The analysis is saved on the item after each round, so the same command resumes it in a new
session. Approving the spec also opens the GitHub issue, unless you ask to keep it in Linear.
The issue is blocked by the foundation issues it builds on. When the spec names reference
images (mockups, for example), you attach them to the issue on GitHub and the command checks
that none is missing.
An item turns `Done` once its change is in production, checked at the next command. The
first time, give the Linear project's link; the project description then names the
repository. The team needs the statuses `Backlog`, `Grilled`, `Specified`, `In Progress` and
`Done`: the commands name the missing ones, which you add in Linear. It needs a Linear
connector and `gh`.

## Preparing a project for unattended runs

Run `init-ship` once in a project where issues are built with nobody watching. It writes
`agent-setup.json` at the root, naming two commands in whatever language the project uses:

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

## Flows

In the diagrams, 🧪 marks a step that runs or writes tests and 🔍 a review by an agent that
saw none of the work it reviews.

### With features tracked in Linear

Each arrow is a command you type, except the last one. The labels of the boxes are the
statuses of the Linear item.

```mermaid
flowchart TD
    idea([Idea]) -->|linear-add| backlog[Backlog]
    backlog -->|"linear-work: analysis"| grilled[Grilled]
    grilled -->|"linear-work: spec"| specified[Specified]
    specified -->|"linear-work: GitHub issue"| progress[In Progress]
    progress -->|ship-github-issue| pr([Pull request])
    pr -.->|"in production, seen by the next Linear command"| done[Done]
```

`linear-work` goes on from one step to the next in the same run; you can stop it after the
analysis, or keep the spec in Linear without opening the issue.

### Without Linear

You run each step. `grill`, `to-spec` and `to-tickets` write nothing anywhere: their result
stays in the conversation, and you put the spec in a GitHub issue yourself.

```mermaid
flowchart TD
    need([Need]) --> grill[grill]
    grill --> spec[to-spec]
    spec -->|"you put the spec in a GitHub issue"| issue[GitHub issue]
    grill -.->|"or the analysis record as it is"| issue
    issue --> ship[ship-github-issue]
    ship --> pr([Pull request])
    spec -.->|"without GitHub"| tickets[to-tickets]
    tickets --> impl[implement]
    impl --> rt[review-ticket]
    rt --> rf[review-feature]
    rf --> branch([Verified local branch])
```

### `linear-work`

It starts from the status of the item, so the same command resumes where the work stopped.

```mermaid
flowchart TD
    start["Pick the item, bring Done up to date"] --> status{"Status of the item"}
    status -->|Backlog| grill["Interview, following grill; record saved on the item after each round"]
    grill -->|"you confirm the record"| grilled["Grilled"]
    status -->|Grilled| draft
    grilled --> draft["Draft the spec, following to-spec"]
    draft -->|"you approve it"| specified["Saved on the item: Specified"]
    status -->|Specified| ready
    specified --> ready{"Open the issue now?"}
    ready -->|"kept in Linear, or blocked by another item"| stop([End, stays Specified])
    ready -->|yes| issue["Create or reuse the GitHub issue, with its blocking links"]
    issue --> images["Reference images attached, when the spec names some"]
    images --> progress["In Progress"]
    status -->|"In Progress or Done"| link([Give the issue link])
```

### `ship-github-issue`

No confirmation is asked. A stop puts the question in a comment on the issue, and the same
command resumes the run.

```mermaid
flowchart TD
    read["Check access, read the issue and the state left by an earlier run"] --> complete{"Every decision on the need made?"}
    complete -->|no| stop([Stop: question on the issue])
    complete -->|yes| cut{"Several tickets to draft?"}
    cut -->|yes| draft["🧪 Draft the tickets, each with its test cases"]
    draft --> ftt["🧪 Add the feature-test ticket, unless skipped"]
    ftt --> review["🔍 Plan review"]
    review --> publish["Publish plan, sub-issues and review sheet"]
    publish --> build
    cut -->|"single ticket, or sub-issues already there"| build["🧪 Build, following implement"]
    build --> featrev["🔍 Feature review, following review-feature"]
    featrev --> deliver["Push, tick the criteria, open the pull request"]
    deliver --> ci{"🧪 CI"}
    ci -->|green| done([End])
    ci -->|"still red after two fixes"| draftpr([Draft pull request, blocker reported])
```

The state comment and the statuses are kept up to date as the build goes.

### `implement`

```mermaid
flowchart TD
    read["Read the tickets, order them, resume earlier work"] --> base["🧪 Whole suite first: note what already fails"]
    base --> code["🧪 Code and test one ticket"]
    code --> diff{"Diff meets the criteria?"}
    diff -->|"no: send back once, then fix"| code
    diff -->|yes| merge["🧪 Commit, rebase, merge when its tests pass"]
    merge -->|"next ticket"| code
    merge --> ftt["🧪 Feature-test ticket, when there is one"]
    ftt --> verify["🧪 Tests, lint, type check, build"]
    verify --> result([Verdict per criterion, nothing pushed; caller runs review-ticket / review-feature])
```

A ticket that still fails is blocked, along with the tickets that depend on it. A fix made
after the verification runs those checks again. The ticket review and the feature review
are `review-ticket` and `review-feature`, not this one.

### `review-ticket` and `review-feature`

```mermaid
flowchart TD
    tlist["review-ticket: ticket list of REVIEW.md"] --> table["Every item: pass / fail / n/a"]
    flist["review-feature: feature list of REVIEW.md"] --> table
    table --> out([Table and blocking fails; no code change])
```

The caller fixes blocking fails, then runs the same skill again on those corrections when
the agent-review rules say to.

### The other skills

| Skill            | Takes                       | Leaves                                                       |
| ---------------- | --------------------------- | ------------------------------------------------------------ |
| `explore`        | One precise problem         | Two or three options, in the conversation                    |
| `grill`          | A fuzzy need                | An agreed analysis record, in the conversation               |
| `to-spec`        | What was decided            | A spec, in the conversation                                  |
| `to-tickets`     | A spec or a settled plan    | Reviewed tickets and their review sheet, in the conversation |
| `review-ticket`  | One ticket's commit         | The ticket list of REVIEW.md, no code change                 |
| `review-feature` | The finished feature branch | The feature list of REVIEW.md, no code change                |
| `linear-add`     | An idea                     | One item in the Linear backlog                               |
| `init-ship`      | A project, once             | `agent-setup.json` and its two commands, proved, uncommitted |

## Skills

| Skill                                                  | Use when                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------------ |
| [explore](skills/explore/SKILL.md)                     | The user invokes the `explore` skill                                           |
| [grill](skills/grill/SKILL.md)                         | The user invokes the `grill` skill                                             |
| [init-ship](skills/init-ship/SKILL.md)                 | The user invokes the `init-ship` skill                                         |
| [ship-github-issue](skills/ship-github-issue/SKILL.md) | The user invokes the `ship-github-issue` skill with an issue and optional base |
| [implement](skills/implement/SKILL.md)                 | The user invokes the `implement` skill with the tickets                        |
| [review-ticket](skills/review-ticket/SKILL.md)         | The user invokes the `review-ticket` skill for a ticket commit                 |
| [review-feature](skills/review-feature/SKILL.md)       | The user invokes the `review-feature` skill for the finished feature           |
| [linear-add](skills/linear-add/SKILL.md)               | The user invokes the `linear-add` skill with an idea                           |
| [linear-work](skills/linear-work/SKILL.md)             | The user invokes the `linear-work` skill with an optional item                 |
| [to-spec](skills/to-spec/SKILL.md)                     | The user invokes the `to-spec` skill                                           |
| [to-tickets](skills/to-tickets/SKILL.md)               | The user invokes the `to-tickets` skill                                        |

`explore` reads the repo, labels current choices as choices, and proposes at least one
option that leaves a prior choice. It does not edit files. It does not run on its own.

`grill`, `to-spec` and `to-tickets` turn an idea into a feature spec and self-contained
tickets. They work with any development system: each result stays in the conversation, and
they publish nothing. Every skill here runs only when typed.

`implement` builds tickets from any source into a verified feature branch, one commit per
ticket; it pushes nothing, updates no tracker, and does not run the ticket or feature
review. With several tickets it delegates the code to sub-agents, checks each diff against
the criteria and merges it once the ticket's tests pass. It chooses neither the model nor
the effort of a sub-agent. The whole suite runs before the first ticket, to know what
already fails, and again at the end. It never weakens or skips a test to get it to pass.
Its result lists every acceptance criterion with its state (`verified`, `deviation` or
`unmet`) and its evidence. Its worktrees outlast the session. Run again, it resumes the
earlier work.

`review-ticket` and `review-feature` are fresh readers that saw none of the coding. Each
answers every item of its list in [REVIEW.md](feature-planning/REVIEW.md), changes no code,
and returns the table. Each review is one full pass and at most one on the corrections, and
only a defect that would make the build wrong blocks. `ship-github-issue` runs
`review-feature` after `implement`, then the tests that call a model once, after the last
correction, on the session's model, with one more run of the failed cases. A person who
builds without `ship-github-issue` runs `review-ticket` per ticket, then `review-feature`.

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
