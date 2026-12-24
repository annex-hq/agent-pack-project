# Reviews

Three checkpoints between an idea and merged code. Each is a **checklist written for a
reviewer, not for a specific one**: a person or an agent runs the same list unchanged. So
every item is a yes/no question, names the **evidence** that answers it, and says what a
"no" triggers. Nothing here asks the reviewer to "use
judgement" without saying on what.

The plugin runs the plan review (it plans). `review-ticket` and `review-feature` run those
lists, each as a fresh agent that changes no code. `implement` builds and verifies; it does
not run those lists. The plugin prepares the inputs of the ticket and feature reviews so
the reviewer has everything at hand: criteria that can fail in the tickets, and a review
sheet on the feature.

| Review      | When                                        | Reviewer sees                                           | Run by                                                                 |
| ----------- | ------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Plan**    | Before the tickets are published            | Spec, drafted tickets, review sheet                     | the person, with `to-tickets`; a fresh agent, with `ship-github-issue` |
| **Ticket**  | Each ticket's commit, on the feature branch | The ticket body, the diff, the check results            | whoever reviews the ticket, or `review-ticket`                         |
| **Feature** | The finished feature, before it merges      | The feature body, the review sheet, the cumulative diff | whoever reviews the feature, or `review-feature`                       |

## How to report

Whoever runs a review answers **every item** with `pass`, `fail` or `n/a`, and for each
`fail` or `n/a` one line of evidence. A single `fail` blocks the review, except in an agent
review (below). Do not summarise ("looks fine"): the point of the list is that nothing is
skipped. A reviewer that is an agent returns the same table.

## Agent reviews

When `ship-github-issue`, `review-ticket` or `review-feature` has an agent run a review:

- A `fail` is **blocking** when it is a ticket contrary to the need or a part of the need no
  ticket carries, a criterion that only breaking a project rule can meet, a test no correct
  code can pass, a command that cannot run, wrong behaviour, or a project standard named by
  the spec that the result does not meet. Any other `fail` is a **remark**: the reviewer
  marks it so, and it is reported and left unfixed.
- A review is run in full once. When that finds blocking fails, fix them and have a new
  reviewer check those corrections and what they changed, nothing else.
- A blocking fail left after this second review is fixed without another one, covered by a
  test when it is code, and stated in the run's result and its pull request. Stop only when
  the fix needs a person's decision.
- What an item asks as *Evidence* is written for a `fail` or an `n/a`, not for a `pass`.

## Plan review (before the build)

Run on the drafted tickets, before they are published and before any is built.

1. **Every rule is covered.** Each business rule `R*` of the spec appears in at least one
   ticket's "Done when". *Evidence*: the review sheet's matrix has no empty rule row.
   *On fail*: add the missing outcome to a ticket, or ask `grill` whether the rule is out.
2. **Every scenario is covered.** Same, for each acceptance scenario `S*`.
3. **No orphan criterion.** Each "Done when" line traces to a rule, a scenario, a
   documentation update, or the project's own checks. *On fail*: the ticket invents
   scope — remove the line or send the user back to `grill`.
4. **Every documentation update lands once.** Each `DU*` is in exactly one ticket, in full.
5. **Cold read.** Reading only the body of ticket N, can you say what to change, how to
   know it is done and what not to touch? *Evidence*: the three answers, written down.
   *On fail*: rewrite the body.
