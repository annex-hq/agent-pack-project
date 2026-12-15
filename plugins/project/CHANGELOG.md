# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- `decisions` records the critical paths and their level of proof in the test strategy; catalogue ticket T7 requires a passing test for each.
- `framing`, `decisions` and the foundation catalogue no longer require a `docs/` directory: they refer to the project's documentation wherever it lives.

## [0.1.0] - 2026-12-15

Initial release.

### Added

- `framing` skill: write the brief of a new project or an evolution.
- `decisions` skill: record the structuring decisions and verify hypotheses with spikes.
- `design` skill: define identity, tokens, base components and key journeys.
- `backlog` skill: write the roadmap, create the issues of the current increment from a
  catalogue of foundation tickets, and write one brief file per feature.
- The issue handoff contract, shared with the plugin that builds the issues.
