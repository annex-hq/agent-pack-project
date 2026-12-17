# Feature planning conventions

Shared by the planning skills of this plugin (`grill`, `to-spec`, `to-tickets`).
Read this once; each `SKILL.md` links back here instead of repeating it.

## The chain

| Skill        | Decides? | Result                                       |
| ------------ | -------- | -------------------------------------------- |
| `grill`      | Yes      | A shared, complete understanding of the need |
| `to-spec`    | No       | A rich feature spec                          |
| `to-tickets` | No       | Self-contained, dependency-linked tickets    |

Only `grill` makes decisions on the need. The others record and slice what was decided: if
they need a decision nobody made, they stop and ask for it rather than inventing one.

Each result stays in the conversation. These skills publish nothing, update no external
system and start no next step: what is done with a result belongs to whoever asked for it, a
person or a skill that follows these files.

Skip a step that buys nothing: a need small enough for one ticket can go from `grill`
straight to `to-tickets`.

## Reviews

Quality is checked by three reviews (plan, ticket, feature), defined once in
[REVIEW.md](REVIEW.md) as yes/no checklists that a person or an agent runs unchanged. The
plugin runs the plan review itself and prepares what the ticket and feature reviews need:
tickets whose criteria are checkable by a test that can fail, each test case named, and a
review sheet (rule/scenario → ticket → check). When you add a check, add it
to REVIEW.md, phrased as a question with its evidence.

## Nothing is written to the repository or to disk

The planning skills prepare work; they never do it. They create no file anywhere — not in the
repository, not in the documentation, not in `.git/`, not as a scratch copy. The conversation
holds their results and their working state.

Consequences:

- `grill` keeps a visible running list of settled decisions after each round, so the
  conversation itself is the record.
- `grill`, `to-spec` and `to-tickets` are meant to run in **one conversation**. If it was
  lost, restart from a copy saved outside it; with none, redo the work rather than rebuild it
  from memory.

## Reading the project

Before asking or drafting, read what the project already settled — read-only:

- `README.md`, `AGENTS.md` or the project's instruction file — stack, commands, conventions.
- Whatever documentation exists (architecture notes, decision records, glossary).
- The code of the area the need touches.

Never block on a missing document and never create one. Treat a document marked stale as a
hint to verify against the code.

**Facts are your job, not the user's.** Anything the docs or code can answer — how something
works today, what a module is called — is looked up, never asked.

A sub-agent that helps with any of this is started without choosing its model or its effort.

### Vocabulary

Write every artifact in the words the project's docs and code already use for domain
concepts. When the user uses another word for an existing concept, say so and use the
project's. When a concept has no name yet, `grill` settles one.

### Decision records

If anything produced contradicts an accepted decision record (ADR), say so explicitly
rather than overriding it silently: _Contradicts ADR-0007 — reopening it because …_

## Documentation updates are drafted, not written

A need may call for a lasting documentation change: a decision record, a business rule.
These skills **draft** them; they never write them. The draft travels in the spec and lands
in the one ticket that makes it true, to be written in the same change as the code.

Propose a decision record only when all three hold: hard to reverse; surprising without
context; a real trade-off with genuine alternatives. Most needs produce none. Leave its
number as `ADR-NNNN` for the implementer, and match the project's own record format.

## Writing rules

- **Language**: that of the project's existing documentation; if none, the conversation's.
- **Never invent.** Every statement traces to the conversation, the docs or the code. A gap
  goes into an "Open questions" list, visibly. Precise answers stay precise: a number, an
  ordering or an explicit "must not" is copied as-is.
- **Paths.** The spec uses none: they go stale before work starts, so it names modules,
  interfaces and behaviours. **Tickets may use them**, because the agent that builds a
  ticket sees only the repository: a path that saves it a search is welcome. Keep to the
  few that matter (where to change, which test to extend); no line numbers; no code except
  a short snippet that encodes a decision better than prose.
- **Behaviour, not procedure** in the spec: what the system must do, not which function to edit.
