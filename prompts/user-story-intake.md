# User Story Intake Template

Use this template to prepare the input for a `/brainstorm` session. A complete intake means the Architect has enough context to ask targeted questions — an incomplete intake results in more back-and-forth and a weaker design.

---

## User Story

```
As a [type of user],
I want [to do something],
So that [I achieve some goal].
```

## Acceptance Criteria

List the testable conditions for "done". Use the Gherkin format for clarity:

```
Given [initial context]
When [action taken]
Then [expected outcome]
```

Add one block per scenario. Cover: happy path, key error cases, edge cases, access/permissions.

## Designs

[ ] Figma link: _______________  
[ ] Wireframes: _______________  
[ ] No UI — backend/API only  

## High-Level Technical Design (if exists)

[ ] Architecture diagram: _______________  
[ ] ADR reference: _______________  
[ ] Relevant existing system context: _______________  
[ ] Not applicable — greenfield  

## Constraints

Note any constraints the Architect must not violate:

- Performance: _______________
- Security: _______________
- Regulatory / compliance: _______________
- Dependencies on other in-flight work: _______________
- Hard deadline: _______________

## Out of Scope (if already known)

List anything that might seem in scope but explicitly is not:

- _______________

---

Once this is filled in, paste the contents into a Claude Code session and run `/brainstorm`.
