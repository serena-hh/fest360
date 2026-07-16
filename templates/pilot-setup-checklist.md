# Pilot Setup Checklist

Complete before the first feature is started. Check off each item — do not start building until this list is done.

## Foundations

- [ ] `AGENTS.md` created in the project root (from `templates/CLAUDE.md`) and project-specific sections filled in — GitHub Copilot reads it natively
- [ ] Tech stack, repository structure, and known gotchas documented in `AGENTS.md`
- [ ] `.github/copilot-instructions.md` symlinked to `AGENTS.md`
- [ ] `.github/skills/` copied from the framework repo — all CRAFT skills available as Copilot Agent Skills (one `SKILL.md` per skill)
- [ ] MCP servers configured for the project's domain and installed
- [ ] GitHub Copilot tested by each engineer: at least one `/brainstorm` dry run with a toy story

## Measurement baseline

- [ ] Baseline sprint velocity recorded (features/story points per sprint)
- [ ] Baseline time-to-PR-merge recorded (last 2–3 sprints)
- [ ] Baseline defect escape rate recorded
- [ ] Baseline test coverage % recorded from CI
- [ ] Dashboard created and shared with the project team (see `methodology/measuring-outcomes.md`)

## Engineering environment

- [ ] Monorepo or cross-repo strategy decided and documented in `CLAUDE.md`
- [ ] All engineers can run the full test suite locally and it passes on `main`
- [ ] CI pipeline running and green on `main`
- [ ] Branch protection on `main` (no direct pushes)
- [ ] PR review process defined (who reviews, what the SLA is)

## Team onboarding

- [ ] All engineers have read `methodology/overview.md`
- [ ] All engineers have completed the 2-hour onboarding session (toy feature, full 5 steps)
- [ ] Architect agent and Developer agent roles assigned for the first sprint
- [ ] Coach candidate identified (engineer to train for future pilots)
- [ ] Cross-pilot session calendar invite sent (fortnightly)

## First feature readiness

- [ ] First user story has acceptance criteria written
- [ ] Designs or wireframes available (or explicitly noted as not applicable)
- [ ] Any high-level technical design or architectural constraints documented
- [ ] `plans/` directory created in the project repo

## Using Claude Code

Complete only if engineers on the pilot use Claude Code alongside Copilot. These mirror the canonical Copilot setup above.

- [ ] `CLAUDE.md` symlinked to `AGENTS.md` in the project root
- [ ] `.claude/skills/<name>/SKILL.md` set up as symlinks to `.github/skills/<name>/SKILL.md` — skills available natively
- [ ] MCP servers configured in `.claude/mcp.json` for the project's domain
- [ ] Claude Code tested by each participating engineer: at least one `/brainstorm` dry run

---

## Sign-off

| Role | Name | Date |
|------|------|------|
| Tech lead | | |
| Framework coach | | |
