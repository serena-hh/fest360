# Pilot Rollout Process

Six steps to roll out the next wave of pilots and turn early wins into a scalable practice.

---

## Step 1 — Identify pilot projects

Pick 2–3 candidates with a deliberate mix:

- At least one **brownfield** project (existing codebase, real constraints, realistic conditions)
- At least one **greenfield** project (clean slate, validates the framework without legacy debt)
- At least one project **outside mobile** (the initial pilots were mobile-heavy; generalisation requires new domains)

Good candidates have:
- A clear, measurable delivery outcome (a feature, a release, a migration)
- An engaged tech lead willing to coach the method
- A manageable scope (4–12 weeks, not a multi-year programme)
- Stakeholders who will allow outcome data to be shared across pilots

---

## Step 2 — Lay the foundations

For each pilot, before writing any code:

1. Run through `methodology/setup.md` — CLAUDE.md, skills, MCPs, monorepo decision
2. Complete `templates/pilot-setup-checklist.md`
3. Identify which MCP servers are needed for this domain and build/configure them
4. Run a short (2-hour) team onboarding: walk through the 5-step method with a toy feature
5. Confirm the baseline measurements are in place

---

## Step 3 — Baseline and dashboard

Create estimates and a shared dashboard before the pilot starts delivering features. Track:

| Metric | How to measure |
|--------|---------------|
| Developer time per feature | Story points or hours logged |
| Time from kickoff to PR merge | Git timestamps + project management tool |
| Defect escape rate | Bugs found in staging/prod per feature |
| Test coverage | Automated from CI |
| Review iterations | Number of `/review` passes before merge |

Review the dashboard in every cross-pilot session (step 4). If a metric is trending wrong, investigate before it compounds.

---

## Step 4 — Cross-pilot sessions

Run a regular forum (fortnightly recommended) where all pilot teams share:

- Patterns that worked and should be codified
- Anti-patterns discovered and how they were resolved
- New skills or prompts created during the pilot
- MCP servers built or adapted for the domain

Each session produces a short write-up. Valuable patterns feed back into this repo as PRs (step 6).

---

## Step 5 — Train the next coaches

For the framework to scale beyond a handful of pilots, each pilot must produce a coach who can lead the next one.

By week 4 of each pilot, identify the developer who has absorbed the method most deeply. From that point:
- They pair with the framework lead on the cross-pilot sessions
- They write up one piece of methodology documentation
- They run the onboarding for at least one new team member

The goal: when this pilot ends, the coach can independently set up and run the next pilot without the framework lead.

---

## Step 6 — Improve every iteration

Each pilot surfaces gaps in the canonical agents, skills, and playbook. The improvement loop:

1. Pilot team identifies a repeatable pattern or a gap
2. Draft a PR to this repo with the change and a one-paragraph rationale
3. Framework lead reviews; cross-pilot session provides feedback if needed
4. Merged changes are available to all pilots from the next sprint

Nothing in this repo is frozen. The framework improves continuously based on evidence from running pilots.
