# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- The plugin README names each skill without a host-specific slash command.
- The preparation documents live in a document place and each feature is one item on a feature board, both named by the user (a tracker project such as Linear works for both), instead of a directory of files next to the code repository.
- `project-backlog` creates one feature item per feature on the feature board, carrying its brief, instead of one brief file.
- `project-design` embeds images in its design documents.
- The issue handoff contract hands a feature over as a board item that the need analysis completes.
- The issue handoff contract asks that an acceptance criterion state a result, not the way of working, and forbid nothing the repository's rules require.

## [0.1.1] - 2026-12-16

### Changed

- `project-decisions` records the critical paths and their level of proof in the test strategy; catalogue ticket T7 requires a passing test for each.
- `project-framing`, `project-decisions` and the foundation catalogue no longer require a `docs/` directory: they refer to the project's documentation wherever it lives.

## [0.1.0] - 2026-12-15

Initial release.

### Added

- `project-framing` skill: write the brief of a new project or an evolution.
- `project-decisions` skill: record the structuring decisions and verify hypotheses with spikes.
- `project-design` skill: define identity, tokens, base components and key journeys.
- `project-backlog` skill: write the roadmap, create the issues of the current increment from a
  catalogue of foundation tickets, and write one brief file per feature.
- The issue handoff contract, shared with the plugin that builds the issues.
