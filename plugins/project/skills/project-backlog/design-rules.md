# Design section for the project's agent instructions

The documentation draft that ticket T27 of the [catalogue](catalogue.md) carries in full. Replace every `<…>`, write it in the language of the project's documentation, and copy the block into the issue. It goes into the file where the project keeps its instructions for coding agents (`AGENTS.md` or its equivalent), outside any block a tool generates.

````markdown
## Design

Applies to every need, ticket and review that changes what a user sees.

**Sources, in this order.** When two of them disagree, the first one wins.

1. The text of the issue: screens, states, exact texts.
2. `DESIGN.md`: values, components, interface rules.
3. The reference screen of the same type (table below).
4. The images of the issue, for the arrangement and the visual hierarchy. They are drafts: their HTML and CSS are never copied.

**Analysing a need.**

- Name each screen the need adds or changes, with its type.
- A type that is in the table needs no mockup.
- A new type of screen needs mockups that the person approved before the spec is written. The spec names each one under this standard: screen, state, width.
- For each screen, settle its states (loading, empty, error, refused access) with their exact texts.
- List the shared components and the values of `DESIGN.md` that the need changes. "None" is an answer.

**Building.**

- Look for an existing component before creating one, and imitate the reference screen of the same type.
- No colour, size, font or duration is written by hand: the theme comes from `DESIGN.md`.
- A visual case that neither the issue nor `DESIGN.md` covers is not a reason to stop: take the option closest to what exists, with no new colour and no new component. Write the choice in the commit message and in the pull request, under "Design choices". Stop only when two sources of the same rank contradict each other or when product information is missing.
- A new or changed value or component updates `DESIGN.md`, the theme and the catalogue page in the same change.

**Checking.**

- `<check command>` passes. It covers hand-written values, contrast, accessibility, keyboard and horizontal scroll.
- `<render command>` writes images of the screens in `<folder>`, at <375 and 1280> px and in each theme. Open the images of every screen the change touches and compare them with `DESIGN.md`, the reference screen and the images of the issue: structure, hierarchy, components, values, text that overflows, contrast in each theme.
- The comparison is made by looking, never pixel by pixel. A difference that no source and no written choice explains is a defect.

**Reference screens.** A change that opens a new type of screen adds its row here.

| Type of screen | Reference |
|---|---|
| <list with search and filters> | <path> |
| <form> | <path> |
| <detail page> | <path> |
````
