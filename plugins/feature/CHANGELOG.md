# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.3.0] - 2026-12-23

### Added

- `review-ticket` and `review-feature` run those lists of REVIEW.md as a fresh reviewer
  that changes no code. `implement` no longer runs them. `ship-github-issue` follows
  `implement` then `review-feature`, then the tests that call a model.
- `linear-add` records an idea in the backlog of a Linear project.
- `linear-work` takes a Linear feature from its need analysis to its spec and its GitHub issue,
  saving results and statuses in Linear, and resumes where the item stands.
- The feature review checks that each project standard the spec names (accessibility, design…) holds on the assembled feature, the way the project's documentation says. A standard not met blocks.
- `linear-work` blocks the issue it opens on the foundation issues of the item's `Builds on` line and on the open issues that change the same shared artifact. It asks for the reference images the spec names and checks that they are attached.
- `ship-github-issue` downloads the images attached to the issue, looks at them and passes them on to the tickets and the sub-agents. An image that is named and missing is a gap.

### Changed

- `implement` stops after the verified branch and the criterion list. It does not start a
  reviewer and does not run tests that call a model; `ship-github-issue` runs those after
  the feature review.
- The README names skills without a host-specific slash command; it still says how Claude Code and Cursor each type them.
- `grill`, `to-spec` and `to-tickets` publish nothing and name no tool: their result stays in the conversation. `linear-work` saves the spec itself.
- `to-tickets` adds the feature-test ticket.
- The plan review is run on the drafted tickets, before they are published.
- The feature reviewer reads the result of the full check run instead of running the suite again. `implement` runs the checks again after a fix, and a ticket's tests at merge only if its code changed since their last run.
- The issue handoff contract hands a feature over as a board item, with a `Builds on` line, and defines the `Reference images` section.

### Removed

- The `plan` skill: `grill`, `to-spec` and `to-tickets` are run one by one.

### Fixed

- A ticket criterion states a result, not the way of working, and no prohibition stands in the way of the project's rules. The feature-test ticket allows the documentation and generated files those rules require, so it is no longer reported as a deviation for them.
- The plan review fails, and blocks on, a criterion that only breaking a project rule can meet. The ticket review accepts the changes those rules require.
- The state comment of `ship-github-issue` has a fixed text that says what it is for, that nothing is expected from the reader, and where the committed tickets are.
- The feature-test ticket has a Tests section, as every ticket must: one case per scenario, the interfaces under test and where the tests go.
- The comment `ship-github-issue` posts when it stops on a decision no longer tells the reader to run the same command again. It holds the blocker, the question, the recommendation and what is expected from the reader.

## [0.2.0] - 2026-12-16

### Changed

- `grill` settles whether a need touches a critical path named by the project's documentation, and proves it at its level.
- The planning conventions no longer name a `docs/` directory: the project's documentation lives wherever the project keeps it.

### Added

- The issue handoff contract, shared with the plugin that prepares a project, linked from
  `ship-github-issue` and `ARCHITECTURE.md`.

## [0.1.0] - 2026-12-10

Initial release.

### Added

- `explore` and `grill` skills: weigh the options of a need and settle its open decisions.
- `to-spec` and `to-tickets` skills: turn a settled need into a spec and tickets.
- `plan`, `ship-github-issue` and `implement` skills: plan a feature, build it and open its pull request.
- `init-ship` skill: prepare a project for unattended runs.
