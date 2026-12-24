# Issue handoff

What passes from the work that prepares a project to the work that builds it: executable
issues in the tracker, and one feature brief per feature on the feature board. This text is the whole agreement. The
side that writes the issues guarantees it; the side that builds them relies on it. Each side
works alone with an issue written by hand or by something else that meets it.

## Executable issue

An issue is built as it is, with no further questioning, when it is **already a ticket**:

- Each acceptance criterion can be checked, and would fail if it were false.
- No open question remains.
- Its size fits one run of a coding agent.

The agent that builds it sees the repository and the issue body, nothing else. So the body:

- restates, from the brief and the decision notes, the rules and values the ticket needs
  (copied, not linked), and names no path to a document outside the repository;
- holds these sections, in this order: Context, What to build, Where (optional), Done when,
  Tests, How to check, If unsure, Documentation update (only when it carries one), Out of
  scope, Reference images (only when it has some);
- states in **Done when** only criteria the run proves before the change is merged, as
  checkboxes. Anything observable only after the merge (production, staging, a real restore)
  goes in a separate section for the person, as plain lines without checkboxes, because an
  issue with a criterion left open is not delivered;
- states in each of those criteria a result, not the way of working, and forbids nothing the
  repository's own rules require (documentation, generated files);
- names its test cases and the interface under test in **Tests**, or says
  `Tests: none — <reason>` and names the existing check that guards the change.

## Reference images

Some results are judged against an image: a mockup, a sample of the expected output. The
builder sees the issue and nothing else, so the image is attached to the issue itself. A link
to another tool is not enough, because the builder may have no access to it.

- The issue has a `## Reference images` section with one `### <name>` line per image. The
  name says what the image shows. The text of the issue uses the same names.
- Whoever writes the issue writes the section. The person attaches each image under its
  line, when no tool can do it.
- An issue with a line and no image under it is not ready to build.

This holds for an executable issue and for the issue a specified feature becomes.

## Order

- A build order that must hold is a **blocking link** between issues, never a priority. No
  cycle.
- Issues that change the same shared artifact (schema and migrations, lockfile, generated
  file, configuration) are chained by a blocking link, never left independent.
- A rule several issues depend on (the identity of a record, a key, a naming rule) is stated
  exactly in the first issue that creates the thing.
- Every file, package or decision an issue names exists on the branch the work starts from,
  or is created by an issue that blocks it. Otherwise it is a prerequisite for the person,
  not an issue.
- A documentation draft goes, in full, to the one issue whose behaviour makes it true, with
  a criterion that it is written.

## Feature brief

A feature that needs its need analysed and specified before it becomes issues is handed over
as one item on the feature board, in its "to analyse" state. The item is self-contained: the
party that reads it sees the repository's docs and code, not the project's preparation
documents. Its body holds:

- the project in two lines (what it is, the stack, the layers);
- a line `Builds on: #n, #n` with the numbers of the foundation issues that must be delivered
  before the feature is built, or `Builds on: none`. The issue the feature becomes is blocked
  by each of them that is still open;
- an extract of the brief and of the decision notes: the need, the rules and limits, the
  screens, the success criteria touched, the error cases and the tests the decisions
  require. Values (limits, messages, paths) are copied exactly, never summarised. Open points
  the decisions leave undecided are listed as such;
- what belongs to a later increment, named as out of scope, with the constant to use
  meanwhile.

Nothing is shared by reference between two items: each repeats the context it needs.

The party that specifies the need completes that same item with the spec. It does not create
a second item for the feature.

## Starting point

- The tracker repository has at least one commit, so that a default branch exists.
- Whatever prepares a fresh checkout and checks it before an unattended run is in place and
  committed on that branch. This is a prerequisite for the person. An issue that adds a
  variable, an access or an install step updates those commands in the same change.

## Who triggers what

The person runs each following step. The side that writes the issues starts neither the need
analysis nor the build of a feature.
