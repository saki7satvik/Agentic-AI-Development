# Audit Management Domain Expansion

> **Purpose:** Define the approved business behavior of the **Audit Management Domain** before Technical Design. Describes **what the domain does and how it behaves**, not APIs, database schemas, classes, or deployment details.

## Document Control

| Field | Value |
|---|---|
| Domain | Audit Management |
| Status | Draft |
| Version | 0.1 |
| Scope | Current prototype (Phase 1) |
| Source requirements | [requirements.md](../requirement/requirements.md) (Sections 6.8, 7, 8) |
| Use-case model | [use-case-model.md](../architecture/use-case-model.md) (UC-32 through UC-35) |
| Architecture blueprint | [architecture-blueprint.md](../architecture/architecture-blueprint.md) (Domain 8) |
| Applicable ADRs | [ADR-001](../architecture/ADR/ADR-001-service-granularity.md), [ADR-002](../architecture/ADR/ADR-002-database-ownership-pattern.md), [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md), [ADR-005](../architecture/ADR/ADR-005-inter-service-communication-and-consistency.md), [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md), [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| Owner / reviewer | Project Owner / Architect |

---

## 1. Domain Overview

- **Purpose:** Provide centralized, append-only traceability and operational monitoring across all domains of the Lab Management System.
- **Business context:** Laboratory operations require accountability for security-sensitive actions (logins, logouts, token refreshes, OTP events, role assignments, authorization denials) and operational activities (user lifecycle changes in Phase 1, and inventory/request/approval/fine events in future phases). Audit records must never be silently lost when services restart, must be immutable once recorded, and must respect multi-laboratory isolation (`System Admin` sees system-wide logs; `Admin` sees only their own laboratory's logs).
- **Outcome:** Complete, idempotent, tamper-resistant audit trails and laboratory/system-wide audit reports available to authorized administrators without coupling or blocking operational domains.
- **Functional areas:**
  1. **Audit Event Ingestion:** Idempotent recording of authentication, authorization, and operational activity events emitted by all domains.
  2. **Audit Reporting & Monitoring:** Filtered, laboratory-scoped (`Admin`) and system-wide (`System Admin`) audit trail queries and monitoring reports.

---

## 2. Domain Scope

### 2.1 Included

| Functional area | Function | Brief description | Phase |
|---|---|---|---|
| Audit Event Ingestion | Log Authentication Events | Record login successes/failures, logouts, token refreshes/revocations, and OTP generation/verification/expiry events. | Current |
| Audit Event Ingestion | Log Authorization Events | Record role assignments, permission/policy updates, `SUSPENDED` access blocks, and RBAC/ABAC denials. | Current |
| Audit Event Ingestion | Log Activity Events | Record user lifecycle events (create, update, suspend, reactivate, deactivate, profile edit) and laboratory management events. | Current |
| Audit Event Ingestion | Idempotent Deduplication | Ensure duplicate deliveries of the same audit event (`eventId`) are ignored cleanly without creating duplicate log entries. | Current |
| Audit Reporting & Monitoring | View System-Wide Audit Reports | Allow `System Admin` to query and monitor audit events across all laboratories and platform-level actions. | Current |
| Audit Reporting & Monitoring | View Lab-Specific Audit Reports | Allow `ACTIVE` `Admin` to query and monitor audit events scoped strictly to their assigned `laboratoryId`. | Current |

### 2.2 Excluded

| Exclusion | Responsible domain or reason |
|---|---|
| Modifying or deleting existing audit logs | Audit records are append-only/immutable by design |
| Enforcing business rules or blocking operations in other domains | Audit Management is a passive, read-only observer of domain events |
| Evaluating authentication or RBAC/ABAC policies | Delegated to Identity Domain |
| External SIEM integration, log shipping, or Kafka event streaming | Explicitly excluded in [requirements.md](../requirement/requirements.md) (Section 3) and [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md) |
| Operational events for Inventory, Request, Approval, and Fine Management | Deferred phases (ingestion model supports them when added, but not expanded now) |

### 2.3 Boundaries

- **Owns:**
  - Append-only audit records (authentication, authorization, and activity events) and audit report views.
  - Event deduplication state (`eventId` uniqueness).
- **Does not own:**
  - Authentication, token validation, or RBAC/ABAC policy enforcement (owned by **Identity**).
  - User or laboratory master data (owned by **User Management**).
  - Outbox storage inside emitting domains (each emitting domain owns its local outbox until delivery succeeds per [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md)).

---

## 3. Responsibilities

- **Overall responsibility:** Reliably capture immutable audit records from all system domains and expose laboratory-scoped or system-wide audit reports to authorized administrators.

| Responsibility ID | Responsibility | Expected outcome |
|---|---|---|
| RESP-01 | Record authentication, authorization, and operational activity events | Every critical security and business action has a traceable audit record. |
| RESP-02 | Guarantee idempotent, append-only audit persistence | Retried deliveries from emitting domains never produce duplicate or mutated audit records. |
| RESP-03 | Enforce laboratory-level isolation on audit reporting | `Admin` can view only events belonging to their own `laboratoryId`; `System Admin` can view all events system-wide. |
| RESP-04 | Remain decoupled from emitting domains' critical execution paths | Emitting domains do not fail normal business actions if Audit Management is temporarily restarting. |

---

## 4. Actors and Permissions

| Actor | Allowed capabilities | Restrictions / conditions |
|---|---|---|
| **System Admin** | View and filter system-wide audit and monitoring reports across all laboratories and platform-level events. | Cannot modify or delete audit records. |
| **Admin** | View and filter laboratory-specific audit and monitoring reports for their own `laboratoryId` (when `ACTIVE`). | Strictly scoped to `actor.laboratoryId == auditRecord.laboratoryId`; cannot view other laboratories' logs or platform-level `System Admin` logs; blocked if `SUSPENDED`; cannot modify or delete audit records. |
| **Instructor** | *(None — no audit reporting access)* | Cannot view audit reports; their operational actions are audited automatically. |
| **Faculty** | *(None — no audit reporting access)* | Cannot view audit reports; their operational actions are audited automatically. |
| **Student** | *(None — no audit reporting access)* | Cannot view audit reports; their operational actions are audited automatically. |
| **Emitting Domains (System)** | Submit audit events (Identity, User Management, and future deferred domains). | Internal domain-to-domain interaction only; cannot alter or delete previously recorded events. |

---

## 5. Business Capabilities

| Capability ID | Functional area | Capability | Actor(s) | Purpose / outcome | Requirement ID |
|---|---|---|---|---|---|
| CAP-01 | Audit Event Ingestion | Log authentication event | System (Identity) | Persist login, logout, token refresh/revocation, and OTP events with actor, timestamp, and outcome. | REQ-6.8 (Authentication Logging) |
| CAP-02 | Audit Event Ingestion | Log authorization event | System (Identity / protected domains) | Persist role assignments, permission/policy changes, `SUSPENDED` blocks, and RBAC/ABAC denials. | REQ-6.8 (Authorization Logging) |
| CAP-03 | Audit Event Ingestion | Log activity event | System (User Management & future domains) | Persist operational lifecycle actions (user creation, updates, status changes, profile edits, lab creation). | REQ-6.8 (Activity Logging) |
| CAP-04 | Audit Reporting & Monitoring | View system-wide audit reports | System Admin | Query and review audit trails across all laboratories and platform events. | REQ-6.8 (Audit Reports) |
| CAP-05 | Audit Reporting & Monitoring | View lab-specific audit reports | Admin | Query and review audit trails restricted to the `Admin`'s assigned laboratory. | REQ-6.8 (Audit Reports) |

---

## 6. Business Rules

| Rule ID | Related capability | Rule | Applies to | Source |
|---|---|---|---|---|
| BR-01 | CAP-01–CAP-03 | Audit records must be append-only and immutable; no actor may update or delete recorded audit entries. | All actors | REQ-7 (Auditability), Blueprint |
| BR-02 | CAP-01–CAP-03 | Every audit event must carry a unique `eventId`, `eventType`, category (`AUTHENTICATION`, `AUTHORIZATION`, `ACTIVITY`), `actorId`, `laboratoryId` (nullable only for `System Admin`/platform events), outcome, and `occurredAt` timestamp. | All audit events | [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| BR-03 | CAP-01–CAP-03 | Ingestion must be idempotent by `eventId`: duplicate submissions of an already-recorded `eventId` must be acknowledged without creating duplicate entries. | System (Ingestion) | [ADR-005](../architecture/ADR/ADR-005-inter-service-communication-and-consistency.md), [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md) |
| BR-04 | CAP-01–CAP-03 | Emitting domains must guarantee zero lost audit logs for committed transactions via local transactional outbox delivery (with optional synchronous dispatch for critical security overrides). | Identity, User Management (and future domains) | [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md) |
| BR-05 | CAP-04, CAP-05 | `System Admin` may view all audit records across all laboratories; `Admin` must only view audit records matching their own `laboratoryId`. | `System Admin`, `Admin` | Blueprint, [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| BR-06 | CAP-05 | `SUSPENDED` `Admin` accounts, `Instructor`, `Faculty`, and `Student` accounts must be denied access to audit reports. | `Admin` (`SUSPENDED`), `Instructor`, `Faculty`, `Student` | [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md), Use Case Model (UC-35) |
| BR-07 | CAP-01–CAP-03 | Audit records must never store sensitive secrets such as plaintext passwords, raw OTP codes, or raw token strings. | All audit events | REQ-7 (Security) |

---

## 7. Business Concepts

| Concept | Business meaning | Owned by | Related concepts |
|---|---|---|---|
| **Audit Event** | Immutable, structured record of a security or operational occurrence (`AUTHENTICATION`, `AUTHORIZATION`, or `ACTIVITY`). | Audit Management | Event Category, Laboratory, Actor |
| **Event Category** | Classification of an audit event: `AUTHENTICATION`, `AUTHORIZATION`, or `ACTIVITY`. | Audit Management | Audit Event |
| **Idempotency Event Identifier (`eventId`)** | Globally unique identifier assigned by the emitting domain to ensure at-least-once delivery results in at-most-once persistence. | Audit Management (enforces uniqueness) | Audit Event |
| **Audit Report** | Filtered, read-only view of audit events scoped by laboratory (`Admin`) or system-wide (`System Admin`). | Audit Management | Audit Event, Laboratory |

---

## 8. Domain Workflows

### WF-01: Guaranteed Audit Event Ingestion

- **Trigger:** An emitting domain (Identity or User Management) commits a security or operational action (or records an auth/authz failure).
- **Actors:** Emitting Domain (System).
- **Preconditions:** Emitting domain has generated a unique `eventId` and structured event payload (with `laboratoryId` where applicable).
- **Main flow:**
  1. Emitting domain persists the business change and a pending audit record in the same local transaction (or dispatches synchronously for critical security overrides).
  2. Emitting domain delivers the audit event to Audit Management.
  3. Audit Management checks whether `eventId` has already been recorded.
  4. If new, Audit Management persists the immutable audit record and confirms receipt.
  5. Emitting domain marks its local outbox entry as sent.
- **Alternative flows:**
  - **Duplicate Delivery:** At step 3, if `eventId` already exists, Audit Management skips insertion and confirms receipt so the sender stops retrying.
  - **Temporary Unavailability:** If Audit Management is temporarily unreachable, the emitting domain retains the pending outbox entry and retries until confirmed.
- **Postconditions:** Exactly one immutable audit record exists for `eventId`.
- **Failure outcomes:** Malformed events missing required metadata (`eventId`, `eventType`, `occurredAt`) are rejected.
- **Related capabilities/rules:** CAP-01, CAP-02, CAP-03, BR-01, BR-02, BR-03, BR-04, BR-07.

```mermaid
sequenceDiagram
    participant Emitting as Emitting Domain (Identity / User Mgmt)
    participant Audit as Audit Management

    Emitting->>Emitting: Commit business action + pending outbox event (eventId)
    Emitting->>Audit: Deliver audit event (eventId, category, actorId, labId, details)
    Audit->>Audit: Check if eventId already exists
    alt eventId is new
        Audit->>Audit: Persist immutable audit record
        Audit-->>Emitting: Confirm receipt
    else eventId already exists
        Audit-->>Emitting: Confirm receipt (idempotent no-op)
    end
    Emitting->>Emitting: Mark outbox event as sent
```

### WF-02: View Audit Reports (System-Wide & Lab-Specific)

- **Trigger:** `System Admin` or `Admin` requests an audit or monitoring report (optionally filtered by date range, category, actor, or event type).
- **Actors:** `System Admin`, `Admin`.
- **Preconditions:** Actor is authenticated and `ACTIVE`.
- **Main flow:**
  1. Actor submits an audit report query with optional filters.
  2. Authorization validates actor role (`SYSTEM_ADMIN` or `ADMIN`), `ACTIVE` status, and laboratory scope.
  3. If actor is `Admin`, Audit Management restricts results to `laboratoryId == actor.laboratoryId`.
  4. If actor is `System Admin`, Audit Management returns matching records across all laboratories (and optional laboratory filter).
  5. Audit Management returns the read-only audit report.
- **Alternative flows:** None.
- **Postconditions:** Actor views authorized audit records; no audit data is modified.
- **Failure outcomes:** `SUSPENDED` `Admin` or non-admin roles (`Instructor`, `Faculty`, `Student`) are denied access and the denial is audited.
- **Related capabilities/rules:** CAP-04, CAP-05, BR-05, BR-06.

---

## 9. State Transitions

Audit records themselves are **immutable and append-only** (no lifecycle state transitions within Audit Management).

- *(Note: The `PENDING` -> `SENT` delivery state of outbox entries resides in each emitting domain's boundary per [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md), not inside Audit Management.)*

---

## 10. Domain Interactions

| Other domain | Information / capability needed | Interaction trigger | Expected business outcome | Ownership boundary |
|---|---|---|---|---|
| **Identity** | Receive authentication, OTP, role/policy, and authorization decision events | Login, logout, refresh, OTP events, role updates, access denials | Audit Management records immutable `AUTHENTICATION` and `AUTHORIZATION` events. | Identity emits events; Audit Management stores and reports them. |
| **Identity** | Validate token and RBAC/ABAC/status for report access | `System Admin` or `Admin` requests audit reports (WF-02) | Only `ACTIVE` `System Admin` or lab-scoped `Admin` can view reports. | Identity owns access evaluation; Audit Management enforces lab filter on its data. |
| **User Management** | Receive user and laboratory lifecycle events | User created, updated, suspended, reactivated, deactivated, profile edited, lab created | Audit Management records immutable `ACTIVITY` events. | User Management emits events; Audit Management stores and reports them. |
| **Deferred Domains (Future)** | Receive Inventory, Request, Approval, and Fine activity events | Future operational workflows | Audit Management records `ACTIVITY` events without structural changes. | Deferred domains emit events; Audit Management stores and reports them. |

---

## 11. Business Validation

| Validation ID | Capability / workflow | Condition to verify | Expected outcome if unmet |
|---|---|---|---|
| VAL-01 | CAP-01–CAP-03 / WF-01 | Audit event includes `eventId`, `eventType`, category, and `occurredAt`, and contains no raw secrets (passwords/OTPs/tokens). | Reject malformed event submission. |
| VAL-02 | CAP-04, CAP-05 / WF-02 | Requesting actor is `ACTIVE` and holds `SYSTEM_ADMIN` or `ADMIN` role. | Deny report access and log authorization denial. |
| VAL-03 | CAP-05 / WF-02 | If requesting actor is `ADMIN`, query scope is strictly constrained to `actor.laboratoryId`. | Ignore or reject any cross-laboratory filter override. |

---

## 12. Failure Scenarios

| Scenario ID | Related workflow | Failure condition | Expected business behavior | Recovery / next action |
|---|---|---|---|---|
| FAIL-01 | WF-01 | Audit Management is temporarily unavailable when an emitting domain commits an action | Emitting domain does not fail the user's business action; event remains queued in the emitting domain's local outbox. | Emitting domain's background poller retries delivery until Audit Management confirms receipt. |
| FAIL-02 | WF-01 | Network timeout causes emitting domain to retry delivery of an already-persisted `eventId` | Audit Management detects duplicate `eventId`, avoids duplicate insertion, and returns confirmation. | Emitting domain marks the outbox event as sent. |
| FAIL-03 | WF-02 | Non-admin or `SUSPENDED` `Admin` attempts to view audit reports | Request is denied and an `AUTHORIZATION` denial event is recorded. | Only `ACTIVE` `Admin` or `System Admin` may view reports. |

---

## 13. Requirement Traceability

| Requirement ID | Use-case ID | Capability ID | Rule / workflow IDs | ADR (if relevant) | Coverage |
|---|---|---|---|---|---|
| REQ-6.8 (Authentication Logging) | UC-33 | CAP-01 | BR-01, BR-02, BR-03, BR-04, BR-07, WF-01 | ADR-006 | Covered |
| REQ-6.8 (Authorization Logging) | UC-34 | CAP-02 | BR-01, BR-02, BR-03, BR-04, BR-07, WF-01 | ADR-004, ADR-006 | Covered |
| REQ-6.8 (Activity Logging) | UC-32 | CAP-03 | BR-01, BR-02, BR-03, BR-04, BR-07, WF-01 | ADR-006 | Covered |
| REQ-6.8 (Audit Reports) | UC-35 | CAP-04, CAP-05 | BR-05, BR-06, WF-02 | ADR-004, ADR-009 | Covered |

---

## 14. Open Questions

| Question ID | Question | Why it matters | Proposed options (if known) | Decision owner | Status |
|---|---|---|---|---|---|
| Q-01 | What retention period (if any) applies to audit records in the prototype? | Determines whether archiving or cleanup is needed later. | Retain indefinitely for prototype; evaluate archiving in future phases. | Project Owner | Open |
| Q-02 | Should `Admin` audit reports include summary analytics (e.g., counts of failed logins or denials) in Phase 1, or only filterable event logs? | Defines report query scope for Technical Design. | Filterable event log list in Phase 1; summary aggregations optional or deferred. | Project Owner | Open |

---

## 15. Result / Handoff to Technical Design

### Approved behaviors to implement
- Idempotent, append-only audit event ingestion (`CAP-01`–`CAP-03`, `WF-01`) supporting `AUTHENTICATION`, `AUTHORIZATION`, and `ACTIVITY` categories.
- Laboratory-scoped (`Admin`) and system-wide (`System Admin`) read-only audit reporting (`CAP-04`–`CAP-05`, `WF-02`).
- Business rules `BR-01`–`BR-07` ensuring immutability, secret-free payloads, zero lost logs via transactional outbox delivery (`ADR-006`), and multi-lab isolation (`ADR-009`).

### Technical questions to resolve later
- `audit_db` table/index design (`audit_events` with unique `event_id` and indexed `laboratory_id`, `category`, `occurred_at`).
- Internal ingestion endpoint security (service-to-service JWT forwarding vs. internal network trust) and pagination/filtering contract for `/api/v1/audit/**`.
- Outbox poller retry/backoff configuration in emitting services (`identity-service`, `user-service`).

### Deferred scope
- Audit events from Inventory, Request, Approval, and Fine Management (will plug into the same ingestion contract in later phases).
- External log shipping, SIEM integration, and long-term archival policies.

### Readiness
- **Status:** Ready (pending human review of Q-01–Q-02)
- **Blocking questions:** None
- **Approval:** Pending review

---

## Domain Expansion Validation Checklist

- [x] In-scope requirements and use cases are traceable.
- [x] Approved architecture boundaries and ADRs are respected.
- [x] Responsibilities of functional areas are distinct, even if implemented in one service.
- [x] Actor capabilities and restrictions are consistent with business rules.
- [x] Major workflows include preconditions, alternatives, and outcomes.
- [x] Relevant states and invalid transitions are defined.
- [x] Cross-domain ownership and interactions are explicit.
- [x] Failure behavior is defined without technical exception details.
- [x] Unknown rules are listed as open questions, not invented.
- [x] Deferred features are not expanded into implementation scope.
- [x] No APIs, schemas, classes, package layouts, or deployment topology are prescribed.
- [ ] Human approval is recorded before Technical Design begins.
