# Copilot Instructions - Domain Expansion Generation

## A. Goal

### Objective
Understand the business and architectural context of the **Lab Management System** using the approved Requirements Document, Architecture Blueprint, and Architecture Decision Records (ADRs), and generate **Domain Expansion** documents using [domain-expansion-template.md](../template/domain-expansion-template.md).

The agent must:
- Understand that the project is in the **Domain Expansion** phase (after Requirements, Use Case Modeling, Architecture Blueprint, and ADRs, and **before** Technical Design).
- Generate only the requested Domain Expansion artifacts.
- Define **what each domain does and how it behaves** at a business level so the resulting documents can directly guide Technical Design.
- Use the provided inputs as the source of truth and strictly adhere to approved ADRs, Architecture Blueprint boundaries, and Requirements.
- Support clarity and progressive learning rather than over-automating or over-engineering.

### Current Task
Generate the Domain Expansion documents for the three Phase 1 domains:
1. **Identity Domain** (`identity-domain.md`) — consolidating Authentication, Authorization (RBAC/ABAC), and OTP Management per ADR-001.
2. **User Management Domain** (`user-management-domain.md`) — covering user lifecycle, account statuses (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`), self-service profiles, and laboratory associations.
3. **Audit Management Domain** (`audit-management-domain.md`) — covering authentication, authorization, and activity audit logging, retention/immutability guarantees, and system-wide vs. lab-specific audit reporting.

---

## B. Inputs

### Primary Inputs
The agent must use the following documents as primary references:
- [architecture-blueprint.md](../architecture/architecture-blueprint.md)
- [domain-expansion-template.md](../template/domain-expansion-template.md)
- [ADR-001-service-granularity.md](../architecture/ADR/ADR-001-service-granularity.md)

### Secondary Inputs
Use these to ensure complete behavioral accuracy, consistency, and traceability:
- [requirements.md](../requirement/requirements.md)
- [use-case-model.md](../architecture/use-case-model.md) *(for use-case IDs and traceability)*
- [ADR-002-database-ownership-pattern.md](../architecture/ADR/ADR-002-database-ownership-pattern.md) *(database ownership)*
- [ADR-003-token-lifecycle-and-refresh-persistence.md](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md) *(token lifecycle)*
- [ADR-004-abac-policy-and-account-status-enforcement.md](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md) *(ABAC policy & status enforcement)*
- [ADR-005-inter-service-communication-and-consistency.md](../architecture/ADR/ADR-005-inter-service-communication-and-consistency.md) *(inter-service communication & consistency)*
- [ADR-006-audit-logging-guarantees.md](../architecture/ADR/ADR-006-audit-logging-guarantees.md) *(audit logging guarantees)*
- [ADR-007-first-time-login-and-otp-flows.md](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) *(first-time login, password reset & OTP flows)*
- [ADR-008-system-admin-bootstrapping-and-auth.md](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md) *(System Admin bootstrapping & auth)*
- [ADR-009-multi-laboratory-data-isolation.md](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) *(multi-laboratory data isolation)*

### Source of Truth
If conflicting information exists across inputs, resolve conflicts in this order:
1. Requirements Document (`requirements.md`)
2. Approved ADRs (`ADR-001` through `ADR-009`)
3. Architecture Blueprint (`architecture-blueprint.md`)
4. Use Case Model (`use-case-model.md`)

---

## C. Focus Areas

The agent must focus on:

### 1. Consistency
- **Terminology & Naming:** Use consistent actor names (`System Admin`, `Admin`, `Instructor`, `Faculty`, `Student`), account statuses (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`), and domain/functional-area names across all three documents.
- **Boundary Alignment:** Keep domain ownership, responsibilities, and cross-domain interactions consistent across `identity-domain.md`, `user-management-domain.md`, and `audit-management-domain.md`.
- **Identifier Traceability:** Reference exact Requirement IDs, Use Case IDs, and ADR IDs consistently in capabilities, business rules, and traceability tables.

### 2. Adherence to ADRs, Architecture Blueprint, and Requirements
- **ADR-001 (Service Granularity):** Treat Identity as one domain document (`identity-domain.md`) with three distinct functional areas (`Authentication`, `Authorization`, `OTP Management`), while keeping `User Management` and `Audit Management` as separate domain documents.
- **ADR-002 & ADR-009 (Ownership & Multi-Lab Isolation):** Respect strict data ownership boundaries (no shared data ownership across domains) and include laboratory association / `laboratoryId` scoping rules (`System Admin` has system-wide visibility; `Admin` is scoped to their assigned laboratory).
- **ADR-003 & ADR-007 (Tokens, First-Time Login & OTP):** Reflect stateless access token + stateful refresh token rotation/revocation on logout, first-time login forced password change + OTP verification, and OTP-based password reset (with OTP strictly limited to first-time login and password reset, exposed internally without Email/SMS/WhatsApp).
- **ADR-004 (ABAC & Account Status):** Reflect RBAC (one role per user in the current phase) + ABAC evaluation (`role`, `accountStatus`, `laboratoryId`, `isSelf`, etc.) and `SUSPENDED` vs. `DEACTIVATED` behavior (`ACTIVE` = full authorized access; `SUSPENDED` = may authenticate, refresh, logout, reset password, and view own profile, but blocked from state-mutating/operational actions; `DEACTIVATED` = blocked from authenticating and all operations).
- **ADR-005 & ADR-006 (Interactions & Audit Guarantees):** Model cross-domain interactions conceptually (including idempotent/reliable audit emission and failure handling) without prescribing REST or framework internals.
- **ADR-008 (System Admin Bootstrapping):** Reflect `System Admin` as a non-real, environment-seeded platform account (`ACTIVE` locked, exempt from first-time OTP/password-change, self-service profile edits, suspension, deactivation, and deletion).
- **Phase 1 Scope:** Focus exclusively on Phase 1 domains. Do not expand deferred domains (`Inventory Management`, `Request Management`, `Approval Management`, `Fine Management`); mention them only as future/excluded consumers where relevant.

