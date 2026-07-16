# Agentic Engineering Framework — Agents.md

This file is the versioned source of truth for every agent operating in a project that adopts this framework. Copy it into the root of your project repo and extend it with project-specific rules.

---

## Engineering Principles

All agents must follow these principles without exception.

**TDD — Test-Driven Development**
Write the failing test before writing implementation code. No feature is complete without passing tests. Target near-100% coverage on new code.

**YAGNI — You Aren't Gonna Need It**
Build only what the current requirement asks for. Do not add abstractions, config flags, or extensibility points for hypothetical future needs.

**SOLID**
Apply Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion where they reduce complexity — not as box-ticking.

**Correctness over cleverness**
Prefer readable, obvious code. A future engineer (or agent) must be able to understand it without the original context.

**Security first**
Never introduce SQL injection, XSS, command injection, or insecure secret handling. Validate at system boundaries. Trust internal code and framework guarantees.

---

## Code Quality Standards

- Functions do one thing. If you need "and" to describe what a function does, split it.
- No commented-out code in commits.
- No dead code. Delete it.
- Name variables and functions to describe intent, not implementation.
- Magic numbers and strings belong in named constants.

---

## Commit Standards

Every commit must:
1. Have a subject line under 72 characters in imperative mood (`Add X`, `Fix Y`, `Remove Z`).
2. Reference the ticket/issue if one exists.
3. Leave the working tree clean and all tests passing.
4. Never bundle unrelated changes.

Use the `/commit` skill to generate compliant commit messages.

---

## Testing Standards

- Unit tests: test behaviour, not implementation. Do not test private methods directly.
- Integration tests: use real dependencies (database, APIs) where possible. Mocks that diverge from production behaviour have caused production incidents.
- Test names describe the scenario and expected outcome: `should_return_404_when_user_not_found`.
- Tests must be deterministic. No flaky tests in the main branch.

---

## The 5-Step Development Method

Every feature or change follows this sequence:

| Step | Who | What |
|------|-----|------|
| 1. Brainstorm | Architect agent | Asks one multiple-choice question at a time to clarify requirements |
| 2. Describe | Architect agent | Writes the design in 200–300 word sections |
| 3. Plan | Architect agent | Writes the implementation plan into the repo |
| 4. Implement | Developer agent | Builds against the plan, TDD |
| 5. Review | Architect agent | Reviews until all issues are resolved |

Use `/brainstorm` to start. Never skip to step 4 without a written plan in the repo.

---

## CRAFT Skills

Each skill is defined **once** as a `SKILL.md` in `.github/skills/<name>/` and surfaced to every
agent tool from that single source (see *Cross-Tool Setup* below). The "When to use" column
is authoritative: apply the matching skill automatically when the situation arises — do not
wait to be asked by name.

| Skill | When to use |
|-------|-------------|
| `craft-plan` | Single entry point for any new feature. Starts from the raw idea and drives all five steps in order. |
| `brainstorm` | Starting a new feature or user story (Step 1). Survey the codebase, then clarify requirements by asking one multiple-choice question at a time before any design. |
| `describe` | After `brainstorm` is complete (Step 2). Develop the technical design interactively, one section at a time, checking with the user after each. |
| `plan` | After `describe` is complete (Step 3). Convert the design into a dependency-ordered, TDD implementation plan written into `docs/plans/`. |
| `review` | When a plan step or full implementation is complete (Step 5). Architect review against the design and plan before merge. |
| `code-review` | Before raising a PR, or when asked to review changes. Review the branch diff against `main` for correctness, security, and quality. |
| `commit` | When ready to commit. Generate and apply a standards-compliant commit message for staged changes. |

---

## Cross-Tool Setup

This framework targets Claude Code and GitHub Copilot from one source of truth.

- **Instructions** live in `AGENTS.md` (this file). `CLAUDE.md` and `.github/copilot-instructions.md`
  are symlinks to it. Copilot reads `AGENTS.md` natively.
- **Skills** are authored once as `SKILL.md` files (YAML frontmatter with `name` and
  `description`, then Markdown instructions). The source of truth lives in
  `.github/skills/<name>/SKILL.md`. They are surfaced as:
  - *GitHub Copilot* — Agent Skills, auto-discovered natively from `.github/skills/`.
  - *Claude Code* — native skills auto-discovered from `.claude/skills/`, where each
    `.claude/skills/<name>/SKILL.md` is a symlink to the corresponding `.github/skills/<name>/SKILL.md`.

> **Windows note:** the symlinks above are stored by git and resolve on macOS/Linux. On Windows,
> enable symlink support (`git config core.symlinks true` and Developer Mode) before cloning, or
> the linked files appear as plain-text stubs.

---

## Agent Behaviour Rules

- Agents must not silently skip requirements. If a requirement is ambiguous, ask.
- Agents must not invent acceptance criteria. Work from what is written.
- Agents must surface security concerns before writing any code that touches auth, payments, or PII.
- Agents must not push to the main branch directly. All changes go through a PR.
- When in doubt, do less and confirm with the developer.
