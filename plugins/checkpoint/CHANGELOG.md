# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- `handoff`, `resume` and the plugin README name each skill without a host-specific slash command.

## [0.1.1] - 2026-12-16

### Changed

- `handoff` gives a neutral example of a skill to re-invoke, instead of naming a skill of another plugin.

## [0.1.0] - 2026-12-10

Initial release.

### Added

- `handoff` skill: write the session's in-progress work to `.agent/handoffs/`.
- `resume` skill: load a handoff, or rebuild the state from git when none exists.
