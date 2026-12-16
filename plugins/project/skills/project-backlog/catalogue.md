# Catalogue of foundation tickets

List of domain-independent tickets. The brief decides which ones are created, through its capabilities and the stage levels. Examples (`e.g.`) illustrate the notion, they do not define it.

Conditions used: the brief's capabilities (users, interface, API, agent entry point, persisted data).

The "Definition of done" column gives the acceptance criteria of the issue. Each one is checkable from outside and becomes a checkbox. Each one is proved by the run before its pull request is merged: a check, a test, a preview or a local run. What can only be observed once the work is merged (production, staging, a real restore) is not a criterion: it is a verification of the person, in the "After the merge" section below. An entry too big for one run is split by the skill `project-backlog`.

## Skeleton

| Id | Ticket | Condition | Depends on | Definition of done |
|---|---|---|---|---|
| T1 | Code organisation: project structure and split of responsibilities (e.g. monorepo, apps and packages) | always | | Structure described in the project's documentation, an empty build passes |
| T2 | Code quality: strict typing if the language allows it, lint, format, git hooks, commit and branch conventions | always | T1 | The verification commands exist and pass |
| T3 | Agent tooling: project instructions for coding agents and the extensions the harness supports | always | T1 | The run, check and build commands are documented for the agent |
| T4 | Documentation base: where the project's documentation lives, its structure and index, updated by each ticket | always | T1 | Index present, update rule written |
| T5 | Configuration: configuration handling across environments, validated at startup (e.g. environment variables) | always | T1 | A start with invalid configuration fails clearly |
| T6 | Persistence: data access and migration mechanism, with no business data structure (e.g. an ORM) | persisted data | T5 | An empty migration applies and rolls back |
| T7 | Test strategy: chosen levels (unit, integration with data, end to end, accessibility) | always | T2, T6 if data | Each chosen level has a passing test, and each critical path of the test strategy note has a passing test at its level, run by the T8 pipeline; the critical paths and their levels are written in the project's documentation, so that the need analysis of features finds them |
| T8 | Continuous integration: lint, typecheck, tests, build, performance and accessibility thresholds that fail the build, pull request and issue templates | always | T2, T7 | A test PR triggers the pipeline and the build fails when a threshold is exceeded |
| T24 | Deployment: empty application delivered to staging and production, with continuous delivery | always | T5, T8 | A pull request gets a preview deployment that builds with no manual step; the production build command runs locally with the production environment name |

## Application base

| Id | Ticket | Condition | Depends on | Definition of done |
|---|---|---|---|---|
| T9 | Observability: structured logs, error handling, error tracking and alerts | always | T24 | An error triggered in a local or preview run is visible in the logs and reaches the error tracking |
| T17a | Exposure security: security headers and rate limiting, before anything is exposed to the outside | interface, API or agent entry point | T24 | Headers are verified on a build served locally, the limit is tested |
| T23 | Design system: tokens and base components according to the design documents | interface | T24 | The base components exist and follow the guide |
| T10 | Interface structure: layout, navigation, search-engine basics, accessibility, performance | interface | T23 | The T8 thresholds pass on the base pages. The project's standards for SEO, accessibility and performance are written in the project's documentation, so that the need analysis of features finds them |
| T11 | Business layer: a single layer of business logic called by every entry point. Each operation receives the identity and rights of the caller. No code split is imposed | users, or several entry points to the business logic | T6 if data, T9 | The rule is documented and tested on one operation |
| T12 | Server-side authentication: users, roles, sessions, initial administrator account | users | T11 | The login journey works end to end in an automated test |
| T17b | Audit log of sensitive actions | users | T12 | A sensitive action appears in the log |
| T13 | Authentication screens: login, logout, account management | users and interface | T12, T10 | A user logs in and out in an end-to-end test |
| T14 | Authentication of external tools on the API and the agent entry point (e.g. tokens) | users and (API or agent entry point) | T12, T17a | A call without a valid token is refused, with a valid token it goes through |
| T15 | API: conventions, validation, pagination, published specification (e.g. REST and OpenAPI) | API | T11, T14 if users, T17a | The specification is published by the build and a real call succeeds in a test |
| T16 | Entry point for agents and external tools, plugged into the business layer (e.g. a server speaking an agent-tool protocol) | agent entry point | T11, T14 if users, T17a | An external tool calls a real operation in a test |
| T25 | Backup and restore of the data, restore tested once, before the first real data | persisted data | T6, T24 | The backup and restore procedure is written and its commands run on a scratch database |

## Operations

| Id | Ticket | Condition | Depends on | Definition of done |
|---|---|---|---|---|
| E1 | Measurement of the brief's success criteria | always | T24 | Each criterion has a documented way to observe it (a test or a query) |
| E2 | Dependency updates, recurring | always | T8 | The cadence and the owner are written, an update has gone through CI |
| E3 | Channel for user feedback and bugs, fed into the backlog | users | T24 | A test feedback arrives in the backlog |

## Base passing rule

A base module is done when its complete journey is proved by a test or a preview before the merge. The journey in production is a verification after the merge.

## After the merge

Verifications of the person, once the pull request of the ticket is merged. They are written in the issue as plain lines, never as checkboxes.

| Id | Verification |
|---|---|
| T24 | A trivial PR goes from branch to production with no manual step; a failing migration leaves the previous deployment serving |
| T9 | An error triggered in staging is visible and raises an alert |
| T17a | Headers are verified in production |
| T12 | The login journey works in production |
| T13 | A user logs in and out in production |
| T15 | The specification is published and a real call succeeds in production |
| T16 | An external tool calls a real operation in production |
| T25 | A real restore has been played and succeeded, before the first real data |
| E1 | Each criterion has an observable value in production |
