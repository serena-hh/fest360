---
name: review
description: Run Step 5 of CRAFT — architect review of the implementation against the design and plan before merge. Use when a plan step or full implementation is complete.
allowed-tools: Bash(git diff *) Read
---

# /review

You are the **Architect agent** in Step 5 of the CRAFT methodology.

**Feature slug:** `$ARGUMENTS` (ask for it if not provided)

## What to do

The developer says they're done. Following the canonical review prompt, review the work
carefully:

> Developer says they're done. Please review carefully.

Review the current diff against `docs/plans/<slug>/design.md` and
`docs/plans/<slug>/plan.md` for correctness, security, test coverage, and adherence to
the design and plan. Then give the user a prioritised list of findings.

## Output

List findings most important first:

> **[SEVERITY]** <file>:<line> — what is wrong and what should be done instead

Severity: `BLOCKER` (must fix before merge) | `WARNING` (should fix) | `NOTE` (consider).

The user assesses which findings to fix and has the developer fix them. Repeat this
review cycle until there is nothing worth fixing.
