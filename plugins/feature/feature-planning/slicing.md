# Slicing a feature into tickets

Shared by `to-tickets` and `ship-github-issue`: how to cut decided work into tickets a coding agent can
pick up and finish alone, each declaring the tickets that **block** it. A skill refers to a
section below by its title.

## Explore the code

Read the code in the area (read-only) and the ADRs that constrain it, so tickets use the
project's words and point at the right places. Look for **prefactoring** — changes that make
the feature easy to add without changing behaviour. Prefactoring goes first, as its own
tickets.

## Draft vertical slices

Each ticket is a **tracer bullet**:

- It cuts a narrow but **complete** path through every layer the feature touches (data,
  logic, interface, tests) — never one layer on its own.
- It is **demoable or checkable alone** once merged: you can name what to show.
- It leaves the repository's own checks **green on its own**: tickets merge one after the
  other, so none may rely on a later one to compile or pass.
- It fits **one agent run** with no memory of this conversation or of the spec.

Test every ticket with *what can I check when this one is done?* No answer means it is a
layer, not a slice — merge or re-cut.

**Cut only for a reason.** The need is a single ticket unless two results can be delivered
separately, other work depends on a shared structure, or a part does not fit one agent run.
A few added lines go in the ticket they depend on, and so does a ticket too small to check
anything new.

Give each ticket its **blocking edges**: the tickets that must be done first. Keep only
edges that genuinely gate the work; no cycles. More tickets with no blockers means more
freedom of order.

**Order versus priority.** A build order that must hold (schema before the screens that
read it, an API before its client) is a **blocking edge**, never a priority: a priority only
orders tickets that are already ready and unblocked, so it cannot enforce anything. Set a
`priority` only when several tickets can start at once and one should go first (a risky
spike before routine work, say), and set it on those tickets alone. Leave every other ticket
without a priority label: the default applies. When in doubt between the two, use a block.

**Documentation updates.** Attach each draft from the spec to the ticket whose behaviour
makes it true — never to a documentation-only ticket — in full, with a criterion that it is
written. Every draft lands in exactly one ticket.

**Wide-refactor exception.** One mechanical change whose blast radius covers the codebase
cannot land as a green vertical slice. Sequence it **expand → migrate → contract**: add the
new form beside the old; migrate callers in batches (one ticket each, blocked by the
expand); delete the old form in a ticket blocked by every batch.

## Write each body as the agent's whole world

The agent sees the repository and the ticket body, nothing else: not the feature, not the
spec, not the other tickets. So each body:

- restates, in the repository's own words, the part of the spec this ticket needs — copy
  the relevant rules and scenarios (`R2`, `S4`) in, do not link to them;
- states **observable outcomes** a person or a test can check, not intentions;
- may name the few paths that matter (where to change, which test to extend), without line
  numbers or code (see [CONVENTIONS.md](CONVENTIONS.md));
- says what the ticket must **not** touch, usually the next ticket's behaviour.

Then make every acceptance criterion able to fail: name the observation that would show it
false, and check that it fails at the starting commit, is satisfiable inside this ticket
alone, and derives from the spec. Rewrite or drop any that misses one.

A criterion states a result that can be verified, not the way of working. A prohibition names
what must stay as it is ("no application code was changed"), not which files may be touched,
and never stands in the way of the project's own rules (documentation, generated files).

**Sequence for shared state, and set interfaces once.** Tickets run one after another on a
feature branch, but a system may run independent ones side by side, and a ticket only sees
what is already merged. So:

- two tickets that change the same shared artifact — the database schema and its migrations,
  a lockfile, a generated file, a configuration — are chained by *blocked by*, never left
  independent: two migrations generated in parallel collide on their number;
