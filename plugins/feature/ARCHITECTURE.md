# feature architecture

For whoever changes a skill of this plugin. No skill loads this file.

## Layers

| Layer    | Skills                                      | Deals with                                                                                                        |
| -------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Thinking | `explore`, `grill`, `to-spec`, `to-tickets` | The need, its options and how to slice it. Names no tool, publishes nothing.                                      |
| Building | `implement`                                 | Code and git: tickets in, verified branch out. Pushes nothing, writes to no tracker. No ticket or feature review. |
| Building | `review-ticket`                             | Ticket review (REVIEW.md). Changes no code.                                                                       |
| Building | `review-feature`                            | Feature review (REVIEW.md). Changes no code.                                                                      |
| Tooling  | `ship-github-issue` (GitHub)                | Issues, trusted authors, sub-issues, statuses, comments, pull request, CI, resume, telemetry markers.             |
| Tooling  | `linear-add`, `linear-work` (Linear)        | Items, analysis comment, statuses, and the GitHub issue a spec becomes.                                           |

`init-ship` stands apart from these layers. It writes, in a target project, the
`agent-setup.json` file and the commands it names, which whatever launches an unattended run
executes.

## Dependencies

A solid arrow reads "follows the file of". A file that `ship-github-issue` reaches, directly
or through `implement`, is part of unattended runs: a change to it changes what they do.

```mermaid
flowchart LR
    subgraph tooling [Tooling]
        LA[linear-add]
        LW[linear-work]
        SG[ship-github-issue]
    end
    subgraph thinking [Thinking]
        GR[grill]
        TS[to-spec]
        TT[to-tickets]
        EX[explore]
    end
    subgraph building [Building]
        IM[implement]
        RT[review-ticket]
        RF[review-feature]
    end
    subgraph shared [Shared files]
        CONV[CONVENTIONS]
        SL[slicing]
        RV[REVIEW]
        FT[feature-test-ticket]
        LI[LINEAR]
        HO[issue-handoff contract]
    end

    LA --> LI
    LW --> LI
    LW --> GR
    LW --> TS
    LW --> CONV
    LW --> HO
    SG --> IM
    SG --> RF
    SG --> SL
    SG --> RV
    SG --> FT
    SG --> HO
    IM --> RV
    RT --> RV
    RF --> RV
    GR --> CONV
    TS --> CONV
    TT --> CONV
    TT --> SL
    TT --> RV
    TT --> FT
    SL --> CONV
    SL --> RV
    RV --> SL
```

## Rules

1. **Dependencies go one way.** A tooling skill follows the files of the thinking and
   building skills, never the reverse: those do not call a tooling skill.
2. **A tool is the business of the tooling layer.** A thinking skill ends on a result in the
   conversation; what is done with it, and the approval to write it, belong to the skill or
   person that asked. Planning files name no product and building skills hold no `gh` command
   (`scripts/check.mjs` fails otherwise).
3. **Building announces, tooling records.** `implement` states its events (ticket started,
   ticket merged, criterion verified, ticket blocked); the skill that runs it turns them into
   updates.
4. **Trust is stated in the neutral layer, defined in the tooling one.** Only the project's
   own people specify; the tooling skill says how its system identifies them.
5. **Another tracker or code host gets its own tooling skill** above the same skills. There
   is no adapter layer.
6. **A skill checks only its own workflow and tools.** The project's variables, accesses and
   services are checked by the project's own commands (`init-ship`): no skill of a run tests
   them.
7. **Text loaded during a run is paid at every request.** Move a rule rather than copy it,
   and add a file or a level of reference only when it removes more than it costs.
8. **Issues prepared elsewhere meet a contract.** What an issue written before this plugin
   runs must guarantee (already a ticket, self-contained body, blocking links, a feature
   brief on the board for a need still to analyse) is the
   [issue handoff contract](contracts/issue-handoff.md), a copy of the root source shared
   with the plugin that writes those issues. Read a change to `slicing.md` or to the
   preflight of `ship-github-issue` against it, and change the source and every copy
   together.
