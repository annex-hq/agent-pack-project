---
name: plan
description: >-
  Take a feature from a fuzzy idea to a published spec and published tickets, one confirmed
  step at a time (grill, then to-spec, then to-tickets). Use only when the user invokes
  the `plan` skill.
argument-hint: "[the idea, or the link of an existing feature]"
disable-model-invocation: true
metadata:
  plugin: feature
---

# Plan a feature

Take the need given with the command through the steps of the plugin, in this conversation,
one after the other.

If no need was given, ask for it first. Then settle the three places (feature board, ticket
tracker, code) as the conventions say, before the first step.

Read [CONVENTIONS.md](../../feature-planning/CONVENTIONS.md) now: it holds the rules of every
step (the three places, nothing written to disk, what may be published and how).

The skills are written to run when a person asks for them, so a step is run by reading its
file and following it exactly as written, not by calling it by name:

1. **Grill** — [grill](../grill/SKILL.md). Interview until the understanding is agreed.
2. **To spec** — [to-spec](../to-spec/SKILL.md). Write and publish the feature spec. Skip it
   when the need fits a single ticket.
3. **To tickets** — [to-tickets](../to-tickets/SKILL.md). Slice the spec and publish the
   tickets.

Rules of the chain:

- **One step at a time.** Finish a step, say where things stand in a few lines, and ask
  whether to go on to the next one. Do not start a step the person has not confirmed.
- **This skill moves on by itself.** A step's closing line that tells the person to type the
  next command does not apply here: once the person confirms, carry on with the next step by
  reading its file.
- **Each skill's own stops stay.** A skill that sends the person back to an earlier step
  (a decision nobody made, a blocking question) does so here too: go back, then resume.
- **Nothing is approved for the person.** Every publication needs their explicit approval of
  the exact content. This skill is a way to run the steps in order, never a reason to skip an
  approval.
- **Same conversation throughout.** The agreed understanding and the spec are carried from
  one step to the next, never fetched back or written to a file.