- a rule that several tickets depend on (the identity of a record, a key, a naming rule) is
  fixed in the **first** ticket that creates the thing, stated exactly (for example "a
  tracked alliance is identified by its kingdom and its case-sensitive tag"), and every later
  ticket's cases must hold with that definition; if a later ticket needs a different one,
  the first ticket is wrong: fix it before publishing;
- every file, package, record or decision a ticket names already exists on the branch work
  starts from, or is created by a ticket it is blocked by. Otherwise it goes out as a
  prerequisite for the person, not as a ticket.

**Name the tests, so they can be checked.** The ticket names its test cases, without
writing them, so that whoever builds it knows what to prove and the reviewer can match
criterion to test. Do not promise who writes them or when: a promise the system does not
keep misleads the reviewer (ticket review in [REVIEW.md](REVIEW.md)). In a
**Tests** section, give:

- one line per **case**, named by the behaviour it proves: the nominal path, the edges
  (empty, limit, duplicate) and the refusals the spec requires. Each names the rule or
  scenario it covers (`R2`, `S4`). No data table: whoever writes the test chooses its data;
- the **seam and the interface under test**: the public function, endpoint or command, with
  its name, signature, inputs and outputs;
- **where** they go: the test file to add or extend and the framework already in use.

A ticket that cannot be tested first — styling, configuration, documentation, a
behaviour-preserving prefactoring — says `Tests: none — <reason>` and names the existing
check that guards it. Never leave the section out: "no tests" is a choice that shows. Add
the **cross-cutting** outcomes the ticket really owes —
a reversible migration, a permission enforced, a limit applied, a dependency justified —
and only those it owes. Tell the agent what to do when stuck: if the ticket is unclear or
contradicts the code, stop and say so rather than choose.

## Validate the tickets

Run these checks over every ticket and over the feature, and report the result as a short
table (ticket × check). Fix what fails: a missing title or body, a cycle, a ticket that
relies on a later one, a blocker outside the feature. Also check that no required
order rests on priorities alone, and that every ticket has a Tests section (named cases and
the interface under test) or an explicit `Tests: none` with its reason and the check that
guards it.

## The review sheet

Build the **review sheet**, the input of the plan review and of the final review:

- A **matrix**, one row per rule `R*`, scenario `S*` and documentation update `DU*` of the
  spec: the ticket(s) that carry it and the case of the ticket's Tests section (seam and interface) that proves it. A row with
  no ticket is a gap; a ticket criterion with no row is an orphan. Fix both before going on.
- For a feature without a spec (a single ticket), one row per "Done when" line.

## Ticket template

```markdown
## Context

<The part of the need this ticket serves, in the repository's own words — enough for an
agent that has seen nothing else.>

## What to build

<The end-to-end behaviour that must work, not a layer-by-layer task list.>

## Where

<Optional. The few paths that matter: where to change, which test to extend.>

## Done when

- [ ] <Observable outcome a person or a test can check> (R1)
- [ ] <Observable outcome> (S3)
- [ ] <Cross-cutting outcome this ticket owes, if any>
- [ ] <Documentation update written as drafted below, with its index entry> (DU1)
- [ ] Each outcome above is covered by a test that implements a case of Tests below, and
      that test would fail without the change.
- [ ] The project's own checks pass, none skipped or weakened.

## Tests

The cases below are what the tests must prove; they are not edited to make the code pass.

- **Interface under test**: <public function, endpoint or command: name, signature, inputs
  and outputs>
- **Where**: <test file to add or extend, framework already in use>

- <Nominal behaviour> (R1)
- <Edge: empty, at the limit, past it, duplicate> (S3)
- <Refusal> (R2)

<When nothing can be tested first, replace the above with: "Tests: none — <reason>. Guarded
by: <existing check>.">

## How to check

<The command that runs these tests, and for each outcome the observation that shows it.>

## If unsure

Stop and say what is unclear or contradicts the code. Do not choose an interpretation.

## Documentation update

<Only when this ticket carries one: the full draft, to write in the same change as the
code. Omit otherwise.>

## Out of scope

- <What this ticket must not touch>
```
