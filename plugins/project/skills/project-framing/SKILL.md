---
name: project-framing
disable-model-invocation: true
description: Frame a new project or an evolution before any code. Writes the brief (problem, who for, out of scope, measurable success criteria, product capabilities, behaviours to carry over from an existing system, hypotheses and risks) and sets the level of each following stage. Use when starting a project, or when an evolution of an existing project must be framed, before technical decisions and before any ticket.
---

# Framing

Produces the brief: what is built, what is not built, and under which conditions it counts as a success. No code, no technology, no ticket.

## Places

Pre-code work lives outside the code repository, in two places:

| Place | What it holds |
|---|---|
| **Document place** | one container for the project, with its brief (this skill), its decision notes (skill `project-decisions`), its design (skill `project-design`), its roadmap (skill `project-backlog`), and what is delivered, archived |
| **Feature board** | the features of the roadmap, one item each (skill `project-backlog`) |

They may be one product or two (for example one project of a tracker such as Linear that holds both the documents and the items). The user names them. For a place not named, propose one inference in a single line and let the user correct it: a connected tool that reaches a tracker with projects, documents and items is the first candidate for both places. Ask only when nothing can be inferred. Then reuse the answer. Reach each with the tool at hand (a connected connector, a command-line client, the file system). If no tool reaches a place, write the text and say where to paste it: never claim something was written that was not. Create the project's container in the document place when it does not exist.

## Inputs

- New project: an idea, however vague.
- Evolution: the existing code and its documentation, read before the first question. The previous delivered brief is archived in the document place: read it, never edit it.

## Process

A conversation, one question at a time, each with your recommendation. Do not write the brief before having the answers. A fact the sources or the docs can answer is looked up, never asked.

1. **Problem and users.** Which problem, for whom, why now. For an evolution: what the current code does not do.
2. **Success criteria.** Each one is measurable: an observable value, not a feeling.
3. **Out of scope.** What will not be done. Distinguish "never" from "later" ("later" is picked up by the roadmap).
4. **Type and size of the project** (web app, script, internal tool, other; small, medium, large).
5. **Product capabilities.** Answer yes or no to each:
   - authenticated users (if yes: who sees and may do what, the access model)
   - interface
   - API for other programs
   - entry point for agents and external tools
   - persisted data
6. **Hypotheses and risks.** What is believed but not verified. For each: why it is risky, how to verify it (spike, user test, measurement), and when.
7. **Reuse of an existing system** (when the project takes over the principle of a system whose sources are available). Read the sources yourself. Ask why the project starts from scratch, and record it: the success criteria follow from it. Then write the "Behaviours to carry over" section: what the system does, with precise rules and values (numbers, limits, states, transitions), as observable behaviour. No file name, module, table or technology of the old system. Separate what is carried over, what is dropped and what changes. The following sessions do not have the sources: what is not written here is lost.
8. **Level of each stage.** Propose, for decisions, design, backlog, skeleton, base, operations: `full`, `light` or `skipped`, with a one-line justification drawn from the type and size. The user validates. The other skills apply these levels without reopening them.

## Output: the brief, one document in the document place

```
# <name>
Date: <YYYY-MM-DD>   Status: active

## Problem
## Who for
## Success criteria
## Out of scope
- never:
- later:
## Type and size
## Capabilities
(users: yes/no, access model | interface | API | agent entry point | persisted data)
## Behaviours to carry over
(only when reusing an existing system: carried over / dropped / changed, and why start from scratch)
## Hypotheses and risks
| Hypothesis | Risk | Verification | When |
## Stage levels
| Stage | Level | Reason |
```

## Passing criterion

The skill stops when:
- a third party reading the brief says without hesitation whether a given feature is in scope or not;
- every success criterion is measurable;
- every hypothesis has a way to be verified;
- the out-of-scope section is not empty. If it is, framing is not finished;
- when reusing an existing system, a session without the sources could rebuild each carried-over behaviour from the brief alone, and the brief holds no file name, module, table or technology of the old system.

## Evolution

Same process, with the existing code as the starting point. The brief is short and carries only the delta. Never edit a delivered brief: archive it (status `delivered`) and write a new one.

## Does not do

No technology choice (skill `project-decisions`). No detailed feature list and no ticket (skill `project-backlog`). No writing in the code repository.
