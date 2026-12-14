# User Management Domain Expansion

> **Purpose:** Define the approved business behavior of the **User Management Domain** before Technical Design. Describes **what the domain does and how it behaves**, not APIs, database schemas, classes, or deployment details.

## Document Control

| Field | Value |
|---|---|
| Domain | User Management |
| Status | Draft |
| Version | 0.1 |
| Scope | Current prototype (Phase 1) |
| Source requirements | [requirements.md](../requirement/requirements.md) (Sections 6.3, 7, 8) |
| Use-case model | [use-case-model.md](../architecture/use-case-model.md) (UC-09 through UC-14) |
| Architecture blueprint | [architecture-blueprint.md](../architecture/architecture-blueprint.md) (Domain 3) |
| Applicable ADRs | [ADR-001](../architecture/ADR/ADR-001-service-granularity.md), [ADR-002](../architecture/ADR/ADR-002-database-ownership-pattern.md), [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md), [ADR-005](../architecture/ADR/ADR-005-inter-service-communication-and-consistency.md), [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md), [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md), [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| Owner / reviewer | Project Owner / Architect |

---

## 1. Domain Overview

- **Purpose:** Manage the lifecycle, profile information, account status (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`), and laboratory associations of all users in the Lab Management System.
- **Business context:** Self-registration is not permitted in the Lab Management System; all human user accounts are provisioned by administrators (`System Admin` creates/removes `Admin` accounts; `Admin` creates and manages `Instructor`, `Faculty`, and `Student` accounts within their laboratory). Furthermore, the system must support single-laboratory operation today while remaining ready for multi-laboratory isolation (`laboratoryId`), and must protect the seeded `System Admin` account from accidental suspension or deactivation.
- **Outcome:** Accurate, laboratory-scoped user directory and lifecycle state (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`) that serves as the authoritative source of user status and profile data for Identity and Audit Management.
- **Functional areas:**
  1. **User Lifecycle Administration:** Administrator-driven user creation, viewing, updating, suspension, reactivation, and deactivation.
  2. **Self-Service Profile Management:** Authenticated human users viewing and updating their own profile details (subject to `ACTIVE` status).
  3. **Laboratory Association Management:** Platform-level laboratory management (`System Admin`) and user-to-laboratory scoping.

---

## 2. Domain Scope

### 2.1 Included

| Functional area | Function | Brief description | Phase |
|---|---|---|---|
| User Lifecycle Administration | Create User | Administrator-driven creation of user accounts (`System Admin` -> `Admin`; `Admin` -> `Instructor`, `Faculty`, `Student` in own lab), triggering initial credential provisioning in Identity. | Current |
| User Lifecycle Administration | Update User | Modify administrative user account details within the actor's authority and laboratory scope. | Current |
| User Lifecycle Administration | View Users | List and view user account details (`System Admin` across all labs; `Admin` scoped to own laboratory). | Current |
| User Lifecycle Administration | Suspend User | Transition an `ACTIVE` user account to `SUSPENDED` (and reactivate back to `ACTIVE` when appropriate). | Current |
| User Lifecycle Administration | Deactivate User | Transition a user account to `DEACTIVATED`, permanently/indefinitely blocking authentication and triggering token revocation. | Current |
| User Lifecycle Administration | System Admin Bootstrap Profile | Idempotently seed the non-real `System Admin` record on startup with `ACTIVE` status locked and no laboratory association. | Current |
| Self-Service Profile Management | View Own Profile | Allow any authenticated human user (`ACTIVE` or `SUSPENDED`) to view their own profile and account status. | Current |
| Self-Service Profile Management | Update Own Profile | Allow `ACTIVE` authenticated human users to update permitted self-service profile fields (`SUSPENDED` users are blocked). | Current |
| Laboratory Association Management | Manage Laboratories | Allow `System Admin` to create and manage laboratory instances (single default lab initially, multi-lab ready). | Current |

### 2.2 Excluded

| Exclusion | Responsible domain or reason |
|---|---|
| Self-registration | Explicitly excluded; user creation is administrator-driven |
| Password hashing, temporary password generation, tokens, and OTPs | Identity Domain |
| Role definitions, permission definitions, and RBAC/ABAC policy evaluation | Identity Domain |
| Audit log persistence and audit reporting | Audit Management Domain |
| Borrowing history, fine history, and inventory associations | Deferred domains (Request, Fine, Inventory Management) |

### 2.3 Boundaries

- **Owns:**
  - User account records, user profile attributes, and authoritative account status (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`).
  - Laboratory records and user-to-laboratory associations (`laboratoryId`).
- **Does not own:**
  - Authentication credentials, password hashes, tokens, or OTPs (owned by **Identity**).
  - Roles, permissions, and authorization policies (owned by **Identity**).
  - Audit trails (owned by **Audit Management**).

---

## 3. Responsibilities

- **Overall responsibility:** Maintain the authoritative directory of laboratory users, their `ACTIVE`/`SUSPENDED`/`DEACTIVATED` lifecycle states, their self-service profile data, and their laboratory associations.

| Responsibility ID | Responsibility | Expected outcome |
|---|---|---|
| RESP-01 | Support administrator-driven user creation within strict actor and laboratory boundaries | Only authorized administrators can onboard new users, and each user is bound to a valid laboratory (except `System Admin`). |
| RESP-02 | Maintain authoritative account statuses (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`) | Identity and all protected domains receive accurate live status for access enforcement. |
| RESP-03 | Enforce `System Admin` lifecycle exemptions | The root platform account cannot be suspended, deactivated, deleted, or self-edited. |
| RESP-04 | Provide self-service profile viewing and `ACTIVE`-only profile updates | Users can inspect their own status and keep profile details current when `ACTIVE`. |
| RESP-05 | Manage laboratory records and enforce multi-laboratory user isolation | `Admin` operations are strictly isolated to their assigned laboratory; `System Admin` retains system-wide visibility. |
| RESP-06 | Emit user and laboratory lifecycle events to Audit Management | All user creations, updates, status transitions, profile edits, and lab changes are auditable. |

---

## 4. Actors and Permissions

| Actor | Allowed capabilities | Restrictions / conditions |
|---|---|---|
| **System Admin** | Create and manage laboratory records; create, view, update, suspend, reactivate, and deactivate/remove `Admin` accounts across all laboratories; view users system-wide. | Non-real platform account; cannot be suspended, deactivated, or deleted; does not perform self-service profile management; typically manages `Admin` accounts rather than lab-level `Student`/`Faculty` accounts (unless viewing system-wide). |
| **Admin** | Create, view, update, suspend, reactivate, and deactivate `Instructor`, `Faculty`, and `Student` accounts within their own laboratory; view and update own profile (when `ACTIVE`). | Strictly scoped to `actor.laboratoryId == targetUser.laboratoryId`; cannot manage `System Admin` or other `Admin` accounts; if `SUSPENDED`, may only view own profile (all user management and profile edits blocked). |
| **Instructor** | View own profile (`ACTIVE` or `SUSPENDED`); update own profile (`ACTIVE` only). | Cannot view, create, update, suspend, or deactivate other users. |
| **Faculty** | View own profile (`ACTIVE` or `SUSPENDED`); update own profile (`ACTIVE` only). | Cannot view, create, update, suspend, or deactivate other users. |
| **Student** | View own profile (`ACTIVE` or `SUSPENDED`); update own profile (`ACTIVE` only). | Cannot view, create, update, suspend, or deactivate other users. |

---

## 5. Business Capabilities

| Capability ID | Functional area | Capability | Actor(s) | Purpose / outcome | Requirement ID |
|---|---|---|---|---|---|
| CAP-01 | User Lifecycle Administration | Create user account | System Admin, Admin | Provision a new user record, associate a laboratory, and trigger credential/role setup in Identity. | REQ-6.3 (Create Users) |
| CAP-02 | User Lifecycle Administration | Update user account | System Admin, Admin | Modify administrative details of an existing user within authority and lab scope. | REQ-6.3 (Update Users) |
| CAP-03 | User Lifecycle Administration | View user accounts | System Admin, Admin | Retrieve user directory or individual user details scoped by authority and laboratory. | REQ-6.3 (View Users) |
| CAP-04 | User Lifecycle Administration | Suspend / reactivate user account | System Admin, Admin | Temporarily restrict (`SUSPENDED`) or restore (`ACTIVE`) a user's operational access. | REQ-6.3 (Suspend Users) |
| CAP-05 | User Lifecycle Administration | Deactivate user account | System Admin, Admin | Permanently/indefinitely disable a user account (`DEACTIVATED`) and trigger session revocation. | REQ-6.3 (Deactivate Users) |
| CAP-06 | Self-Service Profile Management | View own profile | Admin, Instructor, Faculty, Student | Allow an authenticated human user to inspect their profile and current account status. | REQ-6.3 (Profile Management) |
| CAP-07 | Self-Service Profile Management | Update own profile | Admin, Instructor, Faculty, Student | Allow an `ACTIVE` user to update permitted self-service profile fields. | REQ-6.3 (Profile Management) |
| CAP-08 | Laboratory Association Management | Manage laboratories | System Admin | Create and view laboratory instances to support single-lab and future multi-lab isolation. | Blueprint, ADR-009 |
| CAP-09 | User Lifecycle Administration | Provide live user status/context | System (queried by Identity) | Supply authoritative `status` and `laboratoryId` for login, token refresh, and password reset checks. | REQ-6.1, REQ-6.3, ADR-003 |

---

## 6. Business Rules

| Rule ID | Related capability | Rule | Applies to | Source |
|---|---|---|---|---|
| BR-01 | CAP-01 | Self-registration is prohibited; every user account must be created by an authorized administrator (`System Admin` for `Admin`; `Admin` for `Instructor`, `Faculty`, `Student`). | All human users | Blueprint, [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) |
| BR-02 | CAP-01 | Newly created human user accounts must start in `ACTIVE` status, be assigned to a valid laboratory, and trigger temporary credential provisioning in Identity (`must_change_password = true`). | `Admin`, `Instructor`, `Faculty`, `Student` | Blueprint, [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| BR-03 | CAP-01–CAP-05 | `Admin` must only create, view, update, suspend, or deactivate users belonging to their own `laboratoryId`, and must never manage `Admin` or `System Admin` accounts. | `Admin` | Blueprint, [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| BR-04 | CAP-04, CAP-05 | `System Admin` status is permanently locked to `ACTIVE` and must never be suspended, deactivated, or deleted. | `System Admin` | [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md) |
| BR-05 | CAP-06, CAP-07 | `SUSPENDED` users may view their own profile (`CAP-06`) but must be blocked from updating their own profile (`CAP-07`) or performing any user administration actions. | `SUSPENDED` users | [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md) |
| BR-06 | CAP-05 | Deactivating a user (`DEACTIVATED`) must revoke all active sessions/refresh tokens in Identity and block future authentication. | `Admin`, `Instructor`, `Faculty`, `Student` | Blueprint, [ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md) |
| BR-07 | CAP-04, CAP-05 | A user cannot suspend or deactivate their own account. | `System Admin`, `Admin` | Blueprint (implicit administrative safety) |
| BR-08 | CAP-08 | Every human user must be associated with a `laboratoryId`; `System Admin` has `laboratoryId = null` to reflect system-wide platform scope. | All users | [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |

### Cross-functional rules

- **Auditability:** All user creation, update, suspension, reactivation, deactivation, profile update, and laboratory creation actions must emit audit events to Audit Management ([ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md)).
- **Status Consistency:** User Management is the single source of truth for `ACTIVE`, `SUSPENDED`, and `DEACTIVATED` statuses; Identity queries User Management during login, refresh, and password reset ([ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md), [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md)).

---

## 7. Business Concepts

| Concept | Business meaning | Owned by | Related concepts |
|---|---|---|---|
| **User Account** | Core administrative identity record representing a person or the platform `System Admin`, including status and laboratory association. | User Management | Account Status, User Profile, Laboratory |
| **Account Status** | Operational eligibility state of a user: `ACTIVE`, `SUSPENDED`, or `DEACTIVATED`. | User Management | User Account, Access Token |
| **User Profile** | Personal and contact details of a human user that can be viewed and (when `ACTIVE`) updated by the user. | User Management | User Account |
| **Laboratory** | Logical organizational unit representing a college laboratory instance used to isolate users, operations, and audit data. | User Management | User Account, Audit Record |

---

## 8. Domain Workflows

### WF-01: Administrator-Driven User Creation

- **Trigger:** `System Admin` creates an `Admin`, or an `Admin` creates an `Instructor`, `Faculty`, or `Student`.
- **Actors:** `System Admin` or `Admin`.
- **Preconditions:** Acting administrator is authenticated and `ACTIVE`; target laboratory exists.
- **Main flow:**
  1. Administrator submits new user details, target role, and (for `System Admin`) target `laboratoryId` (for `Admin`, `laboratoryId` is forced to the actor's own laboratory).
  2. Authorization validates actor permission, `ACTIVE` status, and laboratory/role hierarchy rules.
  3. User Management validates uniqueness of user identifier (e.g., email) and creates the user record in `ACTIVE` state.
  4. User Management coordinates with Identity to provision temporary credentials (`must_change_password = true`) and assign the single role.
  5. User Management receives the temporary password once from Identity and returns it to the administrator for offline handoff.
  6. User Management emits a user-created audit event to Audit Management.
- **Alternative flows:** None (self-registration is not supported).
- **Postconditions:** User account exists in `ACTIVE` state; Identity holds temporary credentials and role; administrator has the temporary password for handoff.
- **Failure outcomes:** Duplicate identifier, unauthorized role target, cross-lab violation, or Identity provisioning failure aborts creation cleanly (with compensating cleanup if needed per ADR-005) so no partial orphan user remains.
- **Related capabilities/rules:** CAP-01, BR-01, BR-02, BR-03, BR-08.

```mermaid
sequenceDiagram
    actor Admin
    participant UserMgmt as User Management
    participant Identity
    participant Audit as Audit Management

    Admin->>UserMgmt: Create user (details, role, lab)
    UserMgmt->>UserMgmt: Validate authority, lab scope & uniqueness
    UserMgmt->>UserMgmt: Persist user (status = ACTIVE)
    UserMgmt->>Identity: Provision temporary credentials & assign role
    alt Identity provisioning fails
        UserMgmt->>UserMgmt: Compensate / roll back user creation
        UserMgmt-->>Admin: Reject creation
    else Success
        Identity-->>UserMgmt: Return one-time temporary password
        UserMgmt->>Audit: Emit user-created event
        UserMgmt-->>Admin: Return user & temporary password
    end
```

### WF-02: Suspend or Reactivate User

- **Trigger:** `System Admin` (for `Admin`) or `Admin` (for lab staff/borrowers) suspends or reactivates a user.
- **Actors:** `System Admin`, `Admin`.
- **Preconditions:** Acting administrator is `ACTIVE`; target user is not `System Admin` and not the acting user themselves.
- **Main flow:**
  1. Administrator requests status change (`ACTIVE` -> `SUSPENDED` or `SUSPENDED` -> `ACTIVE`).
  2. Authorization verifies `ACTIVE` actor status, role authority, and matching `laboratoryId` (for `Admin`).
  3. User Management updates the account status.
  4. User Management emits a status-change audit event to Audit Management.
- **Alternative flows:** Existing access tokens for a newly suspended user remain valid only until their short TTL expires or the next token refresh reflects `SUSPENDED`.
- **Postconditions:** User status is updated; if `SUSPENDED`, user can still log in, refresh, logout, reset password, and view profile, but is blocked from mutating/operational actions.
- **Failure outcomes:** Attempting to suspend `System Admin`, self, a `DEACTIVATED` user, or a user in another lab is rejected.
- **Related capabilities/rules:** CAP-04, BR-03, BR-04, BR-07.

### WF-03: Deactivate User

- **Trigger:** `System Admin` or `Admin` permanently/indefinitely deactivates a user account.
- **Actors:** `System Admin`, `Admin`.
- **Preconditions:** Acting administrator is `ACTIVE`; target user is not `System Admin` and not self.
- **Main flow:**
  1. Administrator requests account deactivation.
  2. Authorization verifies `ACTIVE` actor status, role authority, and matching `laboratoryId` (for `Admin`).
  3. User Management transitions the user's status to `DEACTIVATED`.
  4. User Management notifies Identity to revoke all active refresh tokens for the user.
  5. User Management emits a user-deactivated audit event to Audit Management.
- **Alternative flows:** None.
- **Postconditions:** User is `DEACTIVATED`, all refresh tokens are revoked, and future login/refresh/password-reset attempts are blocked.
- **Failure outcomes:** Attempting to deactivate `System Admin`, self, or an out-of-scope user is rejected.
- **Related capabilities/rules:** CAP-05, BR-03, BR-04, BR-06, BR-07.

### WF-04: Self-Service Profile View & Update

- **Trigger:** Authenticated human user views or edits their own profile.
- **Actors:** `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** User is authenticated and not `DEACTIVATED`.
- **Main flow (View):**
  1. User requests own profile.
  2. Authorization verifies `isSelf` (`targetUserId == actorId`) and allows both `ACTIVE` and `SUSPENDED` users.
  3. User Management returns profile attributes and current account status.
- **Main flow (Update):**
  1. User submits updated profile fields.
  2. Authorization verifies `isSelf` and enforces `status == ACTIVE` (blocking `SUSPENDED` users).
  3. User Management validates and persists allowed profile changes.
  4. User Management emits a profile-updated audit event.
- **Alternative flows:** None.
- **Postconditions:** Profile reflects updated details (on `ACTIVE` update).
- **Failure outcomes:** `SUSPENDED` users attempting to update their profile are rejected; attempts to edit restricted administrative fields (like `role`, `status`, or `laboratoryId`) via self-service are rejected.
- **Related capabilities/rules:** CAP-06, CAP-07, BR-05.

---

## 9. State Transitions

### Account Status Lifecycle

| Concept | Current state | Event / condition | Next state | Allowed actor | Related rule |
|---|---|---|---|---|---|
| User Account | *(None)* | Administrator creates user | `ACTIVE` | `System Admin`, `Admin` | BR-01, BR-02 |
| User Account | `ACTIVE` | Administrator suspends user | `SUSPENDED` | `System Admin`, `Admin` | BR-03, BR-04, BR-07 |
| User Account | `SUSPENDED` | Administrator reactivates user | `ACTIVE` | `System Admin`, `Admin` | BR-03 |
| User Account | `ACTIVE` | Administrator deactivates user | `DEACTIVATED` | `System Admin`, `Admin` | BR-03, BR-04, BR-06, BR-07 |
| User Account | `SUSPENDED` | Administrator deactivates user | `DEACTIVATED` | `System Admin`, `Admin` | BR-03, BR-04, BR-06, BR-07 |

- **Invalid transitions:**
  - `DEACTIVATED` -> `ACTIVE` or `SUSPENDED` (deactivation is permanent/indefinite unless an explicit reactivation rule is approved later).
  - Any transition away from `ACTIVE` for `System Admin`.
  - Self-suspension or self-deactivation by any actor.
- **Unresolved states:** Whether `DEACTIVATED` accounts can ever be restored by `System Admin` (recorded in Section 14).

---

## 10. Domain Interactions

| Other domain | Information / capability needed | Interaction trigger | Expected business outcome | Ownership boundary |
|---|---|---|---|---|
| **Identity** | Provision temporary credentials & assign role | User created (WF-01) | Identity creates credentials with `must_change_password = true` and assigns single role. | User Management owns user record; Identity owns credentials and role. |
| **Identity** | Revoke all active refresh tokens | User deactivated (WF-03) | All active sessions for the deactivated user are terminated. | User Management owns `DEACTIVATED` state; Identity owns token revocation. |
| **Identity** | Supply live `status` and `laboratoryId` | Login, token refresh, or password reset in Identity | Identity enforces `DEACTIVATED` blocks and embeds live `status` and `laboratoryId` in tokens. | User Management is source of truth for status and lab association. |
| **Audit Management** | Record user and laboratory lifecycle events | Create, update, suspend, reactivate, deactivate, profile edit, lab creation | Audit Management persists immutable activity records. | User Management emits events; Audit Management owns audit logs. |

---

## 11. Business Validation

| Validation ID | Capability / workflow | Condition to verify | Expected outcome if unmet |
|---|---|---|---|
| VAL-01 | CAP-01 / WF-01 | User identifier (e.g., email) is unique and target laboratory exists. | Reject user creation. |
| VAL-02 | CAP-01–CAP-05 | `Admin` target user belongs to `Admin`'s own `laboratoryId` and target role is `INSTRUCTOR`, `FACULTY`, or `STUDENT`. | Reject action and emit authorization denial. |
| VAL-03 | CAP-04, CAP-05 | Target user is not `System Admin` and not the acting administrator. | Reject status transition. |
| VAL-04 | CAP-07 / WF-04 | Acting user status is `ACTIVE` and only permitted profile fields are modified. | Reject profile update (`SUSPENDED` or invalid field mutation). |

---

## 12. Failure Scenarios

| Scenario ID | Related workflow | Failure condition | Expected business behavior | Recovery / next action |
|---|---|---|---|---|
| FAIL-01 | WF-01 | Identity credential provisioning fails after user record is created | User Management compensates by rolling back/removing the partial user record so no orphan user exists without credentials. | Administrator retries user creation. |
| FAIL-02 | WF-03 | Identity is temporarily unreachable when revoking tokens for a deactivated user | User remains `DEACTIVATED` in User Management (blocking future login/refresh); token revocation is retried or handled safely. | Retry token revocation; short-lived access tokens expire naturally. |
| FAIL-03 | WF-01–WF-04 | Audit Management is temporarily unavailable | Business change commits with a queued audit outbox record (per ADR-006). | Background delivery retries until Audit Management confirms receipt. |

---

## 13. Requirement Traceability

| Requirement ID | Use-case ID | Capability ID | Rule / workflow IDs | ADR (if relevant) | Coverage |
|---|---|---|---|---|---|
| REQ-6.3 (Create Users) | UC-09 | CAP-01 | BR-01, BR-02, BR-03, BR-08, WF-01 | ADR-005, ADR-007, ADR-009 | Covered |
| REQ-6.3 (Update Users) | UC-10 | CAP-02 | BR-03 | ADR-009 | Covered |
| REQ-6.3 (View Users) | UC-11 | CAP-03 | BR-03, BR-08 | ADR-009 | Covered |
| REQ-6.3 (Suspend Users) | UC-12 | CAP-04 | BR-03, BR-04, BR-07, WF-02 | ADR-004, ADR-008 | Covered |
| REQ-6.3 (Deactivate Users) | UC-13 | CAP-05 | BR-03, BR-04, BR-06, BR-07, WF-03 | ADR-003, ADR-008 | Covered |
| REQ-6.3 (Profile Management) | UC-14 | CAP-06, CAP-07 | BR-05, WF-04 | ADR-004 | Covered |
| Blueprint / Multi-Lab | — | CAP-08 | BR-08 | ADR-009 | Covered |
| REQ-6.1 / Status Lookup | UC-01, UC-03 | CAP-09 | BR-06 | ADR-003, ADR-007 | Covered |

---

## 14. Open Questions

| Question ID | Question | Why it matters | Proposed options (if known) | Decision owner | Status |
|---|---|---|---|---|---|
| Q-01 | Which exact profile fields are editable by a user via self-service (CAP-07) versus editable only by an `Admin` (CAP-02)? | Prevents unauthorized self-mutation of academic/administrative attributes. | Self-editable: display name, phone; Admin-only: email, role, status, laboratoryId. | Project Owner | Open |
| Q-02 | Can a `DEACTIVATED` account ever be reactivated, or is deactivation strictly permanent? | Determines whether `DEACTIVATED` -> `ACTIVE` should remain an invalid transition. | Strictly permanent (current assumption) vs. `System Admin`-only reactivation. | Project Owner | Open |
| Q-03 | When `System Admin` removes an `Admin` account, should it be deactivated (`DEACTIVATED`) rather than hard-deleted to preserve audit history? | Preserves referential/audit integrity across domains. | Soft-deactivation (`DEACTIVATED`) rather than hard delete. | Project Owner | Open |

---

## 15. Result / Handoff to Technical Design

### Approved behaviors to implement
- Administrator-driven user lifecycle (`CAP-01`–`CAP-05`), self-service profile management (`CAP-06`–`CAP-07`), laboratory management (`CAP-08`), and live status lookup (`CAP-09`).
- Business rules `BR-01`–`BR-08`, workflows `WF-01`–`WF-04`, and `ACTIVE`/`SUSPENDED`/`DEACTIVATED` state transitions.
- Compensating rollback coordination with Identity during user creation (`ADR-005`) and guaranteed audit emission (`ADR-006`).

### Technical questions to resolve later
- `user_db` schema design (`users`, `laboratories`, `audit_outbox`, `processed_idempotency_keys`) and Flyway migrations.
- REST API contracts for `/users/**` and `/admin/labs/**`, plus internal lookup/sync contracts with Identity.
- Environment-variable seeding mechanism for `System Admin` and default laboratory on startup (`ADR-008`, `ADR-009`).

### Deferred scope
- Self-registration.
- User borrowing/fine history views (dependent on deferred Request and Fine domains).
- Multi-laboratory transfer workflows for users moving between labs.

### Readiness
- **Status:** Ready (pending human review of Q-01–Q-03)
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
