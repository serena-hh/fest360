# The 5-Step Method

The Agentic Engineering method is designed to capture the speed and intelligence of agentic AI at every stage of the SDLC while ensuring enterprise-grade correctness, security, and maintainability.

## Core insight

The biggest risk in agentic development is the **context gap** — the agent builds something, the developer approves it, and neither fully understands the decision trail. This method closes that gap by externalising all decisions as written artefacts in the repo before any code is written.

## The two agents

**Architect agent** — optimised to lower developer cognitive load. Drives steps 1, 2, 3, and 5. Never writes implementation code. Asks questions, writes designs, writes plans, reviews output.

**Developer agent** — optimised for correct, test-driven implementation. Drives step 4 only. Never makes design decisions — works strictly from the written plan.

The separation is intentional. Mixing design and implementation in one pass produces code that is hard to review and harder to audit.

## The steps

### Step 1 — Brainstorm

**Who:** Architect agent  
**Input:** User story, acceptance criteria, designs, high-level technical design  
**Output:** A complete set of answered design questions  

The Architect asks one multiple-choice question at a time. This is not a conversation — it is a structured elicitation. Each question is self-contained, with 2–4 options. The developer's cognitive load stays low because they never have to hold more than one decision in mind at once.

Run: `/brainstorm`

---

### Step 2 — Describe

**Who:** Architect agent  
**Input:** Answered questions from step 1  
**Output:** `plans/<feature>/design.md`  

The Architect writes the design in short sections of 200–300 words each. The developer never has to read a long document — each section covers exactly one concern. Sections include: overview, data model, API contract, business logic, error handling, testing strategy, out of scope.

Run: `/describe`

---

### Step 3 — Plan

**Who:** Architect agent  
**Input:** `plans/<feature>/design.md`  
**Output:** `plans/<feature>/plan.md`  

The Architect converts the design into an ordered, dependency-sequenced implementation plan. Every step has a "test first" entry and a "done when" condition. The plan is committed to the repo — it is the audit trail for what was built and why.

Run: `/plan`

---

### Step 4 — Implement

**Who:** Developer agent  
**Input:** `plans/<feature>/plan.md`  
**Output:** Code, tests, migrations  

The Developer executes the plan step by step. TDD: write the failing test, then write the implementation to make it pass. The Developer does not make design decisions — if a gap is found in the plan, stop and raise it with the Architect.

---

### Step 5 — Review

**Who:** Architect agent  
**Input:** Git diff of the implementation  
**Output:** Findings report, then a passing review  

The Architect reviews until all BLOCKERs are resolved. Multiple passes are expected and normal. The review checks correctness, security, test coverage, and adherence to the plan.

Run: `/review`

---

## Why this works

- Plans in the repo = auditability and onboarding context
- Multiple-choice questions = low cognitive load throughout
- Separated personas = no design decisions buried in implementation commits
- Review loop = near-100% test coverage becomes the default, not the exception
