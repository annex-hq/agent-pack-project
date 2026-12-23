# Design, from the idea to the pull request

How the design of an application is decided once, kept in its repository, and followed by the
agents that build it. For the person who runs the [project](plugins/project) and
[feature](plugins/feature) plugins. The mockup tool used here is
[Open Design](https://github.com/nexu-io/open-design). Another one works the same way.

## Who does what

| Phase | Where | You | Agents |
| --- | --- | --- | --- |
| Project design, once then at each change | Linear, Open Design | decide and approve | interview, draw, write `DESIGN.md` |
| Foundation issues | GitHub | attach the mockups, start the issues, review | build the theme, the checks and the reference screens |
| Feature analysis | Linear, plus Open Design for a new type of screen | decide and approve | interview, write the spec, open the issue |
| Feature build | GitHub | review the pull request | build, check, review |

`DESIGN.md`, at the root of the repository, is the only design reference. A mockup is a draft:
once its screen is built, the screen is the reference.

## 1. Design the project

1. Run `project-framing` and `project-decisions`. The decisions include the framework and the
   component library.
2. Run `project-design`. It interviews you and writes a first `DESIGN.md`.
3. In Open Design, open "Design systems", click "Create", then "Paste DESIGN.md". Create a
   "Prototype" project that uses this design system.
4. Ask for three screens in three clearly different directions, with the same content. Keep
   one direction and refine it.
5. Have the screens of the key journeys drawn, with their empty, loading and error states, at
   phone and computer widths. Export one image per screen, state and width.
6. `project-design` brings what changed into `DESIGN.md` and saves everything in Linear.

To let the agent read the mockups itself, connect Open Design: in "Settings → MCP server",
copy the command for your coding agent and run it. Open Design must stay open while the agent
reads. Do not use its "From a folder" start on the repository: it then edits the project's
files directly.

## 2. Build the foundation

`project-backlog` creates these issues, each blocked by the one before:

| Issue | Leaves in the repository |
| --- | --- |
| T23 | `DESIGN.md`, the theme, the base components, a catalogue page |
| T26 | demonstration data, a render command, the automatic design checks |
| T10 | layout, navigation, accessibility and performance basics |
| T27 | the reference screens, and the "Design" section of `AGENTS.md` |

Attach the mockups to the issues that list them, before you start those issues.

Features with an interface wait for T27. The others do not. The order is held by blocking
links on GitHub: an orchestrator that reads them starts an issue only once its blockers are
merged. If you start the builds by hand, follow the links yourself.

## 3. Specify a feature

Run `linear-work` on the item. The analysis reads the "Design" section of the repository and
names the screens of the feature.

- **Every screen is of a known type**: nothing more to do. The agents follow `DESIGN.md` and
  the reference screen.
- **A screen opens a new type**: draw it in Open Design with the project's design system,
  approve it, export the images, then go on with the analysis. The spec names each image.

When `linear-work` opens the GitHub issue, it lists the images to attach. Drag each one into
the issue on its web page, under its name, and tell the command: it checks that none is
missing. The `gh` command line has no option to attach an image.

## 4. Build and review

Agents read the issue, its images, `DESIGN.md` and the reference screens. They run the
project's checks and look at the rendered screens. A visual choice that nothing covers takes
the closest existing option and is written in the pull request under "Design choices".

You review the pull request on its preview deployment. Look at the screens the feature
changes, on a phone and on a computer, in each theme, and read the "Design choices".
Automatic checks do not see everything: try a screen reader on a new type of screen.

## When the design changes

| Situation | Do |
| --- | --- |
| A feature needs a new component or value | Settle it in the feature's analysis. The same pull request updates `DESIGN.md` |
| The design changes without a feature | Run `project-design`, then `project-backlog`: an issue G1 carries the change and blocks the features that come next |
| The application exists and has no `DESIGN.md` | Run `project-design`, which extracts it, then `project-backlog`: G2, T26 and T27 bring the code in line. In Open Design, importing the project folder under "Design systems" can help the extraction |
