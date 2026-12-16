# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.3] - 2026-12-16

### Changed

- `doc-sync` hands the README to a skill dedicated to it, found by what it does and not by its name.

## [0.1.2] - 2026-12-16

### Added

- `docs_index.py --check` warns about a document left at the root when `docs/` already
  holds documents; `doc-sync` reports it without moving it.

## [0.1.1] - 2026-12-16

### Fixed

- `docs_index.py --check` reports a project with neither `docs/` nor `DOCUMENTATION.md` as
  undecided instead of failing on an empty `docs/`, and warns about each document left at
  the root that belongs under `docs/`.
- `doc-sync` moves those documents under `docs/` and updates the links that cite them.

## [0.1.0] - 2026-12-10

Initial release.

### Added

- `doc-sync` skill: scaffold, fill and check a project's documentation, sized to the project.
- `docs_index.py`: stdlib-only checker that indexes `docs/` and flags stale documents.
