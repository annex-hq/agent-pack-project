# Features on Linear

Shared by `linear-add` and `linear-work`. Each feature is one item of a Linear project; once
specified, it becomes a GitHub issue. Nothing is prepared in the repository and no file is
written there.

## What typing either command approves

On the Linear project at hand: creating the item asked for, writing and rewriting the
analysis comment, changing item statuses as this file and the skill say, linking a GitHub
issue to its item, and adding the two lines below to the project description. Publishing a
spec still needs the person's approval of its exact content. Nothing else is approved.

## Writing on Linear and GitHub

- Show any overlapping item or issue before creating one.
- Never close, retitle or rewrite an item or issue the person did not ask you to change.
- Apply a label only if it exists; if it does not, ask before creating it.
- Report what was written and what was not. Never claim a write that did not happen.

## Access

Reach Linear with a connected connector and GitHub with the `gh` CLI. If either is missing
or not authorised, say which, how to fix it, and stop before writing anything.

## Finding the Linear project and the repository

The Linear project is, in order: the one whose link the person gave; the one of the item
they gave; the one whose description has a `Repository:` line naming the git remote of the
current directory. If none or several match, ask for its link.

The GitHub repository is the `Repository:` line of the project description, else the git
remote of the current directory. If the two differ, say so and ask which one is right.

The project description keeps what the next run needs, one line each. Add a missing line;
never rewrite the rest of the description.

```
Repository: https://github.com/<owner>/<repo>
Production: <how to check that a merged change is in production>
```

## Statuses

| Status        | Meaning                        | Linear category |
| ------------- | ------------------------------ | --------------- |
| `Backlog`     | idea recorded                  | Backlog         |
| `Grilled`     | need analysed                  | Unstarted       |
| `Specified`   | spec approved, no GitHub issue | Unstarted       |
| `In Progress` | GitHub issue opened            | Started         |
| `Done`        | in production                  | Completed       |

Read the statuses of the team before the first write. If one is missing, the connector
cannot create it: name each missing status with its category, tell the person to add it in
the team's settings, and stop.

## Bringing `Done` up to date

At the start of each command, for every `In Progress` item of the project that links a
GitHub issue: if the issue is closed by a merged pull request and that change is in
production, set the item to `Done`.

How production is checked is the `Production:` line. Without it, and only when there is a
closed issue to check, infer it from the project's documentation, have the person confirm it
in one line, and add the line. What cannot be checked stays `In Progress`, and you say so.

## Ending a command

Close with a short block, in the conversation's language: what was saved, with its links;
the status of the item; what to run next, with its argument.
