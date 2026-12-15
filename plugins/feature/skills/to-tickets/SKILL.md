---
name: to-tickets
description: >-
  Break a feature spec (or the current conversation) into vertical-slice, self-contained
  tickets that each leave the project green on their own, publish them to the ticket
  tracker with their blocking links. Use after to-spec, or on a plan already settled.
disable-model-invocation: true
metadata:
  plugin: feature
---

# To tickets

Conventions: [../../CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) — read it first (the three
places, nothing written to disk, publishing and writing rules). This skill is independent of
any downstream system: it publishes tickets and their blocking links and applies no label.

One job: cut decided work into tickets a coding agent can pick up and finish alone, each
declaring the tickets that **block** it. Like `to-spec`, this skill decides nothing: if
slicing needs a decision nobody made, stop and send the user back to `grill`.

## Step 1 — Gather the source

In order of preference: the spec from this conversation; a feature the user points at (read
its body and comments from the board); the **Settled so far** of `grill`; the conversation.
Confirm the tracker, the board and the code location (see Conventions).

## Step 2 — Slice

Read [slicing.md](../../feature-planning/slicing.md) and follow its sections in order:
**Explore the code**, **Draft vertical slices** and **Write each body as the agent's whole
world**. The ticket bodies follow its **Ticket template**.

## Step 3 — Review with the user

Present the breakdown as a numbered list in dependency order:

```
1. <Title> — blocked by: none — priority: <value, or "none"> — checkable: <what shows it works> — tests: <n cases, or "none — reason">
2. <Title> — blocked by: 1 — priority: none — checkable: … — tests: …
```

Then ask: is the granularity right? Is every blocking edge real? Does every required
build order appear as a block rather than a priority? Should any ticket be merged or split? Iterate until the user approves the list. Nothing is published before that.

## Step 4 — Validate before publishing

Run **Validate the tickets** and build **The review sheet**, both in
[slicing.md](../../feature-planning/slicing.md).

Run the **plan review** of [REVIEW.md](../../feature-planning/REVIEW.md) over the drafts, answering every item
`pass` / `fail` / `n/a` with its evidence, and show it with the matrix. The user is the
reviewer of this review: they confirm or overrule each `fail`. Nothing moves on while an item
is `fail`.

## Step 5 — Publish the tickets

With the user's explicit approval of the exact content, create the tickets in dependency
order, blockers first, so each can reference real numbers:

- **Same system as the feature, native links available**: create each as a child of the
  feature with its blockers, with the tool at hand. **Apply no label.**
- **Feature on another system**: create the tickets in the tracker and, as the last line of
  each body, the feature's URL as a plain reference.
- Do not close or edit the feature or any existing item (the review sheet below is a new
  comment, not an edit).

- With the user's approval of its exact text, post the **review sheet** (the matrix, with
  the published ticket numbers, then the checks of the ticket and feature reviews that the matrix feeds) as
  **one comment on the feature**. The final reviewer reads it there. It is a comment, not
  an instruction: it changes nothing about the work.

Report each ticket's number, title and blockers, the tickets with no blocker (the frontier),
and which ticket carries each documentation update. Then stop and ask for the validation of
the list as it now stands on the tracker.

## Step 6 — Hand over

This skill ends here: the tickets stand on the tracker with their blocking links, and nothing
tells any system to start. Report the frontier, then say which command to type next, in this
same conversation (Handing over to the next step, in the conventions):

- the tickets are built in an agent session → the command the conventions give for their
  tracker;
- anything else → say that no skill covers it, and leave the tickets as they are.
