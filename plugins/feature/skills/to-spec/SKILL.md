---
name: to-spec
description: >-
  Synthesize what was decided (the grill conversation, or a pasted or linked source) into a
  rich, complete feature spec, in the conversation — no new interview, only what was already
  decided. It publishes nothing. Use after grill, to get the need written as one document.
disable-model-invocation: true
metadata:
  plugin: feature
---

# To spec

Conventions: [../../CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) — read it first (what each skill
produces, nothing written to disk, writing rules).

One job: turn what was decided into the complete document a fresh reader builds from, the
**spec** of a feature. **Do not interview the user.** The spec records
decisions; it is not where new ones are made. If it states something nobody decided, that
is a defect.

## Step 1 — Load the source

In order of preference: the **Settled so far** of `grill` in this conversation; a feature,
issue or document the user points at (read its body and comments; a feature handed over to
be analysed carries an extract of the project's brief, which is part of the source); the
conversation itself.

If the understanding is not agreed, or an open question blocks a decision the spec needs,
**stop**: list the blocking questions and recommend finishing `grill`. Do not fill the gap.

## Step 2 — Ground it in the project

Read the architecture notes, decision records in the area, and the code the need touches
(read-only). The spec uses the project's vocabulary and module names and respects accepted
ADRs — or names the one it reopens.

## Step 3 — Agree the test boundaries

The one question this skill asks before drafting. A **seam** is the boundary at which the
feature's behaviour is tested from outside (a public API, a command, a module interface, a
UI route). Prefer existing seams to new ones and the highest one that can observe the
behaviour; the ideal count is one. Present them as a short list — seam, what it observes,
existing or new — and wait for confirmation or correction. Tickets will hold their
outcomes to these seams, so this is where a wrong one is cheapest to catch.

## Step 4 — Draft

Fill the template below, **rich and complete**: this is the single place the full reasoning
lives. Carry business rules and scenarios with their identifiers (`R1`, `S2`) and wording
intact; do not soften a precise rule into prose. The acceptance scenarios are also the
feature tests' scenarios: carry them verbatim, and write under them what `grill` settled
about their proof (all of them, those that cannot be proved from outside, or the skip with
its reason); if `grill` settled none of it, ask the user to go back to it rather than
decide. Include documentation-update drafts in full, none of them describing the feature
tests: the tests are their documentation. Use **no file paths** (see Conventions). For a purely technical change (refactor,
module boundary), replace User stories with "Technical change — no user-facing stories" and
put the weight on Implementation and Testing decisions.

## Step 5 — Hand back

Show the full draft under its title — a real title, not a placeholder — and correct it until
the person agrees. The skill ends there: it publishes nothing, creates and updates no item,
and names no next step. What is done with the spec belongs to whoever asked for it.

The spec is a snapshot of what was known today. Lasting truths discovered during
implementation belong in a decision record or the project's docs, not in an edited spec.

## Spec template

```markdown
## Problem

<From the user's perspective.>

## Solution

<What will be true for the user when this ships — from their perspective.>

## User stories

1. As a <actor>, I want <capability>, so that <benefit>.
2. …

<Extensive: cover every actor and every scenario.>

## Business rules

- **R1** — <precise rule, with its numbers and limits>

## Acceptance scenarios

- **S1 — <name>** (R1): Given …, when …, then ….

**Feature tests**: <"All scenarios above", or "All but S3 (<why it cannot be proved from
outside>)", or "Skipped — <reason>", as settled in `grill`. The scenarios are proved once by
tests on the assembled feature, at the level each names.>

## Implementation decisions

- <Modules built or changed, and their interface changes>
- <Data / schema changes>
- <API or event contracts>
- <Technical decisions taken, with their reason>

## Testing decisions

- **Seams**: <agreed seams, and what each observes>
- Test external behaviour at those seams, not implementation details.
- **Prior art**: <existing tests of the same kind to follow>

## Constraints

- <ADR or document> — <what it imposes here>
- **Cross-cutting**: <migration, security and permissions, performance or limits,
  dependencies, backward compatibility, and each project standard `grill` settled
  (accessibility, design…) — each with its decision, or "not concerned">.
  Tickets turn these into outcomes and reviewers check them, so none is left implicit.

## Documentation updates

<Each draft in full, for implementation to write — nothing is written yet. "None" if none.>

## Out of scope

- <Every refusal, plus anything adjacent a builder might gold-plate>

## Open questions

- <Only questions the user explicitly deferred; never one this spec silently answers>
```
