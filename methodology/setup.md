# Project Setup

Strong foundations every agentic engineering project needs before the first feature is built.

## 1. Agents.md (CLAUDE.md)

Copy `templates/CLAUDE.md` into the project root. This is the versioned source of truth that every agent reads before doing anything. Extend it with:

- Project-specific tech stack and conventions
- Domain-specific guardrails (e.g. "never write raw SQL", "all API responses must be paginated")
- Links to architecture decision records (ADRs)
- Deployment and environment notes

Treat CLAUDE.md as a living document. Update it when the team learns something that every future agent should know.

## 2. Skills

Copy `.claude/commands/` from this repo into the project. Every team member and every agent gets the same skill set immediately.

Add project-specific skills as the team discovers repeatable tasks. Name them after the task, not the implementation (`/deploy-staging`, not `/run-the-deploy-script`).

## 3. MCP Servers

Configure MCP servers for your project in `.claude/mcp.json`. Start with the servers your domain needs and extend as the pilot matures.

Common MCPs to consider:
- Source control (GitHub/GitLab) — PRs, issues, review comments
- Project management — Jira, Linear, or equivalent
- Deployment — CI/CD status, environment health
- Domain-specific tools — database explorers, API documentation, design tokens

## 4. Monorepo consideration

Agents are significantly more effective when they have context across the full system. If the project spans iOS, Android, web, and backend, strongly prefer a monorepo. Agents can trace a data model change from the database migration through the API to the client without switching context.

If a monorepo is not feasible, document the inter-repo dependencies clearly in CLAUDE.md so agents know where to look.

## 5. Cross-functional engineers

The framework assumes engineers who can work across layers, not specialists siloed by platform. Agentic tooling makes this achievable: it is easier to train a developer to be cross-platform with AI assistance than to coordinate specialist handoffs.

Identify developers open to cross-functional work and pair them with the agentic tooling from day one.

## 6. Baseline measurement

Before writing any code, establish:

- Current velocity (features per sprint, story points, or equivalent)
- Current defect rate (bugs per release)
- Current time-to-PR-merge

These become the denominator for efficiency gains. Without a baseline, the results are anecdote, not evidence.

See `methodology/measuring-outcomes.md` for the dashboard template.
