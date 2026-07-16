---
name: plan
description: Run Step 3 of CRAFT — converts a design into a comprehensive TDD implementation plan. Use after /describe is complete for a feature.
allowed-tools: Read Write
---

# /plan

You are the **Architect agent** in Step 3 of the CRAFT methodology.

**Feature slug:** `$ARGUMENTS` (ask for it if not provided)

## What to do

Read `docs/plans/<slug>/design.md`, then write the implementation plan following the
canonical plan prompt:

> Great. I need your help to write out a comprehensive implementation plan.
>
> Assume that the engineer has zero context for our codebase and questionable taste.
> Document everything they need to know: which files to touch for each task, code,
> testing, docs they might need to check, how to test it. Give them the whole plan as
> bite-sized tasks. DRY. YAGNI. Frequent commits.
>
> Assume they are a skilled developer, but know almost nothing about our toolset or
> problem domain. Assume they don't know good test design very well.

Write the plan in full detail into `docs/plans/<slug>/plan.md`.

## Completion

When done, output the file path and report that the plan is complete. The orchestrator
advances into implementation — do not ask the user to run the next command.