6. **Every criterion can fail.** For each outcome, the check that would show it false is
   named (a case of the ticket's Tests section, a command, an observable state), and it would
   fail on the starting commit.
7. **Green alone.** No ticket needs a later one to compile or pass its checks.
8. **Order is enforced by blocks.** Every required order is a *blocked by* edge, not a
   priority; no cycle.
9. **Cross-cutting concerns decided.** For each of: data migration, security and
   permissions, performance or limits, dependency changes, backward compatibility, and each
   cross-cutting standard the spec names (accessibility, design…) — either a ticket carries
   an outcome for it, or the spec says it is not concerned and why.
10. **No decision hidden in a ticket.** Nothing in a ticket body answers a question the
    spec lists as open.
11. **Tickets are readable.** Each ticket has a title and a body, and states its blockers.
    *Evidence*: the checks table of **Validate the tickets** in [slicing.md](slicing.md).
12. **Tests are named first.** Each ticket has a Tests section — a named case for each rule
    and scenario it carries, the interface under test, the test file and framework — or an
    explicit `Tests: none` with its reason and the existing check that guards it.
    *Evidence*: per ticket, the cases or the reason. *On fail*: name the cases, or state why
    there are none; a ticket cannot go out without one or the other.
13. **Shared state is sequenced.** Any two tickets that change the same shared artifact
    (schema and migrations, lockfile, generated file, configuration) are chained by *blocked
    by*. *Evidence*: the pairs, and the edge that orders each. *On fail*: add the edge.
14. **Shared rules are set once and consistent.** For each rule several tickets rely on (the
    identity or key of a record, a naming rule, an interface), the first ticket that creates
    it states it exactly, and no later ticket's case contradicts it. *Evidence*: per rule, the
    ticket that sets it and the later cases checked against it. *On fail*: correct the first
    ticket, or add the missing ticket, before release.
15. **Prerequisites exist.** Every package, file, record or decision a ticket names exists on
    the branch work starts from, or is created by a ticket it is blocked by. *Evidence*: per
    name, where it is (branch, or ticket number). *On fail*: merge the prerequisite first.
16. **Project rules allow every criterion.** Each criterion can be met while following the
    project's rules (its agent instructions such as `AGENTS.md`, conventions, decision
    records). *Evidence*: per criterion that fails, the rule it would break. *On fail*:
    rewrite the criterion before publishing.

## Ticket review (each pull request)

1. **Every "Done when" box is met.** Each line is matched to the diff or a test that
   proves it. *Evidence*: line → test or file. *On fail*: send back with the unmet line.
2. **Each outcome has a test that would fail without the change.** A test that passes on
   the starting commit proves nothing. *Evidence*: the test, and why it fails before. The
   tests implement the cases of the ticket's Tests section; a test changed to pass is a
   `fail`.
3. **Tests sit at the agreed seams** and check behaviour, not implementation details.
4. **Nothing in "Out of scope" was touched**, and the diff holds no change the ticket
   does not call for. A change the project's rules require with it (documentation, generated
   files) is called for. *On fail*: ask to split the extra change out.
5. **The documentation update is written** as drafted, when the ticket carries one.
6. **The project's own checks pass** — and were not weakened (no skipped test, loosened
   assertion, or removed check to get green).
7. **Cross-cutting items in the ticket are done** (migration reversible, permission
   enforced, limit applied, dependency justified), when it lists any.
8. **No guess was made.** Where the ticket was unclear or contradicted the code, the work
   stopped and said so instead of picking an interpretation. A silent choice is a `fail`.

## Feature review (final pull request)

1. **Traceability.** Every row of the review sheet's matrix points at a merged ticket and a
   test that now exists in the cumulative diff. A rule or scenario with no test is a `fail`.
2. **Scenarios hold together.** Each acceptance scenario `S*`, played end to end at its
   seam on the feature branch, gives the expected result — not only inside its own
   ticket. *Evidence*: the command or test run and its output. In an agent review, a
   scenario that only a test calling a model can prove is `n/a`: that test runs after.
3. **Tickets that did not land are accounted for.** A feature can land without some of its
   tickets: list which are missing and which rule or scenario each leaves uncovered.
4. **No scope creep** across the whole diff against the spec's Out of scope.
5. **Documentation updates** are all written, and the index or entry each names exists.
6. **Cross-feature regression.** The project's full check suite passes on the feature
   branch, not only the per-ticket runs. *Evidence*: the commands and their result on the
   reviewed commit. A reviewer given that result reads it and does not run the suite again.
   In an agent review, tests calling a model are apart: they run after.
7. **The feature body still describes what was built.** If the work diverged, say where.
8. **The code holds no defect.** Reading the cumulative diff, and running what looks
   doubtful, no behaviour it adds or changes is wrong. *Evidence*: per defect, the input,
   the result and the expected one. *On fail*: fix it, with a test.
9. **Every acceptance criterion has a verdict.** For each criterion of the feature and of
   each ticket, in the written order, one verdict: `verified` (met as written), `deviation`
   (met by a different means than written: neither verified nor failed, with a comment
   saying what was done instead) or `unmet`, with its evidence (command, test, file). A
   criterion left out, or a verdict without evidence, is a `fail`; an `unmet` is a `fail`.
10. **Every cross-cutting standard holds.** Each project standard the spec names as concerned
    (accessibility, design, a security policy…) is met on the assembled feature, checked the
    way the project's documentation says. What that documentation gives to look at (a rendered
    page, a generated document) is opened and looked at. *Evidence*: per standard, the check
    run and what it shows. *On fail*: fix it on the feature branch. `n/a` when the spec names
    none.
