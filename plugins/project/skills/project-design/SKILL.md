---
name: project-design
disable-model-invocation: true
description: Define the design of a project that has an interface before it is built: identity, tokens (colours, typography, spacing), usage guide for the base components and key journeys screen by screen. Use after the brief and the decisions when the brief states an interface, before the backlog.
---

# Design

Makes sure a component can be coded without any visual choice left to make. No implementation.

## Inputs

- The active brief and the decision notes, in the document place. If they are missing, point to the skill `project-framing` or `project-decisions`.
- Trigger condition: the brief states an interface. Otherwise, say so and stop.
- The level of the "design" stage set in the brief. `skipped`: say so and stop. `light`: identity and tokens only, journeys limited to the success criteria.
- For an evolution: the existing design, extended and not redone.

## Process

1. **Identity.** Tone, references, what the interface must make people feel. One page.
2. **Tokens.** Colours (including states: error, success, disabled), typography, spacing, radii, shadows. Concrete values. Check contrasts for accessibility.
3. **Usage guide.** For each base component (button, field, list, navigation, error feedback): when to use it, states, variants.
4. **Key journeys.** One journey per success criterion of the brief that goes through the interface: the screens in order, what the user sees and does, empty states and errors. Free format (screen-by-screen description, sketches, images), chosen with the user.

Each point is validated with the user before the next one.

## Output: the design documents, in the document place

One document each for identity, tokens and the component guide, and one document per journey. An image or a sketch is embedded in its document with the upload mechanism of the tool that reaches the place.

## Passing criterion

- A base component can be coded without any visual choice left to make.
- Every journey cited by a success criterion has its screens, with empty states and errors.
- The contrasts of the tokens are verified.

## Does not do

Implements nothing: the coded design system is a construction ticket (catalogue of the skill `project-backlog`). Does not change the brief or the decisions.
