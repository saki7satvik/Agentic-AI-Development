# Architecture Clarifications & ADR Resolutions

## Lab Management System

This document provides concrete architectural resolutions for all **Open Questions (ADR Candidates)** and **Open-Ended Clarifications Required** identified in `architecture-blueprint.md`. All decisions are calibrated for an intermediate, production-grade **Spring Boot + Angular + PostgreSQL + Docker Compose** stack without Kafka, Redis, or Kubernetes.

---

# Part 1: Security & Technical Decisions (ADR Candidates)

## ADR-001: Service Granularity for Phase 1 vs. Deferred Phases

* **Question:** Should Phase 1 domains (`Authentication`, `Authorization`, `User Management`, `Audit Management`) be deployed as separate Spring Boot microservices from day one, or consolidated initially and split incrementally?
* **Decision:** Deploy **three Phase 1 microservices** from day one, merging tightly coupled security domains while isolating user and audit data:
  1. **Identity Service (`identity-service` / `identity_db`):** Consolidates the **Authentication**, **OTP Management**, and **Authorization (RBAC/ABAC)** logical domains into a single deployable service (separated internally via clean Java packages: `authn`, `otp`, `authz`).
  2. **User Service (`user-service` / `user_db`):** Manages user accounts, statuses (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`), profiles, and laboratory associations.
  3. **Audit Service (`audit-service` / `audit_db`):** Centralizes append-only activity, authentication, and authorization logs and reporting APIs.
  * *Deferred Phases:* Introduce `inventory-service`, `request-service`, `approval-service`, and `fine-service` incrementally in subsequent phases.
* **Rationale:** Merging Authentication, OTP, and Authorization eliminates extra network hops during login and token verification, allows JWTs to be minted with embedded `role` and `status` claims in a single local ACID transaction, and keeps Docker resource overhead low while preserving domain boundaries.

---

## ADR-002: Database Ownership Pattern

* **Question:** Should each microservice use a separate PostgreSQL database instance, separate schemas within one PostgreSQL instance, or another isolation strategy?
* **Decision:** Use **Database-per-Service** implemented as **multiple isolated databases with dedicated database users inside a single PostgreSQL Docker container** (`postgres:16-alpine`), managed by **Flyway** migrations (`ddl-auto: validate`).
  * `identity_db` (owner: `identity_user`)
  * `user_db` (owner: `user_user`)
  * `audit_db` (owner: `audit_user`)
  * *(Deferred: `inventory_db`, `request_db`, `approval_db`, `fine_db`)*
* **Rationale:** Enforces strict data ownership (no cross-database SQL joins) and independent Flyway migration histories per microservice, while avoiding the RAM overhead of running 4–7 separate database containers on a single Docker host.

---

## ADR-003: Token Lifecycle & Refresh Persistence (PostgreSQL Only)

* **Question:** How should JWT access token expiration and refresh token rotation/invalidation on logout be managed using only PostgreSQL (without Redis)?
* **Decision:**
  * **Stateless Short-Lived Access Tokens (5–15 min TTL):** Signed JWTs carrying `sub` (`userId`), `role`, `laboratoryId`, and `status` (`ACTIVE` or `SUSPENDED`) claims.
  * **Stateful Refresh Tokens in PostgreSQL (7-day TTL):** Stored as SHA-256 hashes in `identity_db.refresh_tokens` (`id`, `user_id`, `token_hash`, `expires_at`, `revoked`, `created_at`).
  * **Refresh & Rotation Flow:** On `POST /api/v1/auth/refresh`, `Identity Service` validates the refresh token in `identity_db`, queries `User Service` for the user's live status, revokes the used refresh token, and issues a new Access + Refresh token pair:
    * If `DEACTIVATED` $\rightarrow$ reject refresh and revoke all tokens.
    * If `SUSPENDED` $\rightarrow$ issue new Access Token with `"status": "SUSPENDED"`.
    * If `ACTIVE` $\rightarrow$ issue new Access Token with `"status": "ACTIVE"`.
  * **Logout & Cleanup:** `POST /api/v1/auth/logout` marks the refresh token `revoked = true`. A lightweight Spring `@Scheduled` cleanup job periodically purges expired/revoked refresh tokens and expired OTPs.

---

## ADR-004: ABAC Policy & Account Status Enforcement

* **Question:** What attributes will ABAC evaluate, and should `SUSPENDED` blocking be enforced at the Authorization layer, an Edge/Gateway layer, or both?
* **Decision:**
  * **Evaluated Attributes:**
    * *Subject Attributes:* `role` (`SYSTEM_ADMIN`, `ADMIN`, `INSTRUCTOR`, `FACULTY`, `STUDENT`), `accountStatus` (`ACTIVE`, `SUSPENDED`), `laboratoryId`.
    * *Resource/Action Attributes:* `resourceLaboratoryId`, `componentClassification` (`NORMAL`, `RESTRICTED`), `requestState`, `isSelf` (`targetUserId == actorId`).
  * **Enforcement Location:** Enforce **`SUSPENDED` restrictions inside the Spring Security / Authorization layer** of every service (and optionally at an API Gateway if added later):
    * **Allowed for `SUSPENDED`:** `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, password reset endpoints, and `GET /users/me` (read-only profile/status viewing).
    * **Blocked (`403 Forbidden`) for `SUSPENDED`:** All state-mutating operations (including `PUT/PATCH /users/me` profile edits) and all operational laboratory endpoints.
* **Rationale:** Embedding `status` in the short-lived JWT lets every microservice reject `SUSPENDED` write operations immediately at the filter/method-security layer without extra database calls, while defense-in-depth inside Authorization guarantees protection even if an internal endpoint is called directly.

---

## ADR-005: Inter-Service Communication & Consistency (Without Kafka)

* **Question:** With REST as the communication style and no Kafka/event streaming, how will cross-domain workflows handle partial failures and consistency?
* **Decision:** Use **Spring Boot `RestClient` + Declarative `@HttpExchange` interfaces** over Docker Compose DNS with three resilience mechanisms:
  1. **Strict Timeouts & JWT Forwarding:** Configure `2s` connect / `5s` read timeouts and a `ClientHttpRequestInterceptor` that automatically forwards the incoming `Authorization: Bearer <jwt>` header.
  2. **Idempotency Keys (`X-Idempotency-Key`):** Every state-changing internal `POST` call carries a unique UUID stored in a `processed_idempotency_keys` table on the receiving service to prevent duplicate writes on retry.
  3. **Orchestration with Compensating Rollback (Saga-Lite):** For synchronous multi-service mutations (e.g., `Request Service` calling `Inventory Service` to decrement stock before marking a request `ISSUED`), wrap the local DB commit in a `try/catch` block that calls a compensating endpoint (`/increment`) if the local commit fails.

---

## ADR-006: Audit Logging Guarantees (Sync vs. Async Without Kafka)

* **Question:** Should audit logging be synchronous or asynchronous within Spring Boot?
* **Decision:** Adopt a **Hybrid / Transactional Outbox Strategy**:
  * **Transactional Outbox + `@Scheduled` Poller (Primary Pattern):** Services write business changes and a `PENDING` `audit_outbox` row within the **same local PostgreSQL ACID transaction**. A `@Scheduled(fixedDelay = 3000)` background worker dispatches pending events via `@HttpExchange` to `Audit Service` with an `eventId` idempotency key.
  * **Synchronous REST (Critical Security Overrides):** High-stakes administrative security mutations (such as role changes or status transitions) may optionally dispatch synchronously when immediate audit confirmation is required.
* **Rationale:** Guarantees **zero lost audit logs** even if `Audit Service` temporarily restarts, keeps user-facing API latency low, and requires zero external infrastructure beyond PostgreSQL.

---

# Part 2: Open-Ended Clarifications Resolved

## 1. First-Time Login & Initial Credentials

* **Clarification:** How does a newly created user receive their initial credentials/temporary password, and what happens if they fail or skip first-time OTP verification?
* **Resolution:**
  * **Initial Credential Provisioning:** When `System Admin` or `Admin` creates a human user, `Identity Service` generates a random temporary password, stores its BCrypt hash, sets `must_change_password = true`, and returns the plaintext temporary password **once** in the creation response (or internal dev notification mechanism) for the administrator to hand over to the user.
  * **Scoped Pre-Auth Token Flow:** When the user logs in with their temporary password, `Identity Service` does **not** issue operational tokens. Instead, it returns `requiresPasswordChange: true` alongside a short-lived **Pre-Auth JWT** (`scope = FORCE_PASSWORD_CHANGE`, 10-minute TTL).
  * **Atomic OTP + Password Completion:** Using the Pre-Auth JWT, the user requests an OTP (`purpose = FIRST_LOGIN`) and submits `POST /api/v1/auth/first-login/complete` with `{ otp, newPassword }`. In one transaction, `Identity Service` verifies the OTP, updates the password hash, sets `must_change_password = false`, and issues full Access and Refresh tokens.
  * **Handling Skipped or Failed Verification:**
    * *Skipped / Browser Closed:* `must_change_password` remains `true`. On the next login attempt with the temporary password, the user is routed back into the exact same pre-auth OTP + password-change flow.
    * *Failed / Expired OTP:* Each OTP enforces a maximum attempt limit (e.g., 5 attempts) and a 5-minute TTL. Exceeding attempts invalidates that OTP, requiring the user to request a newly generated OTP.

---

## 2. Password Reset Flow for `SUSPENDED` Users

* **Clarification:** Can `SUSPENDED` users reset their password using OTP, or is password reset restricted to `ACTIVE` users only?
* **Resolution:**
  * **Allowed for both `ACTIVE` and `SUSPENDED` users; blocked for `DEACTIVATED` users.**
  * Password recovery is part of authentication/account access rather than a protected laboratory operation. Allowing `SUSPENDED` users to reset a forgotten password via OTP (`purpose = PASSWORD_RESET`) enables them to authenticate and view their read-only profile/suspension status.
  * **Invariant:** Completing a password reset **never** alters account status—a `SUSPENDED` user remains `SUSPENDED` until an `Admin` explicitly reactivates their account.

---

## 3. System Admin Authentication & Bootstrapping

* **Clarification:** How is `System Admin` provisioned initially without a UI, and does it follow the same JWT/OTP/Account Status lifecycle as human users?
* **Resolution:**
  * **Provisioning & Interaction:** `System Admin` is a non-real, API/CLI-only platform account with no Angular UI. On startup, `Identity Service` and `User Service` idempotently seed the `System Admin` record using Docker environment variables (`SYSADMIN_EMAIL`, `SYSADMIN_PASSWORD`). The operator interacts with backend endpoints (`POST /api/v1/admin/labs`, `POST /api/v1/admin/users`) via REST clients (`curl`, Postman, Swagger UI, or a bootstrap script).
  * **JWT Authentication:** `System Admin` authenticates through the **exact same `POST /api/v1/auth/login` endpoint** and uses the **exact same JWT format** (`role = SYSTEM_ADMIN`, `status = ACTIVE`) as human users so security filters and audit attribution work uniformly.
  * **Restricted Lifecycle Exemptions:**
    * Exempt from first-time OTP verification and mandatory password change (`must_change_password = false`).
    * Permanently locked to `status = ACTIVE` (`User Service` rejects any attempt to `SUSPEND`, `DEACTIVATE`, or `DELETE` a `SYSTEM_ADMIN` account with `403 Forbidden`).
    * Self-service profile editing and OTP password resets are disabled; credentials are rotated via environment configuration.

---

## 4. Multi-Laboratory Data Isolation

* **Clarification:** Should Phase 1 user/audit/authorization models include a `laboratory` association from the start, or treat single-lab as implicit until multi-lab expansion?
* **Resolution:** **Include nullable `laboratory_id` (`UUID`) from Phase 1.**
  * Create a `laboratories` table in `user_db` during Phase 1 (seeded with a default laboratory by `System Admin`).
  * Attach `laboratory_id` to `Admin`, `Instructor`, `Faculty`, and `Student` records in `user_db`, embed `laboratoryId` in JWT claims, and include `laboratory_id` on every record in `audit_db`.
  * `System Admin` has `laboratory_id = NULL` (granting system-wide visibility), while `Admin` queries are automatically scoped by `WHERE laboratory_id = :actorLabId`. Adding this column in Phase 1 avoids a breaking schema and JWT rewrite when multi-lab support is enabled later.

---

## 5. Instructor Validation Scope (Deferred Phase)

* **Clarification:** What is the `Instructor` validating in `Student` requests, can `Instructor` reject a request before it reaches `Admin`, and do `Student` requests for `Normal` components require `Instructor` validation?
* **Resolution:**
  * **Validation Scope:** `Instructor` verifies academic/operational legitimacy: physical stock availability, student course/lab eligibility, reasonableness of requested quantity, and component suitability.
  * **Rejection Authority:** **Yes.** During validation, `Instructor` can transition a request to `REJECTED` (with a mandatory rejection reason) before it ever reaches `Admin`, preventing invalid requests from cluttering the Lab Head's approval queue.
  * **Routing Rules by Component Classification:**
    * `Student` + `Normal` Component: Requires **`Instructor` Validation** $\rightarrow$ transitions directly to `PENDING_ISSUE` (no `Admin` approval required).
    * `Student` + `Restricted` Component: Requires **`Instructor` Validation** $\rightarrow$ transitions to `PENDING_ADMIN_APPROVAL` $\rightarrow$ **`Admin` Approval** $\rightarrow$ `PENDING_ISSUE`.
    * `Faculty` + `Normal` or `Restricted` Component: Bypasses both `Instructor` validation and `Admin` approval $\rightarrow$ transitions directly to `PENDING_ISSUE`.

---

## 6. Lost Component Lifecycle (Deferred Phase)

* **Clarification:** When an `Instructor` marks a returned component as `lost` (and creates a fine record), how should `lost` be reflected in Inventory stock and component lifecycle compared to `damaged` and `discarded`?
* **Resolution:** Treat `LOST`, `DAMAGED`, and `DISCARDED` as distinct terminal/non-issuable states in `inventory_db` so financial auditing and stock replenishment remain accurate:
  * **Stock Impact:**
    * When a component is **issued**, `available_quantity` decreases by 1 and `issued_quantity` increases by 1.
    * When returned as **`FUNCTIONAL`**, `issued_quantity` decreases by 1 and `available_quantity` increases by 1.
    * When returned as **`DAMAGED`** (if repairable/awaiting discard) or **`LOST`**, `issued_quantity` decreases by 1, **`available_quantity` does NOT increase**, and `lost_quantity` (or `damaged_quantity`) increments by 1.
  * **Lifecycle Comparison:**
    * `DAMAGED`: Physical item is back in the lab but unusable; transitions to `DISCARDED` once formally written off/disposed by an `Instructor`.
    * `LOST`: Physical item is permanently missing (cannot be inspected or discarded later); immediately closes the item's active lifecycle and triggers a mandatory fine record in `Fine Service`.

---

## 7. Token Invalidation on Suspension / Deactivation

* **Clarification:** If an `Admin` changes an already logged-in user's status to `SUSPENDED` or `DEACTIVATED`, should existing active refresh tokens be invalidated immediately, or is blocking at the next token refresh / authorization check sufficient?
* **Resolution:** **Immediately revoke all active refresh tokens in PostgreSQL upon any transition to `SUSPENDED` or `DEACTIVATED`**, paired with short-lived Access Tokens (5–15 minutes):
  * **On `DEACTIVATED`:** `User Service` notifies `Identity Service` (`POST /internal/v1/tokens/revoke-all/{userId}`), which immediately sets `revoked = true` on all active refresh tokens for that user. The user is permanently blocked from refreshing tokens or logging in again.
  * **On `SUSPENDED`:** Immediately revoking active refresh tokens forces the user's client to re-authenticate once their current short-lived Access Token expires. Upon re-login, `Identity Service` mints fresh tokens carrying `"status": "SUSPENDED"`, guaranteeing the browser cannot silently refresh an older `"status": "ACTIVE"` session.