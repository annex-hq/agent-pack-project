---
name: project-design-md
disable-model-invocation: true
description: Write or update a project's DESIGN.md, the design reference its coding agents follow (identity, tokens, components, states, interface rules), through a guided interview or by extracting it from an existing interface, and check it with the format's linter. Use when a project with an interface has no DESIGN.md, or when its design changes.
---

# DESIGN.md

Produces one file: the design reference of a project, in the [DESIGN.md format](https://github.com/google-labs-code/design.md). Values are tokens in the front matter, and the text says when to use them. Decides the design with the user. Codes nothing.

## Where the file lives

- **In the repository, at its root**, once an issue has written it there. It is then the only reference: read it, never an older copy.
- **In the document place** (the place outside the repository that holds the preparation documents) as a draft, until that issue is delivered.

This skill writes the draft only, never the repository. The user names the document place. If no tool reaches it, give the text and say where to paste it.

## Pick the case

| The project has | Do |
|---|---|
| No interface yet | **Interview** |
| An interface and no `DESIGN.md` | **Extraction**, then the interview on what is left open |
| A `DESIGN.md` in the repository | **Change**: start from that file and touch only what changes |

## Interview

Read the brief and the decision notes first. What they answer is not asked again. Then ask one group at a time, each question with your recommendation, and write the answers in [template.md](template.md):

1. **Product**: what it does, for whom, on which device, how often. Name, languages, how the user is addressed.
2. **Personality**: three adjectives it is, three it is not, products to look like and on which precise point, what is refused visually.
3. **Colours**: the one of the main action, surfaces and texts, the states (error, success, warning), the themes and who switches them.
4. **Typography**: fonts and their licence, sizes and weights of each level.
5. **Space and shape**: density, spacing scale, radii, elevation, motion.
6. **Components**: those of the component library the project chose, those it lacks, the variants and when to use each.
7. **Platforms**: targets, widths where the layout changes, navigation on each.
8. **Interface rules**: the template holds default rules (states, forms, feedback, accessibility). Show them as one list and ask only which ones this project changes.

A value nobody gives is proposed, never left out. A fact only the user knows (name, licence, language) is asked.

## Extraction

1. Read the theme, the style files, the shared components and a few representative screens.
2. Fill the template with what the code does today: the values in use, the components with their paths, the patterns that repeat.
3. List the contradictions: two values for one role, two components for one use, a value written by hand where a token exists, a contrast below the threshold. For each, propose which one stays. The user decides.
4. The file describes the target after those choices. Give the list of what the code must change to match it: the issue that writes the file carries it.

## Change

1. Read `DESIGN.md` and the screens the change touches.
2. Settle the change with the user, and say which existing screens it alters.
3. Give the complete new file, then the differences alone.

## Checks

Write the draft to a temporary file outside the repository, then:

1. `npx @google/design.md lint DESIGN.md`: no error and no warning. A section left out on purpose is declared under `omitted` with its reason.
2. **Contrast in every theme.** The linter checks the pairs that `components` declares, so declare one entry per pair of background and text, for each theme. Compute the other pairs yourself: 4.5:1 for text, 3:1 for large text and interface elements.
3. No placeholder of the template is left.
4. No checkbox in the file: an issue carries it in full, and a checkbox there would read as an acceptance criterion.

If the linter cannot run, say so. Never report a check that did not run.

## Passing criterion

- The linter reports no error and no warning, and the contrasts hold in every theme.
- A base component can be coded without any visual choice left to make.
- The user approved the file.

## Does not do

Draws no mockup. Writes no code and nothing in the repository. Creates no issue.
