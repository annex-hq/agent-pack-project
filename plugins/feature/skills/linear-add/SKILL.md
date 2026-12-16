---
name: linear-add
description: >-
  Record an idea as a new item in the Backlog of a Linear project. Use only when the user
  invokes the `linear-add` skill.
argument-hint: "[the idea] [link of the Linear project]"
disable-model-invocation: true
metadata:
  plugin: feature
---

# Add an idea to the Linear backlog

Read [LINEAR.md](../../linear/LINEAR.md) now: it holds what the command approves, how the
project is found, the statuses and how to end.

1. Take the idea given with the command. If there is none, ask for it.
2. Find the Linear project, and add its `Repository:` line if it is missing. Bring `Done` up
   to date.
3. Search the project for an item that already carries the idea. If one does, show it and
   ask whether to create another.
4. Create one item in the project, in `Backlog`: a short title, and the idea as the person
   stated it for a description. Ask no question to enrich it and add nothing they did not
   say: the analysis comes later.
5. End as the file says. Next: the `linear-work` skill with this item's identifier.
