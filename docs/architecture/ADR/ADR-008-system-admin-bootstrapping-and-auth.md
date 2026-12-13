# ADR-008: System Admin Authentication & Bootstrapping

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Authentication, Authorization, User Management, Audit Management
* **Related Microservices:** `identity-service`, `user-service`, `audit-service`

---

## 1. Context & Problem Statement

`System Admin` is a non-real, platform-level account responsible for bootstrapping the system, managing laboratory instances, creating/removing `Admin` accounts, and viewing system-wide audit data. Because self-registration is disabled and `System Admin` has no Angular UI, we must define how `System Admin` is provisioned on startup and how its authentication and lifecycle differ from human users.

* **Key Forces & Constraints:**
  * No Angular UI for `System Admin`; interaction is via REST clients (`curl`, Postman, Swagger UI, or bootstrap scripts).
  * `System Admin` must authenticate uniformly so JWT security filters and audit attribution work consistently across all services.
  * `System Admin` must never be accidentally suspended, deactivated, or deleted.

---

## 2. Decision Drivers

* **Security & Access Control:** Protect the root platform account from lockouts, suspension, or unauthorized mutation while maintaining full auditability.
* **Simplicity & Maintainability:** Reuse the standard `/api/v1/auth/login` JWT pipeline rather than building a separate API-key auth mechanism.
* **Data Consistency & Reliability:** Idempotent startup seeding ensures Docker Compose restarts never fail or duplicate the `System Admin` record.
* **Performance & Resource Footprint:** Zero extra auth infrastructure needed.

---

## 3. Considered Options

### Option 1: Idempotent Environment-Seeded Account Using Standard JWT Login with Lifecycle Exemptions *(Chosen)*

* **Description:** On startup, `identity-service` and `user-service` idempotently seed the `System Admin` account from Docker environment variables (`SYSADMIN_EMAIL`, `SYSADMIN_PASSWORD`). `System Admin` authenticates via the standard `POST /api/v1/auth/login` endpoint (`role = SYSTEM_ADMIN`, `status = ACTIVE`, `laboratoryId = null`) and interacts with admin endpoints via REST clients. Lifecycle exemptions lock its status to `ACTIVE`, skip first-time OTP/password-change, and disable self-service profile edits and OTP password resets.
* **Pros:**
  * Uniform JWT validation and audit logging across all microservices.
  * Safe, repeatable Docker Compose startup via idempotent seeding.
  * Prevents catastrophic lockout by rejecting `SUSPEND`/`DEACTIVATE`/`DELETE` on `SYSTEM_ADMIN`.
* **Cons:**
  * Credential rotation requires updating environment configuration and restarting/re-seeding.

### Option 2: Static Hardcoded API Key Header for System Admin

* **Description:** Authenticate `System Admin` with a static `X-Admin-Api-Key` header instead of JWT.
* **Pros:**
  * No login step required.
* **Cons:**
  * Requires dual authentication mechanisms across every microservice and lacks standard JWT claims (`sub`, `role`, `status`) for audit logging.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Idempotent Environment-Seeded Account Using Standard JWT Login with Lifecycle Exemptions**

### Implementation Details

* **Service / API Impact:**
  * `identity-service` and `user-service` run an idempotent startup seeder reading `SYSADMIN_EMAIL` and `SYSADMIN_PASSWORD` from environment variables.
  * `System Admin` logs in via `POST /api/v1/auth/login` and calls platform endpoints (e.g., `POST /api/v1/admin/labs`, `POST /api/v1/admin/users`) using standard Bearer JWTs.
  * `user-service` rejects any `SUSPEND`, `DEACTIVATE`, or `DELETE` request targeting a `SYSTEM_ADMIN` account with `403 Forbidden`.
  * `identity-service` disables OTP password reset and self-service profile editing for `SYSTEM_ADMIN`.
* **Database / Schema Impact:**
  * `System Admin` has `must_change_password = false` in `identity_db` and `status = ACTIVE`, `laboratory_id = NULL` in `user_db`.
* **Security / Audit Impact:**
  * All `System Admin` logins and platform actions are attributed to its `userId` in `audit_db` with `laboratory_id = NULL`.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Single, consistent JWT security model across all actors.
* Zero-manual-SQL Docker Compose bootstrap experience.

### Negative Consequences & Mitigations

* **Trade-Off:** Environment variables must be configured securely in Docker Compose.
  * **Mitigation:** Use `.env` files excluded from Git version control for local credentials.

---

## 6. Verification & Acceptance Criteria

* [ ] Fresh Docker Compose startup seeds `System Admin` idempotently (restarting services does not fail or duplicate records).
* [ ] `System Admin` can log in via `POST /api/v1/auth/login` and receives a JWT with `role = SYSTEM_ADMIN`, `status = ACTIVE`, `laboratoryId = null` without OTP prompt.
* [ ] Attempting to suspend, deactivate, or delete `System Admin` returns `403 Forbidden`.
