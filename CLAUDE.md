# [Project Name] — Agents.md

> Copy this file into the root of your project repo. Fill in the sections marked [TODO]. Delete this instruction block.
>
> This file extends the Agentic Engineering Framework's canonical CLAUDE.md. The universal rules (TDD, YAGNI, commit standards, the 5-step method) apply by inheritance — only add project-specific rules here.

---

## Project Overview

[TODO: 2–3 sentences. What does this system do? Who uses it? What are the main subsystems?]

## Tech Stack

[TODO: List the primary languages, frameworks, databases, and services.]

| Layer | Technology |
|-------|-----------|
| Frontend | |
| Backend | |
| Database | |
| CI/CD | |
| Hosting | |

## Repository Structure

[TODO: Brief map of the top-level directories and what lives in each.]

## Project-Specific Engineering Rules

[TODO: Rules that are specific to this project. Examples below — delete what doesn't apply, add what does.]

- All API responses must be paginated. Default page size: 20, max: 100.
- Never write raw SQL — use the ORM. Exceptions require a tech lead sign-off.
- All new database columns must have an explicit NOT NULL constraint or a documented reason for nullable.
- Feature flags live in `config/flags.ts`. No hardcoded toggles.
- Accessibility: all interactive elements must be keyboard navigable. Run axe-core in CI.

## Architecture Decisions

[TODO: Link to ADRs or paste the key decisions inline.]

- [ADR-001: Why we chose X over Y](link)

## Environment and Deployment

[TODO: How to run the project locally. What environment variables are required?]

```bash
# Quick start
cp .env.example .env
# Fill in the required variables in .env
npm install
npm run dev
```

Required environment variables:
- `DATABASE_URL` — connection string for the development database
- [TODO: add others]

## Contacts and Escalations

[TODO: Who owns what.]

| Area | Contact |
|------|---------|
| Tech lead | |
| Product owner | |
| Infrastructure | |

## Known Gotchas

[TODO: Surprises that would cost a new engineer (or agent) time to discover. E.g. "the staging environment is 2 versions behind prod", "the legacy auth module cannot be unit tested — it has a side effect on startup".]
