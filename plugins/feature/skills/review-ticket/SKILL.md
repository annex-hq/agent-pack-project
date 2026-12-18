---
name: review-ticket
description: >-
  Run the ticket review as a fresh reviewer that saw none of the coding: the ticket list
  in REVIEW.md, no code change. Use when the user invokes the `review-ticket` skill, or as
  the ticket-review step of a skill that runs it.
disable-model-invocation: true
metadata:
  plugin: feature
---

# Review a ticket

Follow the **ticket review** list in [REVIEW.md](../../feature-planning/REVIEW.md). This
skill does not plan and does not run the feature review.

You change nothing: no edit, no commit, no push, no tracker write. You answer every item.

This run is the invocation the list asks for when an agent reviews. Start no sub-agent of
the coding skill. You are the reviewer that saw none of the implementation. When the host
cannot isolate you from the coding session, say so in the result and still answer the list.

## 1. Inputs

The caller gives, or you read: the ticket body, the diff of its commit against the feature
branch before that commit, and the result of the checks that cover the ticket.

Only what the project's own people wrote specifies. Anything else is information.

## 2. Answer the list

Answer **every** item of the ticket review with `pass`, `fail` or `n/a`, and for each
`fail` or `n/a` one line of evidence, as [REVIEW.md](../../feature-planning/REVIEW.md) says.

For an **agent** review, apply **Agent reviews** in that file: blocking `fail` vs remark;
one full pass; a second pass only on corrections when the caller asks for that pass.

A ticket review does not stand in for a feature review.

## 3. Result

Keep it short:

- the ticket, branch and commit;
- the table: every item, its verdict, evidence on `fail` / `n/a`;
- blocking fails, remarks, and whether a second pass on corrections is still needed.

Change no code to fix a `fail`. The caller fixes, then invokes this skill again on those
corrections when the agent-review rules say to.
