---
name: to-tickets
description: >-
  Break a feature spec (or the current conversation) into vertical-slice, self-contained
  tickets that each leave the project green on their own, with their blocking links, in the
  conversation. It publishes nothing. Use after to-spec, or on a plan already settled.
disable-model-invocation: true
metadata:
  plugin: feature
---

# To tickets

Conventions: [../../CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) — read it first (what each skill
produces, nothing written to disk, writing rules). This skill is independent of any
downstream system.

One job: cut decided work into tickets a coding agent can pick up and finish alone, each
declaring the tickets that **block** it. Like `to-spec`, this skill decides nothing: if
slicing needs a decision nobody made, stop and send the user back to `grill`.

## Step 1 — Gather the source

In order of preference: the spec from this conversation; a feature or document the user
points at (read its body and comments); the **Settled so far** of `grill`; the conversation.

## Step 2 — Slice

Read [slicing.md](../../feature-planning/slicing.md) and follow its sections in order:
**Explore the code**, **Draft vertical slices** and **Write each body as the agent's whole
world**. The ticket bodies follow its **Ticket template**.

With several tickets, unless the source's feature-test decision is a skip, add as last ticket
the [feature-test ticket](../../feature-planning/feature-test-ticket.md), blocked by every
other one.

## Step 3 — Review with the user

Present the breakdown as a numbered list in dependency order:

```
1. <Title> — blocked by: none — priority: <value, or "none"> — checkable: <what shows it works> — tests: <n cases, or "none — reason">
2. <Title> — blocked by: 1 — priority: none — checkable: … — tests: …
```

Then ask: is the granularity right? Is every blocking edge real? Does every required
build order appear as a block rather than a priority? Should any ticket be merged or split? Iterate until the user approves the list.

## Step 4 — Validate

Run **Validate the tickets** and build **The review sheet**, both in
[slicing.md](../../feature-planning/slicing.md).

Run the **plan review** of [REVIEW.md](../../feature-planning/REVIEW.md) over the drafts, answering every item
`pass` / `fail` / `n/a` with its evidence, and show it with the matrix. The user is the
reviewer of this review: they confirm or overrule each `fail`. Nothing moves on while an item
is `fail`.

## Step 5 — Hand back

Show the approved tickets in dependency order, each with its title, full body, blockers and
priority if any, then the review sheet. Report the tickets with no blocker (the frontier) and
which ticket carries each documentation update.

The skill ends there: it publishes nothing, creates no ticket and names no next step. What is
done with the tickets belongs to whoever asked for them.
