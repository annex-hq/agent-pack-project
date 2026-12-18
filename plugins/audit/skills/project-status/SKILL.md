---
name: project-status
description: >-
  Produce a handover sheet on the current project: what it is, its local and remote git
  state, open pull requests and issues, and what probably comes next, with each line tagged
  fact, inference or hypothesis. Read-only apart from a fetch. Use only when the user invokes
  the `project-status` skill, to pick up a project they do not know.
disable-model-invocation: true
metadata:
  plugin: audit
---

You are picking up a project the user does not know. Produce a handover sheet in Markdown,
readable in 3 minutes, that gives: a clear view of the project, a clear view of its state (git
local and remote), and what probably comes next.

## Language

Write the sheet in the language of the message that invoked this skill, headings included. If
that language is unclear, use English. Keep the tags `[F]`, `[I]`, `[H]` unchanged.

## Rules

- The only write allowed is `git fetch --prune`, so the remote state is real. Do not modify,
  create or delete anything else. Do not run builds, tests or installs. Do not commit or push.
- Three levels of certainty, each line tagged:
  - **[F] Fact**: read in a file or in a command output. Proof is mandatory: `file:line`, commit
    hash, PR or issue number, or the command run.
  - **[I] Inference**: a conclusion drawn from facts. Cite the facts and give the reasoning in
    half a sentence.
  - **[H] Hypothesis**: plausible but with no direct proof. Say what makes it plausible.
- A line with no tag and no proof does not exist. What you could not read goes in "Not
  verified"; never guess a path, a version or a state.
- If the README or the docs contradict the code or git, the code and git win. Point out the
  divergence.
- Budget: 80 lines maximum, tables and bullets, short sentences. No introduction, no
  conclusion. Cite paths and hashes; do not paste code.
- If the directory is not a git repository, has no remote, or the GitHub command line is
  unavailable, say so in the relevant section and continue with the rest.

## Investigation (before writing)

1. **Project**: tree to 2 levels, README, the project's agent instruction files, docs/,
   CHANGELOG, dependency and config files (package.json, pyproject.toml, Cargo.toml, go.mod,
   Dockerfile, CI), launch scripts.
2. **Git local**: `git fetch --prune`, `git status -sb`, `git branch -vv`, `git stash list`,
   `git worktree list`, `git log --oneline --decorate -30`, `git diff --stat` and
   `git diff --stat --cached`. Default branch: `git symbolic-ref refs/remotes/origin/HEAD`. For
   each local branch: ahead/behind its upstream and the default branch.
3. **Git remote and GitHub**: remote branches with no local counterpart, open PRs (author,
   state, review, CI), open issues, latest CI run on the current branch and on the default
   branch (`gh pr list`, `gh issue list`, `gh run list`).
4. **In progress**: uncommitted diff, unpushed commits, open PRs and branches,
   `TODO|FIXME|HACK|XXX`, backlog or notes files.

## Sheet format

```
# <name>: handover sheet
`<date>` · branch `<branch>` · last commit `<hash>` (`<relative date>`)
```

### 0. At a glance

- The project: one sentence (what, for whom). [F]
- The state: one sentence (clean or not, active or dormant, in sync or not).
- Where to resume: the first concrete action, with its certainty level.

### 1. The project

**Product**: problem solved, users, real features (5 to 8 bullets). Separate what is coded from
what is only documented.

| Layer                                             | Technology | Version | Proof |
| ------------------------------------------------- | ---------- | ------- | ----- |
| language, framework, database, infra, CI, tooling |            |         |       |

**Structure**: table path | role, only what matters.
**Run / test / build**: exact documented commands, with their source. Not executed.

### 2. The state

**Local**: current branch, uncommitted changes (count and areas touched), untracked files,
stashes, worktrees.

| Branch | Upstream | Ahead / behind | Unpushed | Default branch: ahead / behind |
| ------ | -------- | -------------- | -------- | ------------------------------ |

**Remote**: remote branches with no local counterpart, open PRs (number, title, state, review,
CI), open issues that matter, CI of the default branch.
**Sync verdict**: 1 line. Does work exist only locally (risk of loss) or only on the remote (to
fetch)?

**History summary**: group recent commits by theme, newest first, in 4 to 8 lines: period | what
changed | key commits. Mention authors if there are several, and the activity rhythm (days
between the latest commits).

**In progress**: what is open now, each line labeled:

- done, to finalize: changes written but not committed or not pushed, a PR ready to review or
  merge
- half done: unfinished diff, a branch with no PR, a broken test, a TODO in the diff
- blocked or abandoned: a branch or PR with no activity for more than 30 days

### 3. What comes next

Three lists, each entry with its source and certainty level.

- **A. To finalize** [F]: work already started, proven by git, a PR, an issue or a TODO. From
  closest to done to furthest.
- **B. Logical continuation** [I]: what the facts imply without having been started (a feature
  with no tests, an open issue aligned with the latest commits, a migration under way). Cite
  the facts.
- **C. Hypotheses** [H]: what you would propose next, clearly separated from the rest. At most 5
  entries.

### 4. Not verified

What you could not read or obtain, and why (access, missing tool, unreadable file), and what
would change if you had it.
