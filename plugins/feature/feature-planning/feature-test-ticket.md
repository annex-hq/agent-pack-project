# Feature-test ticket

The last ticket of a feature, blocked by **every** other ticket. Body:

```markdown
## Context

The feature tests of this feature. They prove, once, on the assembled feature, what the
scenarios below say it does. The feature is built when this ticket runs.

## What to build

Tests for the scenarios below, each at the level the scenario names (a service, a route, a
page). No application code.

## Scenarios

<The specification's acceptance scenarios, copied verbatim, with their ids S1, S2, …>

<Scenarios left out, with the reason, when the specification names any.>

<When a scenario signs in: a test account exists for it.>

## Done when

- [ ] Each scenario above has at least one test whose name contains its id.
- [ ] No application code was changed.
- [ ] The tests pass against the built feature. A test that calls a model is checked without
      model calls instead: it runs after this ticket.

## Tests

- **Interface under test**: <for each scenario, the service, route or page it names, with its
  name, inputs and outputs>
- **Where**: <test files to add or extend, framework already in use>

- <One case per scenario kept, by its id and name, with the rules it covers: `S1` (`R1`)>

## Constraints

- Do not touch application code. Write tests, and whatever the project's rules require with
  them (documentation, generated files).
- Update an existing test only where a scenario above changes it.
- Run the tests against the built feature as you go, except those that call a model.
- A test that fails because the feature does not do what its scenario says is not fixed by
  weakening the test or changing the application: stop and say what the feature does
  instead.

## If unsure

Stop and say what is unclear or what the repository lacks (a test account, say). Do not
choose an interpretation.

## Out of scope

- Everything but the tests and what the project's rules require with them.
```
