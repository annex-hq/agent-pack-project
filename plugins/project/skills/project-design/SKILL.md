---
name: project-design
disable-model-invocation: true
description: >-
  Define the design of a project that has an interface before it is built: write its DESIGN.md with the user, explore directions with mockups, keep one, and draw the key journeys screen by screen. Use after the brief and the decisions when the brief states an interface, before the backlog, and again when the design changes or a new kind of screen appears.
---

# Design

Makes sure a screen can be built without any visual choice left to make. No implementation.

It leaves two things: the project's `DESIGN.md`, which the repository keeps as its only design reference, and mockups of the key screens, which serve until those screens are built.

## Inputs

- The active brief and the decision notes, in the document place. If they are missing, point to the skill `project-framing` or `project-decisions`. The note on the interface stack (framework, component library) is needed: components are described with the library's own.
- Trigger condition: the brief states an interface. Otherwise, say so and stop.
- The level of the "design" stage set in the brief. `skipped`: say so and stop. `light`: no exploration of directions (step 2), and mockups limited to the main screen of each success criterion.
- For an evolution: the `DESIGN.md` of the repository and the screens already built, extended and not redone. The design documents of an earlier increment are archives. An interface without `DESIGN.md` starts with its extraction (step 1).
- A mockup tool: the one the user names, reached with a connector or opened by the user. Without any, draw the mockups as HTML pages in a folder outside the repository.

## Process

Each step is validated with the user before the next one.

1. **Reference.** Read [project-design-md](../project-design-md/SKILL.md) and follow it, to get a first `DESIGN.md`. It is the input of the mockups.
2. **Directions.** The first time, or for a redesign. Choose with the user three key screens of different types (for example a home page, a list, a form). Have them drawn in three clearly different directions, with the same realistic content in each, one long text included. The user keeps one, and it is refined until they approve it.
3. **Journeys.** One journey per success criterion of the brief that goes through the interface. List the screens in order, with what the user sees and does. Draw each screen that opens a new type of screen, in the direction kept, at phone and computer widths, with its empty, loading and error states. A screen of a type already drawn or built is described in words.
4. **Freeze.** Bring into `DESIGN.md` what the mockups changed or added (values, components, patterns), check it again as step 1 says, and have the user approve it.

A mockup is a draft. Its HTML and CSS are never carried into the code.

## Output, in the document place

- The `DESIGN.md` draft, complete, one document.
- One document per journey: its screens in order, and for each one its name, its type, its states with their exact texts, and its mockups. A mockup is an image embedded in the document, with a name that says the screen, the state and the width (`Invoice list, empty, 375 px`).

Say to the user that these documents become archives once the issue that writes `DESIGN.md` into the repository is delivered.

## Passing criterion

- `DESIGN.md` meets the passing criterion of its skill.
- Every journey cited by a success criterion has its screens, with empty, loading and error states and their exact texts.
- Every new type of screen has a mockup the user approved, as an image in its document.

## Does not do

Implements nothing: `DESIGN.md`, the theme, the components and the reference screens are written by construction tickets (catalogue of the skill `project-backlog`). Does not change the brief or the decisions.
