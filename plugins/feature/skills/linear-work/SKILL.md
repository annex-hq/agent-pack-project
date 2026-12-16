---
name: linear-work
description: >-
  Move a feature of a Linear project forward from where it stands: need analysis (grill),
  then spec, then GitHub issue, saving each result and status in Linear. Use only when the
  user invokes the `linear-work` skill.
argument-hint: "[item identifier or link, or link of the Linear project]"
disable-model-invocation: true
metadata:
  plugin: feature
---

# Work on a Linear feature

Read [LINEAR.md](../../linear/LINEAR.md) and
[CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) now. The three places are: feature
board = the Linear project, ticket tracker and code = the repository the first file finds.
State them; do not ask for them.

The analysis and the spec are written to run when a person asks for them, so each is run by
reading its file and following it, not by calling it by name. What this file says about
saving, statuses and the next step applies on top of theirs.

## 1. Pick the item

Find the project, check access and statuses, and bring `Done` up to date.

With an item given, take it. Otherwise propose one and wait for the answer: among the items
whose blocking items are all `In Progress` or `Done`, take a `Specified` one first, then
`Grilled`, then `Backlog`, each in the order of their titles or priority. Say what the command
will do with it, the GitHub issue included for a `Specified` one.

Read its description, comments, status and blocking links. Then take the first row that
matches:

| The item                                              | Go to                                     |
| ----------------------------------------------------- | ----------------------------------------- |
| `In Progress` or `Done`                               | say so, give the GitHub issue link, § 5   |
| `Specified`, or its description already holds a spec  | § 4                                       |
| `Grilled`                                             | § 3                                       |
| `Backlog`                                             | § 2                                       |

A spec is the part of the description from its `## Problem` heading to the end.

## 2. Analyse the need

Read [grill](../grill/SKILL.md) and follow it, with the item as the need.

One comment on the item holds the analysis. Find it first: if it starts with
`**Analysis in progress**`, resume from it. What it records is settled: do not ask it again,
and carry on its numbering.

- After each round, write the **Settled so far** block to that comment under
  `**Analysis in progress**`, creating the comment the first time and rewriting it after.
- Once the person confirms the final record, rewrite the comment with `**Analysis record**`
  and the whole record. Set the item to `Grilled`.

Then carry on with § 3, unless the person says to stop here.

## 3. Write the spec

Read [to-spec](../to-spec/SKILL.md) and follow it, from the analysis record. In addition:

- The item is the feature: update it, and create none. Its project, priority and blocking
  links are the ones it has; do not ask about them.
- Write the spec under the existing description, from its `## Problem` heading.
- A need that fits a single ticket still gets its spec.
- When you show the draft, say that approving it saves it on the item **and opens the GitHub
  issue**, and that the person can ask to keep it in Linear only.
- The closing line that sends the person to another skill does not apply.

Once it is published, set the item to `Specified`. If the person asked to keep it in Linear,
go to § 5. Otherwise carry on with § 4.

## 4. Open the GitHub issue

1. A blocking item that is neither `In Progress` nor `Done` has no issue to depend on: keep
   this item at `Specified`, say which item to send first, and go to § 5.
2. Search the repository for an issue that ends with this item's link. If there is one, use
   it and create none.
3. Create the issue: title = the item's title without its order prefix; body = the spec
   exactly as approved, then the item's link as last line. Add a blocked-by link to the open
   GitHub issue of each blocking item.
4. Read it back. Link it on the item and set the item to `In Progress`.

From then on the GitHub issue is the reference: a later change to the need is made there.
The body must meet the [issue handoff contract](../../contracts/issue-handoff.md); what it
asks and the spec does not settle is a gap to report, never one to fill.

## 5. End

End as the Linear file says. Next: the `linear-work` skill, with the identifier of the item
you would propose in § 1, the current one left aside, or nothing to run when no item is left.
