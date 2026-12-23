# agent-pack-project

A marketplace of [Claude Code](https://code.claude.com) and [Cursor](https://cursor.com)
plugins for software projects: take a feature to a pull request, keep the documentation
current, hand work over between sessions and report on a project.

Every plugin ships as a single source shared by both tools — see
[HOWTO.md](HOWTO.md) for how that works and how to add to it.

## Plugins

| Plugin                           | Purpose                                                                                                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [feature](plugins/feature)       | Take a feature from options to a pull request: explore, grill, spec, tickets, Linear tracking, ship-github-issue, implement, review-ticket, review-feature, project setup |
| [checkpoint](plugins/checkpoint) | Save in-progress work to a handoff document and resume it in another session                                                                                              |
| [audit](plugins/audit)           | Read a project and report on it: a handover sheet with its content, its git state and what comes next                                                                     |
| [doc](plugins/doc)               | Scaffold and keep a project's documentation current, sized to the project                                                                                                 |
| [readme](plugins/readme)         | Audit, generate and maintain a project README                                                                                                                             |
| [project](plugins/project)       | Prepare a project before any code: brief, decisions, design and executable issues                                                                                         |

The design of an application, from its first mockups to the review of a pull request, goes
through `project` and `feature`: see [DESIGN-WORKFLOW.md](DESIGN-WORKFLOW.md).

## Install

### Claude Code

Register this repository as a marketplace, then enable the plugins you want:

```bash
claude plugin marketplace add annex-hq/agent-pack-project
claude plugin install feature@agent-pack-project
claude plugin install checkpoint@agent-pack-project
claude plugin install audit@agent-pack-project
claude plugin install doc@agent-pack-project
claude plugin install readme@agent-pack-project
claude plugin install project@agent-pack-project
```

To enable a plugin for every project on one machine, run the commands above once; they
write to `~/.claude/settings.json`. To enable a plugin for one project only — so anyone
who clones it gets the same tools — run the install with `--scope project` instead and
commit the `.claude/settings.json` it writes:

```bash
claude plugin marketplace add annex-hq/agent-pack-project --scope project
claude plugin install feature@agent-pack-project --scope project
claude plugin install checkpoint@agent-pack-project --scope project
claude plugin install audit@agent-pack-project --scope project
claude plugin install doc@agent-pack-project --scope project
claude plugin install readme@agent-pack-project --scope project
claude plugin install project@agent-pack-project --scope project
```

This repository is public: installing from it needs no collaborator access.

### Cursor

Each plugin ships a `.cursor-plugin/plugin.json` beside its Claude Code manifest. Add a
plugin from Cursor's plugin manager by pointing it at `plugins/<name>/`.

### agent-deck

```sh
npx @toolmesh/agent-deck add annex-hq/agent-pack-project@feature
```

## Repository layout and contributing

See [HOWTO.md](HOWTO.md) for structure, the full **create / change / remove / release**
workflow (including developing against a local clone), and the compatibility rules that
keep every plugin working on both Claude Code and Cursor. See [AGENTS.md](AGENTS.md) for
the rules an AI agent must follow when working in this repository.

## License

[MIT](LICENSE) © 2026 Julien La Vinh
