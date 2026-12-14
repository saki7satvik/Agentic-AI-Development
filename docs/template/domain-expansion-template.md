# Domain Expansion Template

> **Purpose:** Define the approved business behavior of one domain before Technical Design. Describe **what the domain does and how it behaves**, not APIs, database schemas, classes, or deployment details.
>
> **Usage:** Copy this template for each approved domain. For the Lab Management System prototype, use `identity-domain.md` (Authentication, Authorization, OTP Management) and `user-management-domain.md`. Remove sections marked not applicable rather than inventing content.

## Document Control

| Field | Value |
|---|---|
| Domain | [Domain name] |
| Status | Draft / In Review / Approved |
| Version | 0.1 |
| Scope | Current prototype / Future phase |
| Source requirements | [Document path and relevant requirement IDs] |
| Use-case model | [Document path and use-case IDs] |
| Architecture blueprint | [Document path] |
| Applicable ADRs | [ADR IDs and paths] |
| Owner / reviewer | [Name or role] |

## 1. Domain Overview

- **Purpose:** [Why this domain exists.]
- **Business context:** [Problem it solves in the Lab Management System.]
- **Outcome:** [What success means for this domain.]
- **Functional areas:** [List subareas, if any. Example: Identity = Authentication, Authorization, OTP Management.]

## 2. Domain Scope

### 2.1 Included

| Functional area | Function | Brief description | Phase |
|---|---|---|---|
| [Area] | [Function] | [Business-level description] | Current / Deferred |

### 2.2 Excluded

| Exclusion | Responsible domain or reason |
|---|---|
| [Function or concern] | [Other domain / out of scope] |

### 2.3 Boundaries

- **Owns:** [Business decisions and concepts controlled by this domain.]
- **Does not own:** [Responsibilities explicitly delegated elsewhere.]

## 3. Responsibilities

- **Overall responsibility:** [One or two sentences describing what the domain achieves.]

| Responsibility ID | Responsibility | Expected outcome |
|---|---|---|
| RESP-01 | [Responsibility] | [Business result] |

## 4. Actors and Permissions

> Describe **allowed business actions**, not permission-table design or framework annotations. Distinguish account status and contextual restrictions where relevant.

| Actor | Allowed capabilities | Restrictions / conditions |
|---|---|---|
| [Actor] | [Actions] | [Conditions] |

## 5. Business Capabilities

> Define one capability per business action. Reference the actor and requirement rather than repeating all rules here.

| Capability ID | Functional area | Capability | Actor(s) | Purpose / outcome | Requirement ID |
|---|---|---|---|---|---|
| CAP-01 | [Area] | [Verb + object] | [Actors] | [Outcome] | [REQ-ID] |

## 6. Business Rules

> Rules must come from requirements, approved ADRs, or explicit owner clarifications. Mark anything else as an open question.

| Rule ID | Related capability | Rule | Applies to | Source |
|---|---|---|---|---|
| BR-01 | CAP-01 | [Testable statement: must / must not / may] | [Actor/state] | [REQ / ADR / clarification] |

### Cross-functional rules (if applicable)

- [Rule affecting multiple functional areas, with source reference.]

## 7. Business Concepts

> Explain meanings and ownership, not tables, columns, DTOs, or entity classes.

| Concept | Business meaning | Owned by | Related concepts |
|---|---|---|---|
| [Concept] | [Definition] | [Domain] | [Concepts] |

## 8. Domain Workflows

> Repeat this subsection for each major scenario. Use conceptual steps and optional Mermaid sequence diagrams; do not specify endpoints or internal methods.

### WF-01: [Workflow name]

- **Trigger:** [What starts it]
- **Actors:** [Who participates]
- **Preconditions:** [What must already be true]
- **Main flow:**
  1. [Actor initiates action.]
  2. [Domain checks business condition.]
  3. [Domain performs business action.]
  4. [Business outcome is recorded or communicated.]
- **Alternative flows:** [Other valid paths]
- **Postconditions:** [State or outcome after success]
- **Failure outcomes:** [Expected outcome on failure]
- **Related capabilities/rules:** [CAP-IDs, BR-IDs]

## 9. State Transitions

> Include only concepts with meaningful lifecycles. Do not invent states that have not been approved.

| Concept | Current state | Event / condition | Next state | Allowed actor | Related rule |
|---|---|---|---|---|---|
| [Concept] | [State] | [Event] | [State] | [Actor] | [BR-ID] |

- **Invalid transitions:** [Transitions that must be rejected.]
- **Unresolved states:** [Questions requiring approval.]

## 10. Domain Interactions

> Describe conceptual collaboration. Do not prescribe REST endpoints, messaging technology, or deployable service boundaries.

| Other domain | Information / capability needed | Interaction trigger | Expected business outcome | Ownership boundary |
|---|---|---|---|---|
| [Domain] | [Need] | [Event/action] | [Outcome] | [Who owns what] |

## 11. Business Validation

| Validation ID | Capability / workflow | Condition to verify | Expected outcome if unmet |
|---|---|---|---|
| VAL-01 | [CAP/WF-ID] | [Business precondition or invariant] | [Reject / restrict / request correction] |

## 12. Failure Scenarios

| Scenario ID | Related workflow | Failure condition | Expected business behavior | Recovery / next action |
|---|---|---|---|---|
| FAIL-01 | WF-01 | [Failure] | [Business outcome] | [Allowed retry or escalation] |

## 13. Requirement Traceability

| Requirement ID | Use-case ID | Capability ID | Rule / workflow IDs | ADR (if relevant) | Coverage |
|---|---|---|---|---|---|
| [REQ-ID] | [UC-ID] | CAP-01 | BR-01, WF-01 | [ADR-ID] | Covered / Partial / Open |

> **Coverage check:** Every in-scope requirement must map to a capability, rule, or workflow. Document gaps rather than silently expanding scope.

## 14. Open Questions

| Question ID | Question | Why it matters | Proposed options (if known) | Decision owner | Status |
|---|---|---|---|---|---|
| Q-01 | [Question] | [Affected behavior] | [Options, not an assumed decision] | [Owner] | Open / Resolved / Deferred |

> Significant architectural decisions may require a new or amended ADR. Do not silently contradict an accepted ADR.

## 15. Result / Handoff to Technical Design

### Approved behaviors to implement

- [Capability, rule, workflow, and state-transition references.]

### Technical questions to resolve later

- [API contract, persistence, UI, security enforcement, or component-design question.]

### Deferred scope

- [Functions intentionally excluded from the current prototype.]

### Readiness

- **Status:** Ready / Blocked
- **Blocking questions:** [Question IDs or None]
- **Approval:** [Reviewer and date once approved]

---

## Domain Expansion Validation Checklist

- [ ] In-scope requirements and use cases are traceable.
- [ ] Approved architecture boundaries and ADRs are respected.
- [ ] Responsibilities of functional areas are distinct, even if implemented in one service.
- [ ] Actor capabilities and restrictions are consistent with business rules.
- [ ] Major workflows include preconditions, alternatives, and outcomes.
- [ ] Relevant states and invalid transitions are defined.
- [ ] Cross-domain ownership and interactions are explicit.
- [ ] Failure behavior is defined without technical exception details.
- [ ] Unknown rules are listed as open questions, not invented.
- [ ] Deferred features are not expanded into implementation scope.
- [ ] No APIs, schemas, classes, package layouts, or deployment topology are prescribed.
- [ ] Human approval is recorded before Technical Design begins.
