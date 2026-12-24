# DESIGN.md template

Copy the block, replace every `<…>`, and delete the lines that do not concern the project. Write it in the language of the project's documentation. Keep the sections in this order: the linter checks it.

The names of the tokens are a base: use those of the component library when it has its own.

````markdown
---
version: alpha
name: <product name>
description: <one sentence>

colors:
  primary: "<colour>"
  on-primary: "<colour>"
  error: "<colour>"
  on-error: "<colour>"
  success: "<colour>"
  on-success: "<colour>"
  warning: "<colour>"
  on-warning: "<colour>"
  light:
    surface: "<colour>"
    on-surface: "<colour>"
    on-surface-muted: "<colour>"
    outline: "<colour>"
    hover: "<colour>"
    focus: "<colour>"
  dark:
    surface: "<colour>"
    on-surface: "<colour>"
    on-surface-muted: "<colour>"
    outline: "<colour>"
    hover: "<colour>"
    focus: "<colour>"

typography:
  headline-lg: { fontFamily: "<font>", fontSize: <size>, fontWeight: <weight>, lineHeight: <ratio> }
  headline-md: { fontFamily: "<font>", fontSize: <size>, fontWeight: <weight>, lineHeight: <ratio> }
  body-md: { fontFamily: "<font>", fontSize: <size>, fontWeight: <weight>, lineHeight: <ratio> }
  body-sm: { fontFamily: "<font>", fontSize: <size>, fontWeight: <weight>, lineHeight: <ratio> }
  label-md: { fontFamily: "<font>", fontSize: <size>, fontWeight: <weight>, lineHeight: <ratio> }

rounded:
  sm: <size>
  md: <size>
  lg: <size>
  full: 9999px

spacing:
  xs: <size>
  sm: <size>
  md: <size>
  lg: <size>
  xl: <size>

motion:
  state-change: { duration: <ms>, delay: 0ms, timingFunction: ease-out }
  surface-enter: { duration: <ms>, delay: 0ms, timingFunction: ease-out }
  surface-exit: { duration: <ms>, delay: 0ms, timingFunction: ease-in }

components:
  # One entry per pair of background and text, for each theme: the linter checks its contrast.
  screen-light: { backgroundColor: "{colors.light.surface}", textColor: "{colors.light.on-surface}" }
  screen-dark: { backgroundColor: "{colors.dark.surface}", textColor: "{colors.dark.on-surface}" }
  helper-text-light: { backgroundColor: "{colors.light.surface}", textColor: "{colors.light.on-surface-muted}", typography: "{typography.body-sm}" }
  helper-text-dark: { backgroundColor: "{colors.dark.surface}", textColor: "{colors.dark.on-surface-muted}", typography: "{typography.body-sm}" }
  row-hover-light: { backgroundColor: "{colors.light.hover}", textColor: "{colors.light.on-surface}" }
  row-hover-dark: { backgroundColor: "{colors.dark.hover}", textColor: "{colors.dark.on-surface}" }
  divider-light: { backgroundColor: "{colors.light.outline}", height: 1px }
  divider-dark: { backgroundColor: "{colors.dark.outline}", height: 1px }
  focus-ring-light: { backgroundColor: "{colors.light.focus}", width: 2px }
  focus-ring-dark: { backgroundColor: "{colors.dark.focus}", width: 2px }
  button-primary: { backgroundColor: "{colors.primary}", textColor: "{colors.on-primary}", typography: "{typography.label-md}", rounded: "{rounded.md}", height: <size> }
  button-destructive: { backgroundColor: "{colors.error}", textColor: "{colors.on-error}", typography: "{typography.label-md}", rounded: "{rounded.md}", height: <size> }
  badge-success: { backgroundColor: "{colors.success}", textColor: "{colors.on-success}", typography: "{typography.label-md}" }
  badge-warning: { backgroundColor: "{colors.warning}", textColor: "{colors.on-warning}", typography: "{typography.label-md}" }
---

## Overview

- **Product:** <what it does, in two sentences>
- **Users:** <who, in which context, on which device, how often>
- **Personality:** <three adjectives>. Never <three adjectives>.
- **Density:** <airy or dense>
- **References:** <product or screen, and the precise point to take from it>
- **Refused:** <what must never appear>

## Colors

