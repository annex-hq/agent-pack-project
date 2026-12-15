---
name: init-ship
description: >-
  Prepare a project for unattended runs: write agent-setup.json and the two commands it
  names, one preparing a fresh worktree and one checking the environment, and prove them.
  Use only when the user explicitly invokes the `init-ship` skill.
disable-model-invocation: true
metadata:
  plugin: feature
---

# Init ship

An unattended run has nobody to ask. Declare how a fresh worktree of the current project is
prepared and what the project needs before a run starts, as commands that run without a
model. Whatever launches the run executes `check` in the main clone before starting the
agent, and does not launch a project without the file. `setup` runs in every new worktree,
by whoever creates it. Manual sessions use the same commands.

Running this skill authorizes writing the file, its commands, the project's instructions and
the documentation they change, and creating then removing a throwaway worktree. It does not
authorize committing or pushing.

## What to write

`agent-setup.json`, at the root of the project, versioned:

```json
{
  "setup": "scripts/setup",
  "check": "scripts/check-env"
}
```

Each value is a command, and both are always present. The paths are examples: the project's
own layout, language and task runner win. An existing command that already meets the
contract is the value itself. A script that is new is committed executable.

Both commands:

- run from the root of the worktree, in the main clone as in any other worktree;
- never prompt: use non-interactive options, and detect a missing sign-in instead of opening
  one;
- exit 0 when ready; otherwise exit non-zero and say what is missing and how to fix it. The
  person receives that message and nothing else, so it stands on its own;
- hold and print no secret value: they name a variable or a file, never its content, and
  discard any tool output that would echo one.

If the file already exists, check it and its commands against this skill and the project as
it is now, and change only what is wrong or missing.

## 1. Find the facts

Read them from the repository before writing anything:

- the CI configuration: install steps, tool versions, variables, secrets, services;
- the development documentation and the project's instructions for agents;
- the variables the code reads, in the application, the tests, the build and the scripts;
- the existing scripts, task runners and container or environment definitions;
- the ignored files of the main clone: tell the local configuration a worktree needs from
  dependencies, build output and caches. Read variable names there, not values;
- the external services the code, the tests or the build reach.

Reuse what exists: call the project's install or bootstrap command instead of copying its
steps.

## 2. Ask what the repository cannot answer

Typically: whether a variable or a service is required or optional, where a person gets a
credential, whether a check may call a paid or rate-limited service. Ask all of it at once,
numbered, each with your recommended answer. Facts are never asked.

## 3. Write the commands

**`setup` makes a fresh worktree ready to work in.**

- A fresh worktree lacks the untracked local files: copy them from the main clone, the
  parent of the directory `git rev-parse --git-common-dir` returns (it may be relative).
  Never overwrite a file the worktree already has. When the main clone lacks a needed one,
  fail and say how to create it there.
- Then install dependencies and produce what the tests and the build need first.
- It can be run again without harm, and leaves tracked files unchanged.
- Worktrees can be prepared side by side: it does not reset or migrate anything they share.
- What it exports dies with it: whatever must last is written to a file in the worktree.
- It never calls `check`, which runs once per piece of work: it reports itself what its own
  steps lack.

**`check` tests what the project permanently needs, and changes nothing.**

- Required tools and their versions.
- Variables: present, and valid in form, loaded the way the project loads them.
- Accesses and external services: the credential accepted and the service answering, through
  the cheapest read-only request, with a time limit.
- Report every problem found in one run.

Leave out what only one feature needs, the test suite, and what the tools driving a run
check for themselves.

## 4. Prove it

Uncommitted files are not in a new worktree: create a detached throwaway worktree outside
the repository, then copy into it what you wrote or changed.

1. From its root, run `setup` then `check`, with no input to read. Both exit 0.
2. Run `setup` again: it exits 0, and the status of tracked files is what it was before the
   first run.
3. Take something away in this worktree only (a variable, a copied file, a wrong value for a
   credential) and run `check`: it exits non-zero, and its message names the problem and the
   fix. Do this for each kind of thing it tests. Never touch the main clone's files.
4. Read all the output: no secret value appears.
5. Remove the worktree.

Fix what fails and run it again. When `check` fails because this machine really lacks
something, that message is the result: give it to the person, and say what stays unproved.

## 5. State the rule in the project

Add a short rule to the project's `AGENTS.md`, or the instruction file it uses instead,
creating `AGENTS.md` when there is none. In the project's language, saying:

```markdown
## Worktree setup

`agent-setup.json` names the commands that prepare a worktree (`setup`) and check what the
project needs (`check`). Run `setup` in every new worktree, manual sessions included. Run
`check` once before starting a piece of work, not in the worktrees created while doing it. A
change that adds a variable, an access or an install step updates these commands in the same
change.
```

Where the development documentation lists the same steps, point it to the commands instead.

## 6. Result

Keep it short: the files written, what each command covers, the runs of § 4 with their real
exit codes, what stays unproved, and what the person has to do. A run only finds these files
once they are committed on the branch its worktree starts from.
