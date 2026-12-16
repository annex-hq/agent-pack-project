# doc

```
/plugin install doc --marketplace annex-hq/agent-pack-project
```

Scaffold and keep a project's documentation current, at a level of effort proportional to
its size — one `DOCUMENTATION.md` for a spike, a flat `docs/` for a normal project,
a `docs/` tree (context, architecture, design, decisions, operations) with numbered
ADRs for a big one.

## Skill

| Skill | Use when |
| --- | --- |
| [doc-sync](skills/doc-sync/SKILL.md) | Setting up docs, or checking them for drift |

## Tooling

[`scripts/docs_index.py`](scripts/docs_index.py) is a deterministic, stdlib-only Python
checker: it regenerates `docs/INDEX.md` and flags documentation that has fallen behind
the code it describes, with zero model calls. It also reports documents left at the root
of a project: `doc-sync` moves them under `docs/` when it holds no document yet, and
otherwise reports them. Run its test suite with
`python3 tests/docs_index_test.py`.
