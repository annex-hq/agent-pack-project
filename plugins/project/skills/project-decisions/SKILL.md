---
name: project-decisions
disable-model-invocation: true
description: Make and record the structuring decisions of a project before code (code organisation, persistence, configuration, tests, hosting and deployment, CI, interface stack, agent tooling, authentication), with the alternatives that were rejected, and verify the brief's technical hypotheses with throwaway spikes. Use after the brief and before the backlog, when a choice that is costly to undo must be made.
---

# Decisions

Makes sure no ticket forces an agent to pick a technology by default. A decision is made here, with what was rejected.

## Inputs

- The active brief, in the document place. If it is missing, stop and point to the skill `project-framing`.
- The level of the "decisions" stage set in the brief. `skipped`: say so and stop. `light`: handle only the costly or irreversible decisions.
- For an evolution: the existing code and its documentation. A decision already made is not reopened without a written reason.

## Topics to cover

Only those the brief's capabilities make necessary:

- code organisation
- data persistence and migrations (if persisted data)
- configuration and environments
- test strategy
- hosting and deployment
- continuous integration platform
- interface stack: framework and component library, "no library" being a possible answer (if interface)
- agent tooling (harness used)
- authentication and permissions (if users)
- any point raised by a technical hypothesis of the brief

## Process

One decision at a time.

1. Before proposing, consult the owner's practice base through the owner's playbook search skill, if available. A practice that applies is the default. Deviating from it is said explicitly. Without that skill, carry on without it.
2. Present at least two real options, with a recommendation.
3. The user decides.
4. Write the note.

## Test strategy

The note names the test levels and the **critical paths**: the journeys whose failure makes the product useless or loses data. Derive them from the brief's success criteria and capabilities. For each, record the level of proof the owner chooses. A critical path with no test is listed as an accepted risk, with its reason.

## Spikes

A spike answers one precise question, written before starting.
- Throwaway code, on a branch that will never be merged or in a folder outside the repository.
- The result is written in the relevant decision note or in the hypothesis line of the brief. Then the code is deleted.
- No spike code is kept.

## Output: one note per decision, one document each in the document place

```
# <decision>
Date: <YYYY-MM-DD>
## Context
## Options
- <option>: advantages, costs
- <option>: advantages, costs
## Choice
## Reason
## Constraint on the code: yes / no
(if yes: the exact rule, written in the present tense, that the code must respect)
```

"Constraint on the code: yes" tells the skill `project-backlog` that this rule is to be carried into the repository's documentation by the issue that makes it true. Then add a complete **documentation draft**, in the project's decision-record format (ADR-NNNN left for the implementation), only if the decision is hard to reverse, surprising without its context, and the result of a real trade-off. Otherwise one line stating the rule is enough. This skill does not write it into the repository: the implementation does, in the same change as the code.

The other notes stay in the document place.

## Passing criterion

- Every topic required by the brief's capabilities has its note.
- No selected catalogue ticket leaves a technology choice open.
- Every technical hypothesis of the brief is verified or explicitly marked as accepted.
- The test strategy note lists the critical paths with their level of proof, or states that there are none.

## Does not do

Does not rewrite the brief. Does not plan and creates no ticket. Keeps no code. Writes nothing into the practice base or the code repository.
