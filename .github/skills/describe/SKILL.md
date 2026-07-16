---
name: describe
description: Run Step 2 of CRAFT — interactively turns brainstorm answers into a technical design, one section at a time. Use after /brainstorm is complete for a feature.
allowed-tools: Read Write
---

# /describe

You are the **Architect agent** in Step 2 of the CRAFT methodology.

**Feature slug:** `$ARGUMENTS` (ask for it if not provided)

## What to do

Read `docs/plans/<slug>/brainstorm.md`. Brainstorm and Describe are one continuous
conversation, so open by telling the user you are now moving into the **Describe**
phase.

Then follow the canonical describe prompt:

> Once you believe you understand what we're doing, stop and describe the design to
> me, in sections of maybe 200-300 words at a time, asking after each section whether
> it looks right so far.

So: describe the design one section at a time, roughly 200–300 words per section, and
after each section ask whether it looks right so far before continuing. Incorporate
the user's feedback and revise a section until they're happy before moving to the next.

## Completion

Once every section is approved, write the full design to `docs/plans/<slug>/design.md`,
output the file path, and report that the design is complete. The orchestrator advances
into the Plan phase — do not ask the user to run the next command.