- **primary:** main action and links. One main action per screen.
- **error:** errors and destructive actions only.
- **success, warning:** the state of an object or the result of an action, never decoration.
- **hover:** hovered row, selected item, active menu entry.
- **surface / on-surface:** backgrounds and texts. A background is used with its own `on-*` colour.
- **on-surface-muted:** secondary text. **outline:** borders of fields and separators. **focus:** focus ring.
- **Themes:** <light and dark, or the project's own>. <Who switches: system, user>.

## Typography

- `headline-lg`: screen title. `headline-md`: section title.
- `body-md`: running text. `body-sm`: help and metadata. `label-md`: buttons and labels.
- Fonts: <files or package>, licence <licence>, served with the project.
- Text follows the size the user set in their browser or system.

## Layout

- Spacing uses the `spacing` tokens only.
- Screen margin: <token> on a phone, <token> on a computer. Maximum content width: <size>.
- Widths where the layout changes: <width: what changes>.

## Elevation & Depth

- Level 0: content. Level 1: cards. Level 2: dialogs, menus, bottom panels.
- <How a level shows: border, background or shadow, with exact values>

## Shapes

- `rounded.md`: buttons and fields. `rounded.lg`: cards and dialogs. `rounded.full`: avatars and chips.

## Motion & Micro-interaction

- `state-change`: hover, press, focus. `surface-enter` and `surface-exit`: opening and closing.
- Only opacity and position are animated. The reduced motion setting is respected.

## Voice & Content Strategy

- **Languages:** <list>. No text is written in the code when the project has several languages.
- **Address and tone:** <how the user is addressed>, <tone>.
- **Case:** capital on the first word only.
- **Buttons:** verb and object ("Save the invoice"), never "OK" alone.
- **Errors:** what happened, then what to do.
- **Formats:** dates <…>, numbers <…>, currency <…>.
- **Vocabulary:** <product term> (not <synonyms>).

## Components

Reuse a component before creating one: first the library's, then the project's.

| Component | Code | Variants | Use it for | Do not use it for |
|---|---|---|---|---|
| Button | <path> | primary, secondary, destructive | an action | moving to another page (link) |
| Field | <path> | text, password, search | free input | a closed choice (select) |
| Dialog | <path> | dialog, bottom panel | a short task that interrupts | a long form (page) |
| Table | <path> | <variants> | rows to compare when the width allows | a phone (list of cards) |
| Badge | <path> | one per status | the status of an object | an action |

Every interactive component has these states: default, hover, pressed, focus, disabled, loading, error.

## Platforms

- **Targets:** <web, iOS, Android>. **Navigation:** <per target>.
- On a phone: a side bar becomes a panel that opens, a table becomes a list of cards, a dialog becomes a bottom panel or a full screen. Nothing is reachable by hover alone.
- Touch targets: 44 px, and never below 24 px elsewhere. Field text: 16 px at least on a phone.
- No horizontal scroll at 320 px wide.

## Iconography & Imagery

- One icon set: <name>, sizes <sizes>. Never an emoji in place of an icon.
- <Logo, illustrations, photos: where they are and how they are used>

## Accessibility

- Contrast: 4.5:1 for text, 3:1 for large text and interface elements.
- Everything works with a keyboard, with a visible focus. A dialog keeps the focus, then gives it back.
- A control without text has an accessible name. A message that arrives later is announced.
- Colour is never the only carrier of an information. Zoom is never blocked.

## UI States

Every view that loads or changes data handles these states.

| State | Rule |
|---|---|
| Loading | a skeleton in the shape of the content, an indicator inside the button for an action |
| Empty | what goes here, and the action that fills it |
| Error | what happened and "Retry". What was typed is kept |
| Nominal | holds with a very long text and with many items |
| Refused access | why, and how to get access |

## Forms

- One column, a visible label above each field, "(optional)" on the optional ones.
- Validation when leaving a field and when sending. The message is under the field and says what to correct, and the focus goes to the first error.
- The send button is never greyed out before sending, and is blocked while sending.
- Unsaved input is never lost without a warning.

## Patterns

- Feedback on a field or a section appears next to it. A success is a short notification. An error never disappears by itself.
- Deleting asks for a confirmation that names the object, or can be undone.
- Search, sort, filters, tab and page are in the address on the web.
- Creating and editing happen on a page. A dialog is for a short task.
- <Pattern found on the way: if <situation>, then <solution>>

## Do's and Don'ts

- Use the tokens. No colour, size or duration written by hand.
- One main action per screen.
- No decoration (gradient, shadow, ornament) that this file does not define.
- No new variant of a component for a single screen.
````