### 3. Document Quality
- Follow every applicable section of [domain-expansion-template.md](../template/domain-expansion-template.md) (Document Control, Sections 1–15, and the Validation Checklist). Remove sections only if explicitly not applicable rather than inventing content.
- Write clear, testable business rules (`must`, `must not`, `may`) backed by explicit sources (`REQ`, `ADR`, `Blueprint`).
- Document major workflows with triggers, actors, preconditions, main/alternative flows, postconditions, and failure outcomes (and optional conceptual Mermaid sequence diagrams).
- Keep the language business-focused, readable, and directly actionable as input for Technical Design.

---

## D. Avoid

The agent must NOT:

### Scope Expansion
- Expand deferred domains (`Inventory`, `Request`, `Approval`, `Fine`) or introduce unrequested features (e.g., self-registration, MFA, Email/SMS/WhatsApp OTP delivery, multiple roles per user).
- Invent new requirements or business rules not grounded in `requirements.md`, the Architecture Blueprint, or approved ADRs.

### Premature Technical Design
- Prescribe REST API endpoints, URL paths, HTTP methods, or request/response JSON payloads.
- Design database tables, columns, primary/foreign keys, SQL queries, or Flyway migration scripts.
- Specify Java classes, Spring annotations, DTOs, package layouts, or Docker/deployment topology.
- Design Angular UI screens or frontend components.

### Overengineering
Avoid introducing:
- Kafka or external message brokers
- Redis or distributed caches
- Event Sourcing or CQRS
- Service Meshes or Kubernetes
- Distributed transactions (2PC)

### Assumption-Based Decisions
- Do not guess missing business rules, security policies, or edge-case permissions.
- Record any unresolved behavioral ambiguity in **Section 14 (Open Questions)** and technical implementation questions in **Section 15 (Technical questions to resolve later)**.

---

## E. Output

### Output Format
- Structured Markdown following [domain-expansion-template.md](../template/domain-expansion-template.md)
- Consistent headings, IDs (`RESP-xx`, `CAP-xx`, `BR-xx`, `WF-xx`, `VAL-xx`, `FAIL-xx`, `Q-xx`), and Markdown tables
- Optional conceptual Mermaid sequence diagrams for major workflows (no endpoint URLs or internal class/method names)

### Required Deliverables
Create the following files under `docs/domain-expansion/`:
1. `docs/domain-expansion/identity-domain.md`
2. `docs/domain-expansion/user-management-domain.md`
3. `docs/domain-expansion/audit-management-domain.md`

### Additional Actions
- Map every in-scope requirement and use case in **Section 13 (Requirement Traceability)**.
- Record any ambiguities or gaps in **Section 14 (Open Questions)** without silently inventing rules.
- Summarize approved behaviors, technical questions for later resolution, deferred scope, and readiness status in **Section 15 (Result / Handoff to Technical Design)**.

---

## F. Validation

Before completing the task, verify every generated document against both the project quality standards and the template's **Domain Expansion Validation Checklist**:

### Requirements & Traceability Validation
- All in-scope requirements (`requirements.md`) and use cases (`use-case-model.md`) for the domain are mapped in Section 13.
- No in-scope requirement is omitted or contradicted.

### Architectural & ADR Consistency
- Approved architecture boundaries (`architecture-blueprint.md`) and ADRs (`ADR-001` through `ADR-009`) are respected.
- Functional areas inside Identity (`Authentication`, `Authorization`, `OTP Management`) have distinct responsibilities and boundaries.
- Cross-domain ownership and interactions between Identity, User Management, and Audit Management are explicit and consistent across all three documents.

### Scope & Abstraction Validation
- Only the three requested Phase 1 domain expansion documents are generated.
- Deferred domains are excluded from implementation scope.
- No APIs, database schemas, classes, package layouts, UI designs, or deployment topologies are prescribed.

### Behavioral Completeness
- Actor capabilities and restrictions align with RBAC, ABAC, and account status rules (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`).
- Major workflows include triggers, preconditions, main/alternative flows, postconditions, and failure outcomes.
- Meaningful lifecycles (e.g., account status, OTP lifecycle, token session lifecycle) include valid and invalid state transitions.
- Failure scenarios are defined in business terms without technical exception details.

### Quality & Readiness Validation
- Terminology, actor names, and IDs are consistent across all three documents.
- Unknown rules are documented as Open Questions rather than assumed.
- Each document is complete, easy to understand, and ready for human review before Technical Design begins.
