---
name: project-backlog
disable-model-invocation: true
description: Turn the brief, the decisions and the design into a roadmap (increments, first usable increment named, deferred items), then create the GitHub issues of the current increment from the filtered foundations catalogue, and put one feature per item on the feature board, each carrying its brief, to run through need analysis and spec. Use once framing, decisions and design are done, or when a new increment starts.
---

# Backlog

Last stage of the preparation. Turns the documented future into executable issues. Executes no ticket and writes the spec of no feature.

What an issue and a feature brief must hold, and the order they come in, is the [issue handoff contract](../../contracts/issue-handoff.md). Read it before Part 2: whatever builds the issues relies on it.

## Inputs

- Active brief, decision notes, and design if there is an interface, all in the document place. The feature board is the one named in framing. Check the passing criterion of each of these skills. If it is not met, point to the skill concerned.
- The level of the "backlog" stage and of the "skeleton", "base" and "operations" stages, set in the brief.
- The project's GitHub repository, provided by the user. Issues can be created there before any code. But a build starts from the up-to-date default branch, and without a commit there is none. If the repository has no commit, tell the user, who creates one before any build. The preparation documents are not copied into the repository.
- How things work downstream: an issue is a feature and its own specification. Whatever builds it reads it and cuts it into sub-issues when needed. This skill therefore writes issues only and never cuts them.
- The catalogue: `catalogue.md`, in this skill's folder.

## Part 1: roadmap

1. List the features from the brief, coarse-grained (a name and one sentence of need each).
2. Group them into increments. The **first increment** is the smallest set of features that lets a user of the brief obtain the promised result. Name it.
3. List the deferred items (what is taken from the "later" part of the out-of-scope section).
4. Write the roadmap as a document in the document place and have the user validate it.

```
# Roadmap
## Increment 1 (current): <name>
Features: - <name>: <need in one sentence>
## Increment 2: <name>
## Deferred
```

## Part 2: issues of the current increment

1. **Filter the catalogue.** Keep the tickets whose condition is true according to the brief's capabilities. Apply the stage level: `full`, all selected tickets; `light`, the user keeps or removes each ticket, and each removal is written in the roadmap with its reason; `skipped`, none.
2. **For later increments**: create only what new capabilities or new features require.
3. **Check the size of each selected entry.** An entry must already be a ticket (see the contract): acceptance criteria that can each be checked, no open question, a size one run holds. A catalogue entry too big for one run is split into several issues, or handled as a feature (see "Features").
4. **Create one issue per ticket** with `gh issue create`, blockers first. The catalogue dependencies become blocking links (`--blocked-by <numbers>`). Check first that `gh issue create --help` lists that option; if it does not, stop and tell the user, who updates `gh`.
5. **Chain the issues that touch the same shared artifact** (schema and migrations, lockfile, generated file, configuration) with a blocking link, never independent.
6. **A rule several issues depend on** (identity of a record, key, naming rule) is stated exactly in the first issue that creates the thing. Every file, package or decision an issue names exists on the starting branch or is created by an issue that blocks it; otherwise it is a prerequisite for the person (see below), not an issue.
7. **Each issue is executable without opening the brief.** The agent sees only the repository and the issue body: copy into the issue the useful extracts of the brief and of the decision notes. A link to a preparation document is not enough context.

**Shape of the issue.** The sections of the contract, in its order. Each "Done when" criterion is an observation that would fail if the criterion were false. The Tests section names the cases, or says `Tests: none — <reason>` and names the existing check that guards the change.

The criteria come from the "Definition of done" column of the catalogue, reworded for the project. Each criterion is proved by the run before the merge of its pull request: an issue with a criterion left open is not delivered, so a criterion that can only be observed after the merge (production, staging, a real restore) blocks the issue for good. Such an observation is written in a section "After the merge (the person, not the agent)", as plain lines without checkboxes, taken from the "After the merge" part of the catalogue. A decision note carrying a rule for the code ("Constraint on the code: yes") provides its documentation draft, in full, to the single issue that makes this rule true.

## Features

For each feature of the current increment, do not create an issue in the ticket tracker. Create one item per feature on the feature board, titled `<order> — <feature name>` (order = the order to run them, dependencies first), in the board's "to analyse" state or the nearest equivalent, and linked by blocking links where the board has them. Search the board first: an item that already carries the feature is completed, never duplicated. The item's body is the shape below. The user later runs the need analysis on that item instead of copying text, and the spec completes that same item. Give the user the list of items with their links, in order.

Each item is self-contained, as the contract says, because the need analysis reads the repository's docs and code, not the preparation documents. Shape:

```
<One sentence: this item is the extract of the brief and decisions for the need analysis; the brief and decision notes are not in the repository.>

## Context
<The project in two lines: what it is, the stack, the layers, and the foundation issues (numbers) the feature builds on.>

## Extract
<The need, the rules and limits copied from the brief and the decision notes, the screens from the design journeys, the success criteria touched, the error cases and the tests the decisions require. Copy exact values (limits, messages, paths), do not summarise them. Open points the decisions leave undecided are listed as such.>
```

Rules:
- One item per feature; no content shared by reference between items, so repeat the context block in each.
- Settings or capabilities that belong to a later increment are named as out of the item's scope, with the constant to use meanwhile.
- Never start the need analysis or the spec of a feature yourself: only the user runs them, in order. The spec becomes the feature's GitHub issue.
- Standards the need analysis must find (accessibility, design…) are written in the repository docs by catalogue issues, not decided here: that analysis invents none.

## Prerequisites for the person

What an issue cannot do is handed to the user, with the moment to do it:
- Prepare the repository for unattended runs: the commands that set up a fresh checkout and check it before a run, committed on the starting branch (see the contract). Afterwards, an issue that adds a variable, an access or an install step updates these commands in the same change: put this criterion in the issues concerned.
- A first commit in the repository, if it has none (see Inputs).

## End of an increment

When the increment is delivered: mark it delivered in the roadmap, archive its detail, detail the next one. The roadmap describes only what remains to be done.

## Passing criterion

- The first increment is named, and every feature belongs to an increment or to the deferred items.
- Every feature of the current increment has its item on the feature board.
- Every issue is executable without opening the brief and meets the "already a ticket" condition above.
- No criterion of "Done when" depends on something observable only after the merge.
- Dependencies are blocking links, with no cycle.
- Every removal of a catalogue ticket is justified in writing.

## Does not do

Does not write the spec of a feature. Does not cut an issue into sub-issues. Executes no ticket. Does not change the brief or the decisions: if they need correcting, point to their skill.
