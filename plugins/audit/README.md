# audit

```
/plugin install audit --marketplace annex-hq/agent-pack-project
```

Read a project you do not know and report on it. Nothing is changed in the project.

## Skills

| Skill                                            | Use when                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------- |
| [project-status](skills/project-status/SKILL.md) | The user invokes `/audit:project-status`                            |

`project-status` writes a handover sheet readable in three minutes: what the project is, its
git and GitHub state, and what probably comes next. Every line is tagged fact, inference or
hypothesis, and a fact carries its proof. The only write is `git fetch --prune`. It does not
run on its own.
