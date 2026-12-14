# Identity Domain Expansion

> **Purpose:** Define the approved business behavior of the **Identity Domain** (Authentication, Authorization, and OTP Management) before Technical Design. Describes **what the domain does and how it behaves**, not APIs, database schemas, classes, or deployment details.

## Document Control

| Field | Value |
|---|---|
| Domain | Identity (Authentication, Authorization, OTP Management) |
| Status | Draft |
| Version | 0.1 |
| Scope | Current prototype (Phase 1) |
| Source requirements | [requirements.md](../requirement/requirements.md) (Sections 6.1, 6.2, 6.4, 7, 8) |
| Use-case model | [use-case-model.md](../architecture/use-case-model.md) (UC-01 through UC-08, UC-15 through UC-17) |
| Architecture blueprint | [architecture-blueprint.md](../architecture/architecture-blueprint.md) (Domains 1 & 2) |
| Applicable ADRs | [ADR-001](../architecture/ADR/ADR-001-service-granularity.md), [ADR-002](../architecture/ADR/ADR-002-database-ownership-pattern.md), [ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md), [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md), [ADR-005](../architecture/ADR/ADR-005-inter-service-communication-and-consistency.md), [ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md), [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md), [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| Owner / reviewer | Project Owner / Architect |

---

## 1. Domain Overview

- **Purpose:** Verify user identities, manage authenticated sessions and tokens, govern one-time password (OTP) verification for initial onboarding and password recovery, and enforce Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) across the Lab Management System.
- **Business context:** Laboratory operations involve distinct actors (`System Admin`, `Admin`, `Instructor`, `Faculty`, `Student`) with strict operational boundaries, laboratory-scoped access, and account status restrictions (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`). Per ADR-001, the three tightly coupled security domains (`Authentication`, `OTP Management`, and `Authorization`) are consolidated into the Identity domain boundary so identity verification, role/status resolution, and token issuance occur cohesively while keeping internal functional areas distinct.
- **Outcome:** Only verified, active-or-eligible users can establish authenticated sessions; newly created users must complete OTP-verified password setup before accessing operational features; every protected action is evaluated against RBAC, ABAC, and account status rules; and all security-relevant events are reliably recorded.
- **Functional areas:**
  1. **Authentication:** Credential verification, login, logout, access/refresh token issuance, token refresh with rotation, token validation, and System Admin bootstrap authentication.
  2. **OTP Management:** OTP generation, verification, attempt limiting, and expiry strictly for first-time login verification and password reset verification.
  3. **Authorization:** Role assignment (one role per user), permission and ABAC policy management, and RBAC/ABAC/account-status access evaluation.

---

## 2. Domain Scope

### 2.1 Included

| Functional area | Function | Brief description | Phase |
|---|---|---|---|
| Authentication | Login | Authenticate credentials against identity state and live account status; issue full session tokens or a scoped pre-auth token if first-time password change is required. | Current |
| Authentication | System Admin Bootstrap Auth | Idempotently initialize the non-real `System Admin` identity from environment configuration and authenticate it via standard login, exempt from first-time OTP/password-change. | Current |
| Authentication | Logout | End an active session by invalidating the user's active refresh token. | Current |
| Authentication | Refresh Access Token | Validate an active refresh token, re-verify live user status, rotate the refresh token, and issue a new access/refresh token pair. | Current |
| Authentication | Validate Token | Verify token authenticity, signature, expiration, and scope for incoming protected requests. | Current |
| Authentication | Token Revocation | Revoke active refresh tokens on logout, password reset, or account deactivation. | Current |
| Authentication | Initial Credential Provisioning | Generate a temporary password and mark a newly created user as requiring first-time password change. | Current |
| OTP Management | Generate OTP | Generate a time-limited OTP strictly for first-time login verification or password reset verification, exposed via internal/dev-friendly channels. | Current |
| OTP Management | Verify OTP | Validate a submitted OTP against purpose, expiry, and attempt limits. | Current |
| OTP Management | Expire OTP | Automatically invalidate expired or exhausted OTPs so they cannot be reused. | Current |
| Authorization | Assign Role | Assign a single role (`SYSTEM_ADMIN`, `ADMIN`, `INSTRUCTOR`, `FACULTY`, `STUDENT`) to a user. | Current |
| Authorization | Manage Permissions & Policies | Maintain role-to-permission mappings and ABAC policy rules. | Current |
| Authorization | Validate Permission (RBAC/ABAC/Status) | Evaluate role permissions, contextual attributes (`laboratoryId`, `isSelf`, `accountStatus`, etc.), and `SUSPENDED` restrictions before protected actions execute. | Current |

### 2.2 Excluded

| Exclusion | Responsible domain or reason |
|---|---|
| User account creation, profile data, and `ACTIVE`/`SUSPENDED`/`DEACTIVATED` lifecycle management | User Management Domain |
| Laboratory creation and laboratory master records | User Management Domain |
| Persistent storage and querying of audit logs and audit reports | Audit Management Domain |
| Multi-Factor Authentication (MFA), OAuth2, OpenID Connect, SSO | Explicitly excluded in [requirements.md](../requirement/requirements.md) (Section 3) |
| External Email, SMS, or WhatsApp OTP delivery | Explicitly excluded; OTPs are exposed via internal/dev-friendly mechanisms |
| Multiple roles per user | Explicitly excluded in current version ([requirements.md](../requirement/requirements.md) Section 8) |
| Self-registration | Explicitly excluded; user creation is administrator-driven |
| OTP for regular login, component issuance, or authorization | Explicitly excluded by [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) |
| Inventory, Request, Approval, and Fine business rules | Deferred phases |

### 2.3 Boundaries

- **Owns:**
  - Authentication credentials (password hashes), `must_change_password` flag, and session/refresh token state.
  - Access token claims (`userId`, `role`, `laboratoryId`, `status`) and pre-auth token scope.
  - OTP records, purpose (`FIRST_LOGIN`, `PASSWORD_RESET`), expiry, and verification attempt counters.
  - Roles, permissions, single-role-per-user assignments, and ABAC policy definitions/evaluation rules.
- **Does not own:**
  - User profile attributes (name, contact details), account status transitions (`ACTIVE` / `SUSPENDED` / `DEACTIVATED`), or laboratory master records (owned by **User Management**).
  - Audit log storage or audit reporting views (owned by **Audit Management**).
  - Domain-specific business logic in Inventory, Request, Approval, or Fine Management.

---

## 3. Responsibilities

- **Overall responsibility:** Ensure that only authenticated users with valid, non-deactivated accounts can hold sessions, that newly onboarded users complete OTP-verified password setup before gaining operational access, and that every protected action is authorized according to RBAC, ABAC, and account status rules.

| Responsibility ID | Responsibility | Expected outcome |
|---|---|---|
| RESP-01 | Authenticate user credentials and verify account eligibility (`ACTIVE` or `SUSPENDED`) | Authenticated session established for eligible users; `DEACTIVATED` users blocked. |
| RESP-02 | Manage access and refresh token lifecycle including rotation and logout revocation | Short-lived access tokens and stateful refresh tokens remain valid only for active sessions. |
| RESP-03 | Enforce first-time login OTP verification and mandatory password change | Newly created users cannot access operational capabilities until temporary credentials are replaced with OTP verification. |
| RESP-04 | Support OTP-verified password reset for eligible users (`ACTIVE`, `SUSPENDED`) | Users can recover access without altering their account status (`SUSPENDED` remains `SUSPENDED`). |
| RESP-05 | Manage roles, permissions, and ABAC policy rules (one role per user) | Clear, consistent access definitions aligned with laboratory hierarchy and multi-lab isolation. |
| RESP-06 | Evaluate RBAC, ABAC, and `SUSPENDED` operational restrictions | Protected operations are permitted only when role, contextual attributes, and `ACTIVE` status allow them. |
| RESP-07 | Emit authentication, OTP, and authorization audit events | Every login, logout, token refresh, OTP event, role/policy change, and access decision is reliably traceable. |

---

## 4. Actors and Permissions

> Describes **allowed business actions** within the Identity domain.

| Actor | Allowed capabilities | Restrictions / conditions |
|---|---|---|
| **System Admin** | Authenticate via standard login; refresh token; logout; assign `ADMIN` role to newly created `Admin` accounts; manage platform-level roles, permissions, and ABAC policies; view authorization configurations across all laboratories. | Non-real platform account; `ACTIVE` status is locked; exempt from first-time login OTP/password change and password reset; cannot be suspended, deactivated, or assigned a different role. |
| **Admin** | Authenticate; refresh token; logout; complete first-time login OTP/password change; reset own password via OTP; assign roles (`INSTRUCTOR`, `FACULTY`, `STUDENT`) to users within own laboratory; manage/view lab-relevant permissions within approved policy boundaries. | Scoped strictly to own `laboratoryId` (ABAC); cannot assign `SYSTEM_ADMIN` or `ADMIN` roles; if `SUSPENDED`, restricted to login, refresh, logout, and password reset only. |
| **Instructor** | Authenticate; refresh token; logout; complete first-time login OTP/password change; reset own password via OTP. | Cannot assign roles or manage permissions; if `SUSPENDED`, restricted to login, refresh, logout, and password reset only. |
| **Faculty** | Authenticate; refresh token; logout; complete first-time login OTP/password change; reset own password via OTP. | Cannot assign roles or manage permissions; if `SUSPENDED`, restricted to login, refresh, logout, and password reset only. |
| **Student** | Authenticate; refresh token; logout; complete first-time login OTP/password change; reset own password via OTP. | Cannot assign roles or manage permissions; if `SUSPENDED`, restricted to login, refresh, logout, and password reset only. |

---

## 5. Business Capabilities

| Capability ID | Functional area | Capability | Actor(s) | Purpose / outcome | Requirement ID |
|---|---|---|---|---|---|
| CAP-01 | Authentication | Authenticate user (Login) | System Admin, Admin, Instructor, Faculty, Student | Verify credentials and live account status; issue access + refresh tokens or pre-auth token if password change is required. | REQ-6.1 (Login, JWT Access Tokens) |
| CAP-02 | Authentication | End session (Logout) | System Admin, Admin, Instructor, Faculty, Student | Invalidate the active refresh token for the user's session. | REQ-6.1 (Logout, Token Revocation) |
| CAP-03 | Authentication | Refresh access token | System Admin, Admin, Instructor, Faculty, Student | Exchange a valid refresh token for a rotated refresh token and new access token reflecting live account status. | REQ-6.1 (Refresh Tokens, JWT Access Tokens) |
| CAP-04 | Authentication | Validate access token | System (all protected requests) | Verify token signature, expiration, and scope before authorization evaluation. | REQ-6.1 (Token Validation) |
| CAP-05 | Authentication | Revoke active tokens | System Admin, Admin, System (on logout/reset/deactivation) | Invalidate one or all active refresh tokens for a user. | REQ-6.1 (Token Revocation) |
| CAP-06 | Authentication | Provision initial credentials | System (triggered by User Creation) | Generate temporary credentials and require first-time password change for new human accounts. | REQ-6.1, REQ-6.3 |
| CAP-07 | OTP Management | Generate OTP | Admin, Instructor, Faculty, Student (via system flow) | Create a time-limited OTP for `FIRST_LOGIN` or `PASSWORD_RESET` and expose it internally. | REQ-6.2 (Generate OTP) |
| CAP-08 | OTP Management | Verify OTP | Admin, Instructor, Faculty, Student | Validate submitted OTP against code, purpose, expiry, and attempt limit. | REQ-6.2 (Verify OTP) |
| CAP-09 | OTP Management | Expire and purge OTP | System | Automatically invalidate expired or attempt-exhausted OTPs. | REQ-6.2 (OTP Expiry) |
| CAP-10 | Authorization | Assign role to user | System Admin, Admin | Assign exactly one role to a user within the actor's authority scope. | REQ-6.4 (Role Assignment) |
| CAP-11 | Authorization | Manage roles and permissions | System Admin, Admin (scoped) | Define and maintain RBAC permissions and ABAC policies. | REQ-6.4 (RBAC, ABAC, Permission Management) |
| CAP-12 | Authorization | Validate permission (RBAC/ABAC/Status) | System (all protected operations) | Evaluate role, contextual attributes, and account status before executing any protected action. | REQ-6.4 (Permission Validation), REQ-7 |

---

## 6. Business Rules

| Rule ID | Related capability | Rule | Applies to | Source |
|---|---|---|---|---|
| BR-01 | CAP-01, CAP-03 | Users with `DEACTIVATED` status must be blocked from authenticating and refreshing tokens, and all their active refresh tokens must be revoked. | All human users | Blueprint, [ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md) |
| BR-02 | CAP-01, CAP-03, CAP-12 | Users with `SUSPENDED` status may authenticate, refresh tokens, log out, reset passwords, and view their own profile, but must be denied all state-mutating and operational capabilities. | `Admin`, `Instructor`, `Faculty`, `Student` | Blueprint, [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md) |
| BR-03 | CAP-01, CAP-03 | Access tokens must be short-lived and carry `userId`, `role`, `laboratoryId`, and `status` claims; refresh tokens must be persisted statefully and rotated on every refresh. | All authenticated users | [ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md) |
| BR-04 | CAP-02, CAP-05 | Logout must invalidate the active refresh token; once invalidated, a refresh token must not be reusable. | All authenticated users | REQ-6.1, [ADR-003](../architecture/ADR/ADR-003-token-lifecycle-and-refresh-persistence.md) |
| BR-05 | CAP-01, CAP-06, CAP-08 | Newly created human users (`must_change_password = true`) must not receive full operational tokens on login; they must receive only a scoped pre-auth token and complete OTP verification + password change before gaining operational access. | `Admin`, `Instructor`, `Faculty`, `Student` | [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) |
| BR-06 | CAP-07, CAP-08, CAP-09 | OTPs must be generated and verified strictly for `FIRST_LOGIN` and `PASSWORD_RESET` purposes, must expire after their validity window (e.g., 5 minutes), and must enforce a maximum verification attempt limit (e.g., 5 attempts). | `Admin`, `Instructor`, `Faculty`, `Student` | Blueprint, [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) |
| BR-07 | CAP-07 | OTPs must be exposed only through internal/development-friendly mechanisms (application notifications, alerts, or logs) with no external Email, SMS, or WhatsApp delivery. | System | Blueprint, [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md) |
| BR-08 | CAP-07, CAP-08 | Password reset via OTP must be allowed for `ACTIVE` and `SUSPENDED` users (blocked for `DEACTIVATED` and `SYSTEM_ADMIN`), must revoke all active refresh tokens upon completion, and must never alter the user's account status. | `Admin`, `Instructor`, `Faculty`, `Student` | [ADR-007](../architecture/ADR/ADR-007-first-time-login-and-otp-flows.md), [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md) |
| BR-09 | CAP-01, CAP-10 | `System Admin` is a non-real, environment-seeded account whose status is permanently `ACTIVE`, `laboratoryId` is unset (`null`), and which is exempt from first-time OTP/password change and OTP password reset. | `System Admin` | [ADR-008](../architecture/ADR/ADR-008-system-admin-bootstrapping-and-auth.md) |
| BR-10 | CAP-10 | Each user must have exactly one assigned role in the current version; `System Admin` assigns `ADMIN`, while `Admin` may only assign `INSTRUCTOR`, `FACULTY`, or `STUDENT` within their own laboratory. | All users | REQ-8, [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |
| BR-11 | CAP-12 | ABAC evaluation must enforce subject attributes (`role`, `accountStatus`, `laboratoryId`) and resource/action attributes (`resourceLaboratoryId`, `componentClassification`, `requestState`, `isSelf`). | All protected operations | [ADR-004](../architecture/ADR/ADR-004-abac-policy-and-account-status-enforcement.md), [ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md) |

### Cross-functional rules

- **Auditability:** Every authentication attempt (success/failure), logout, token refresh, OTP generation/verification/expiry, role assignment, permission/policy update, and authorization denial (`SUSPENDED` or RBAC/ABAC block) must emit an audit event to Audit Management ([ADR-006](../architecture/ADR/ADR-006-audit-logging-guarantees.md)).
- **Laboratory Scoping:** `Admin` authorization decisions are strictly scoped to `actor.laboratoryId == resource.laboratoryId`, whereas `System Admin` holds system-wide visibility across all laboratories ([ADR-009](../architecture/ADR/ADR-009-multi-laboratory-data-isolation.md)).

---

## 7. Business Concepts

| Concept | Business meaning | Owned by | Related concepts |
|---|---|---|---|
| **Credential / Identity Account** | Authentication record holding a user's login identifier, hashed password, and `must_change_password` state. | Identity | User Account, Role, Refresh Token |
| **Access Token (JWT)** | Short-lived, signed bearer credential carrying `userId`, `role`, `laboratoryId`, and `status` (`ACTIVE`/`SUSPENDED`). | Identity | Refresh Token, Pre-Auth Token |
| **Pre-Auth Token** | Short-lived, narrowly scoped token issued when `must_change_password` is true, permitting only first-time OTP and password completion. | Identity | Access Token, OTP |
| **Refresh Token** | Long-lived stateful session credential used to obtain new access tokens and invalidated on logout, password reset, or deactivation. | Identity | Access Token, Credential |
| **One-Time Password (OTP)** | Short-lived, single-use verification code bound to a specific user and purpose (`FIRST_LOGIN` or `PASSWORD_RESET`) with an attempt limit. | Identity | Credential, Pre-Auth Token |
| **Role** | Named authority grouping (`SYSTEM_ADMIN`, `ADMIN`, `INSTRUCTOR`, `FACULTY`, `STUDENT`), with one role per user. | Identity | Permission, User Account |
| **Permission** | Discrete capability authorization mapped to roles. | Identity | Role, ABAC Policy |
| **ABAC Policy** | Contextual access rule evaluating subject attributes (`role`, `accountStatus`, `laboratoryId`) against resource/action attributes (`resourceLaboratoryId`, `isSelf`, etc.). | Identity | Permission, Account Status |

---

## 8. Domain Workflows

### WF-01: Standard User Login & First-Time Login Gate

- **Trigger:** An actor submits login credentials.
- **Actors:** `System Admin`, `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** User credential record exists in Identity; User account exists in User Management.
- **Main flow (Standard Login):**
  1. Actor submits login identifier and password.
  2. Identity verifies the password against the stored hash.
  3. Identity queries User Management for the user's live `status`, `role`, and `laboratoryId`.
  4. Identity confirms account status is `ACTIVE` or `SUSPENDED` and `must_change_password` is `false`.
  5. Identity issues a short-lived Access Token (with `userId`, `role`, `laboratoryId`, `status`) and a stateful Refresh Token.
  6. Identity emits a login-success audit event to Audit Management.
- **Alternative flows:**
  - **First-Time Login (`must_change_password = true`):** At step 4, Identity issues a scoped Pre-Auth Token instead of operational tokens, requiring the user to complete WF-02 before accessing operational features.
  - **`System Admin` Login:** Skips `must_change_password` check (`false` by design) and issues tokens with `role = SYSTEM_ADMIN`, `status = ACTIVE`, `laboratoryId = null`.
- **Postconditions:** Authenticated session (or pre-auth session) is established and logged.
- **Failure outcomes:** Invalid credentials or `DEACTIVATED` account status results in authentication rejection and a login-failure audit event.
- **Related capabilities/rules:** CAP-01, BR-01, BR-02, BR-03, BR-05, BR-09.

```mermaid
sequenceDiagram
    actor User
    participant Identity
    participant UserMgmt as User Management
    participant Audit as Audit Management

    User->>Identity: Submit credentials
    Identity->>Identity: Verify password hash
    Identity->>UserMgmt: Fetch live status & laboratoryId
    UserMgmt-->>Identity: status (ACTIVE / SUSPENDED / DEACTIVATED), laboratoryId
    alt status == DEACTIVATED or invalid credentials
        Identity-->>User: Reject login
        Identity->>Audit: Emit login failure event
    else must_change_password == true
        Identity-->>User: Issue scoped Pre-Auth Token
        Identity->>Audit: Emit pre-auth login event
    else status in (ACTIVE, SUSPENDED)
        Identity-->>User: Issue Access Token + Refresh Token
        Identity->>Audit: Emit login success event
    end
```

### WF-02: First-Time Login OTP Verification & Password Change

- **Trigger:** Newly created user logs in with temporary password and receives a Pre-Auth Token.
- **Actors:** `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** User has a valid Pre-Auth Token and `must_change_password = true`; account is not `DEACTIVATED`.
- **Main flow:**
  1. User requests an OTP for `FIRST_LOGIN` using the Pre-Auth Token.
  2. Identity generates a time-limited OTP, binds it to the user and `FIRST_LOGIN` purpose, exposes it via internal/dev-friendly channels, and logs OTP generation.
  3. User submits the OTP and a new password.
  4. Identity atomically verifies the OTP (valid, unexpired, within attempt limit), updates the password hash, marks the OTP as used, and clears `must_change_password`.
  5. Identity issues full Access and Refresh Tokens and emits audit events for OTP verification and password change.
- **Alternative flows:** User closes browser mid-flow; `must_change_password` remains `true`, and the flow resumes on the next login.
- **Postconditions:** User has a self-chosen password, `must_change_password = false`, and an active operational session.
- **Failure outcomes:** Expired, wrong, or attempt-exhausted OTP is rejected; `must_change_password` remains `true` until a valid OTP is verified.
- **Related capabilities/rules:** CAP-07, CAP-08, CAP-09, BR-05, BR-06, BR-07.

### WF-03: Password Reset via OTP

- **Trigger:** User initiates a forgotten-password reset.
- **Actors:** `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** Account exists in User Management and is `ACTIVE` or `SUSPENDED` (not `DEACTIVATED` and not `SYSTEM_ADMIN`).
- **Main flow:**
  1. User requests a password reset OTP.
  2. Identity verifies with User Management that the account is `ACTIVE` or `SUSPENDED`.
  3. Identity generates a `PASSWORD_RESET` OTP, exposes it internally, and emits an audit event.
  4. User submits the OTP and new password.
  5. Identity verifies the OTP, updates the password hash, marks the OTP used, and revokes all active refresh tokens for the user.
  6. Identity emits password-reset and token-revocation audit events.
- **Alternative flows:** None.
- **Postconditions:** Password is updated; all prior sessions are invalidated; account status (`ACTIVE` or `SUSPENDED`) remains unchanged.
- **Failure outcomes:** Requests for `DEACTIVATED` or `SYSTEM_ADMIN` accounts, or invalid/expired OTPs, are rejected without changing credentials or account status.
- **Related capabilities/rules:** CAP-05, CAP-07, CAP-08, BR-06, BR-07, BR-08, BR-09.

### WF-04: Token Refresh & Rotation

- **Trigger:** Client submits an active Refresh Token to renew an expired or expiring Access Token.
- **Actors:** `System Admin`, `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** Refresh token exists and is neither expired nor revoked.
- **Main flow:**
  1. Actor submits refresh token.
  2. Identity validates the refresh token against persisted state.
  3. Identity queries User Management for the user's live `status` and `laboratoryId`.
  4. Identity revokes the presented refresh token (rotation).
  5. Identity issues a new Access Token (reflecting live `status`) and a new Refresh Token.
  6. Identity emits a token-refresh audit event.
- **Alternative flows:** If live status is `SUSPENDED`, the newly issued Access Token carries `status = SUSPENDED` so operational restrictions remain enforced.
- **Postconditions:** Old refresh token is unusable; new token pair is active.
- **Failure outcomes:** If token is invalid/expired/revoked or user is `DEACTIVATED`, refresh is rejected and all active refresh tokens for the user are revoked.
- **Related capabilities/rules:** CAP-03, CAP-05, BR-01, BR-02, BR-03.

### WF-05: Logout

- **Trigger:** Authenticated user chooses to log out.
- **Actors:** `System Admin`, `Admin`, `Instructor`, `Faculty`, `Student`.
- **Preconditions:** User holds an active session with a refresh token.
- **Main flow:**
  1. User submits logout with their active refresh token.
  2. Identity marks the refresh token as revoked.
  3. Identity emits a logout audit event to Audit Management.
- **Alternative flows:** If the refresh token is already revoked or expired, Identity treats the session as ended idempotently.
- **Postconditions:** Refresh token can no longer be used to obtain new Access Tokens.
- **Failure outcomes:** Unauthenticated or malformed logout requests are rejected.
- **Related capabilities/rules:** CAP-02, CAP-05, BR-04.

### WF-06: Role Assignment & ABAC Access Validation

- **Trigger:** `System Admin` or `Admin` assigns a role, or any actor invokes a protected capability.
- **Actors:** `System Admin`, `Admin` (for role assignment); System (for access validation).
- **Preconditions:** Target user exists in User Management; actor is authenticated.
- **Main flow (Access Validation):**
  1. Actor sends a protected request with an Access Token.
  2. Identity validates token signature, expiration, and scope (rejecting Pre-Auth tokens on operational actions).
  3. Authorization evaluates: (a) RBAC role permission for the action, (b) ABAC attributes (`laboratoryId`, `isSelf`, etc.), and (c) `accountStatus` (`SUSPENDED` blocked from all state-mutating and operational actions).
  4. If permitted, the request proceeds; authorization denials emit an authorization-denied audit event.
- **Alternative flows (Role Assignment):** `System Admin` assigns `ADMIN` to an Admin account; `Admin` assigns `INSTRUCTOR`, `FACULTY`, or `STUDENT` to a user in their own laboratory. Previous role (if any) is replaced to preserve one-role-per-user.
- **Postconditions:** Protected action is allowed or denied deterministically; role updates and denials are audited.
- **Failure outcomes:** Missing permission, cross-lab mismatch, or `SUSPENDED` status on a mutating action results in access denial (`403 Forbidden` behavior).
- **Related capabilities/rules:** CAP-04, CAP-10, CAP-11, CAP-12, BR-02, BR-10, BR-11.

---

## 9. State Transitions

### Refresh Token Lifecycle

| Concept | Current state | Event / condition | Next state | Allowed actor | Related rule |
|---|---|---|---|---|---|
| Refresh Token | *(None)* | Successful login or first-time login completion | `ACTIVE` | System (on user auth) | BR-03 |
| Refresh Token | `ACTIVE` | Token refresh (rotation) | `REVOKED` (replaced by new `ACTIVE` token) | Authenticated user | BR-03 |
| Refresh Token | `ACTIVE` | User logout | `REVOKED` | Authenticated user | BR-04 |
| Refresh Token | `ACTIVE` | Password reset or account deactivation | `REVOKED` | System | BR-01, BR-08 |
| Refresh Token | `ACTIVE` | Validity period (7 days) elapses | `EXPIRED` | System | BR-03 |

### OTP Lifecycle

| Concept | Current state | Event / condition | Next state | Allowed actor | Related rule |
|---|---|---|---|---|---|
| OTP | *(None)* | Generated for `FIRST_LOGIN` or `PASSWORD_RESET` | `PENDING` | System (on user request) | BR-06 |
| OTP | `PENDING` | Valid code submitted within TTL and attempt limit | `VERIFIED` (consumed) | User | BR-06 |
| OTP | `PENDING` | Validity window elapses | `EXPIRED` | System | BR-06 |
| OTP | `PENDING` | Max failed attempts reached | `EXHAUSTED` (invalidated) | System | BR-06 |
| OTP | `PENDING` | New OTP requested for same user and purpose | `INVALIDATED` (superseded) | User | BR-06 |

- **Invalid transitions:** `REVOKED` or `EXPIRED` refresh tokens cannot become `ACTIVE`; `VERIFIED`, `EXPIRED`, `EXHAUSTED`, or `INVALIDATED` OTPs cannot be verified or reused.
- **Unresolved states:** None.

---

## 10. Domain Interactions

| Other domain | Information / capability needed | Interaction trigger | Expected business outcome | Ownership boundary |
|---|---|---|---|---|
| **User Management** | Verify user existence, live account status (`ACTIVE`/`SUSPENDED`/`DEACTIVATED`), and `laboratoryId` | Login, token refresh, password reset request, role assignment | Identity refuses `DEACTIVATED` users, embeds live `status` and `laboratoryId` in tokens, and validates target user eligibility. | User Management owns account status, profile, and laboratory associations; Identity owns credentials, tokens, OTPs, and roles/policies. |
| **User Management** | Trigger initial credential provisioning (`must_change_password = true`) | `System Admin` or `Admin` creates a new user | Identity creates credentials with temporary password for admin handoff. | User Management initiates user creation; Identity provisions credentials. |
| **User Management** | Notify Identity of account deactivation | `System Admin` or `Admin` deactivates a user | Identity revokes all active refresh tokens for the deactivated user. | User Management owns deactivation transition; Identity owns token revocation. |
| **Audit Management** | Record authentication, OTP, role/policy change, and authorization decision events | Login, logout, refresh, OTP events, role updates, access denials | Audit Management persistently stores immutable security event records. | Identity emits events reliably; Audit Management owns log storage and reporting. |

---

## 11. Business Validation

| Validation ID | Capability / workflow | Condition to verify | Expected outcome if unmet |
|---|---|---|---|
| VAL-01 | CAP-01 / WF-01 | Submitted password matches stored hash and account status is not `DEACTIVATED`. | Reject authentication and log failure. |
| VAL-02 | CAP-04 / WF-06 | Access token is valid, unexpired, and not a Pre-Auth token when accessing operational capabilities. | Reject request as unauthenticated/unauthorized. |
| VAL-03 | CAP-08 / WF-02, WF-03 | Submitted OTP matches latest `PENDING` OTP for the user and purpose, is unexpired, and has remaining attempts. | Reject verification, increment attempt count, and invalidate if exhausted. |
| VAL-04 | CAP-10 / WF-06 | Actor has authority to assign the requested role (`System Admin` -> `ADMIN`; `Admin` -> `INSTRUCTOR`/`FACULTY`/`STUDENT` in same lab). | Reject role assignment and log authorization denial. |
| VAL-05 | CAP-12 / WF-06 | Actor has required RBAC permission, satisfies ABAC attributes (`laboratoryId`, `isSelf`), and is `ACTIVE` for any mutating/operational action. | Deny action (`SUSPENDED` or policy block) and emit audit event. |

---

## 12. Failure Scenarios

| Scenario ID | Related workflow | Failure condition | Expected business behavior | Recovery / next action |
|---|---|---|---|---|
| FAIL-01 | WF-01, WF-04 | User Management is temporarily unreachable during login or token refresh | Reject login/refresh safely rather than issuing tokens with unverified account status. | User retries once User Management is available. |
| FAIL-02 | WF-02 | User abandons first-time login after requesting OTP or before submitting new password | `must_change_password` remains `true`; user still cannot access operational capabilities. | User logs in again with temporary password to receive a fresh Pre-Auth Token and OTP. |
| FAIL-03 | WF-02, WF-03 | User enters wrong OTP repeatedly until attempt limit is reached | OTP transitions to `EXHAUSTED` and can no longer be verified. | User requests a new OTP. |
| FAIL-04 | WF-01–WF-06 | Audit Management is temporarily unavailable when an auth/authz event occurs | Business operation completes normally; audit event is queued locally for guaranteed delivery (per ADR-006). | Background delivery retries until Audit Management confirms receipt. |
| FAIL-05 | WF-04 | Presented refresh token was already rotated/revoked | Reject refresh request immediately and revoke active session tokens if reuse is detected. | User must re-authenticate via login. |

---

## 13. Requirement Traceability

| Requirement ID | Use-case ID | Capability ID | Rule / workflow IDs | ADR (if relevant) | Coverage |
|---|---|---|---|---|---|
| REQ-6.1 (Login) | UC-01 | CAP-01 | BR-01, BR-02, BR-05, BR-09, WF-01 | ADR-001, ADR-003, ADR-007, ADR-008 | Covered |
| REQ-6.1 (Logout) | UC-02 | CAP-02 | BR-04, WF-05 | ADR-003 | Covered |
| REQ-6.1 (JWT Access Tokens, Refresh Tokens) | UC-03 | CAP-03 | BR-01, BR-02, BR-03, WF-04 | ADR-003, ADR-009 | Covered |
| REQ-6.1 (Token Validation) | UC-04 | CAP-04 | BR-03, WF-06 | ADR-003, ADR-004 | Covered |
| REQ-6.1 (Token Revocation) | UC-05 | CAP-05 | BR-01, BR-04, BR-08, WF-03, WF-05 | ADR-003 | Covered |
| REQ-6.2 (Generate OTP) | UC-06 | CAP-07 | BR-06, BR-07, WF-02, WF-03 | ADR-007 | Covered |
| REQ-6.2 (Verify OTP) | UC-07 | CAP-08 | BR-05, BR-06, BR-08, WF-02, WF-03 | ADR-007 | Covered |
| REQ-6.2 (OTP Expiry) | UC-08 | CAP-09 | BR-06 | ADR-007 | Covered |
| REQ-6.4 (Role Assignment) | UC-15 | CAP-10 | BR-10, WF-06 | ADR-001, ADR-009 | Covered |
| REQ-6.4 (RBAC, ABAC, Permission Management) | UC-16 | CAP-11 | BR-10, BR-11, WF-06 | ADR-004 | Covered |
| REQ-6.4 (Permission Validation) | UC-17 | CAP-12 | BR-02, BR-11, WF-06 | ADR-004, ADR-009 | Covered |

---

## 14. Open Questions

| Question ID | Question | Why it matters | Proposed options (if known) | Decision owner | Status |
|---|---|---|---|---|---|
| Q-01 | Should password complexity rules (minimum length, character classes) be enforced during first-time login and password reset? | Affects validation behavior in WF-02 and WF-03. | Enforce basic minimum length (e.g., 8+ chars) vs. configurable policy. | Project Owner | Open |
| Q-02 | Should repeated failed login attempts trigger temporary account lockout or rate limiting? | Affects security posture against brute-force login attempts. | No lockout in Phase 1 vs. temporary cooldown after N failures. | Project Owner | Open |
| Q-03 | Can `Admin` customize role permissions, or are role permissions fixed platform-wide with `Admin` only assigning roles within their lab? | Clarifies boundary between `System Admin` and `Admin` for CAP-11. | Fixed platform permissions managed by `System Admin`; `Admin` assigns roles only. | Project Owner | Open |

---

## 15. Result / Handoff to Technical Design

### Approved behaviors to implement
- Consolidated Identity domain covering Authentication (`CAP-01`–`CAP-06`), OTP Management (`CAP-07`–`CAP-09`), and Authorization (`CAP-10`–`CAP-12`) with strict internal separation.
- Business rules `BR-01`–`BR-11`, workflows `WF-01`–`WF-06`, and Refresh Token / OTP state transitions.
- Live status verification with User Management on login, refresh, and password reset, plus guaranteed audit event emission to Audit Management.

### Technical questions to resolve later
- Exact JWT signing algorithm (e.g., HS256 vs. RS256/JWKS), exact TTL values, and Spring Security filter-chain structure.
- `identity_db` table/column definitions (`credentials`, `refresh_tokens`, `otps`, `roles`, `permissions`, `audit_outbox`) and Flyway migration structure.
- REST endpoint paths, HTTP status codes, and DTO contracts for login, pre-auth first-login completion, password reset, refresh, logout, and role/permission management.
- Internal OTP delivery mechanism in the Angular UI / application notification banner / server logs.

### Deferred scope
- MFA, OAuth2, OpenID Connect, SSO.
- External Email, SMS, or WhatsApp OTP delivery.
- Multiple roles per user.
- Authorization rules for deferred domains (Inventory, Request, Approval, Fine).

### Readiness
- **Status:** Ready (pending human review of Q-01–Q-03)
- **Blocking questions:** None (Q-01–Q-03 have clear default paths for Technical Design if not overridden)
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
