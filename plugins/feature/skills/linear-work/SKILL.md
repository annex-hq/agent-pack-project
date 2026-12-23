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
[CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) now. The board is the Linear project;
the repository the first file finds holds the code and receives the issue. State both; do not
ask for them.

The analysis and the spec are written to run when a person asks for them, so each is run by
reading its file and following it, not by calling it by name. Those files publish nothing:
saving, statuses and the next step are this file's.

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

Read [to-spec](../to-spec/SKILL.md) and follow it, from the analysis record. The agreement it
asks for on the draft is also the approval to save it: when you show the draft, say that
approving it saves it on the item **and opens the GitHub issue**, and that the person can ask
to keep it in Linear only. With the draft, show any item of the project that overlaps it.

The item is the feature: complete it and create no second one, as the
[issue handoff contract](../../contracts/issue-handoff.md) asks for a feature brief. Keep its
title, project, priority and blocking links. Write the approved spec under the
existing description, from its `## Problem` heading.

Then set the item to `Specified`. If the person asked to keep it in Linear, go to § 5.
Otherwise carry on with § 4.

## 4. Open the GitHub issue

1. A blocking item that is neither `In Progress` nor `Done` has no issue to depend on: keep
   this item at `Specified`, say which item to send first, and go to § 5.
2. Search the repository for an issue that ends with this item's link. If there is one, use
   it, create none, and do what is missing from steps 4 to 6.
3. Create the issue: title = the item's title without its order prefix; body = the spec
   exactly as approved, then the `## Reference images` section of the contract when the spec
   names images the result is judged against (mockups, samples), then the item's link as last
   line.
4. Add a blocked-by link to each of these issues that is still open, and say which ones:
   - the GitHub issue of each blocking item;
   - each number of the item's `Builds on` line;
   - the issue of any other item of the project whose spec changes the same shared artifact
     (a reference document, a shared component, the schema), as the contract's Order asks.
     Leave out one that already waits for this issue.
5. With a `## Reference images` section, ask the person to attach each image under its line
   on the web page of the issue. Give its link and the list of names, and say that the issue
   must not be built before that. When they say it is done, read the body again: each line is
   followed by an image whose address starts with `https://github.com/user-attachments/`.
   Name the missing ones and ask again. If the person stops here, leave the item at `Specified`: the next run finds the issue
   (step 2) and resumes at this step.
6. Read the issue back. Link it on the item and set the item to `In Progress`.

From then on the GitHub issue is the reference: a later change to the need is made there.

## 5. End

End as the Linear file says. Next: the `linear-work` skill, with the identifier of the item
you would propose in § 1, the current one left aside, or nothing to run when no item is left.
