# ADR-003: Token Lifecycle & Refresh Persistence (PostgreSQL Only)

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Authentication, User Management, Authorization, Audit Management
* **Related Microservices:** `identity-service`, `user-service`, `audit-service`

---

## 1. Context & Problem Statement

The system uses JWTs for authentication, supports refresh tokens, invalidates refresh tokens on logout, and must immediately invalidate active refresh tokens when a user is `SUSPENDED` or `DEACTIVATED`. Because Redis is explicitly excluded from the stack, all token persistence, rotation, and revocation must rely solely on PostgreSQL.

* **Key Forces & Constraints:**
  * No Redis or external distributed cache is permitted.
  * Relational database only (PostgreSQL).
  * `ACTIVE` and `SUSPENDED` users may authenticate; `DEACTIVATED` users cannot.
  * Explicit token revocation beyond logout and admin status transitions (`SUSPENDED`/`DEACTIVATED`) is not required in the current version.

---

## 2. Decision Drivers

* **Security & Access Control:** Prevent reuse of stolen or logged-out refresh tokens; ensure `SUSPENDED` or `DEACTIVATED` status changes take effect promptly.
* **Simplicity & Maintainability:** Avoid building a distributed token blocklist for access tokens.
* **Data Consistency & Reliability:** Persist refresh token state and rotation atomically in PostgreSQL.
* **Performance & Resource Footprint:** Keep access token validation stateless across microservices without per-request DB lookups.

---

## 3. Considered Options

### Option 1: Short-Lived Stateless Access JWT + Stateful Hashed Refresh Tokens in PostgreSQL *(Chosen)*

* **Description:** Issue short-lived stateless JWT Access Tokens (5–15 min TTL) carrying `sub` (`userId`), `role`, `laboratoryId`, and `status` (`ACTIVE` or `SUSPENDED`). Store Refresh Tokens (7-day TTL) as SHA-256 hashes in `identity_db.refresh_tokens`. Rotate refresh tokens on use, revoke on logout, and immediately revoke all active refresh tokens for a user when `user-service` transitions them to `SUSPENDED` or `DEACTIVATED`.
* **Pros:**
  * Zero database lookups required to validate Access Tokens on every API request.
  * Refresh token rotation and logout invalidation are ACID-safe in PostgreSQL.
  * Immediate refresh token revocation on suspension/deactivation bounds stale JWT status to at most the short Access Token TTL (5–15 min).
* **Cons:**
  * If a user is suspended mid-session, their existing Access Token remains valid until its short TTL expires (5–15 min).

### Option 2: Stateful Access Tokens Checked Against PostgreSQL on Every Request

* **Description:** Store every access token or session ID in PostgreSQL and validate on every API call.
* **Pros:**
  * Instantaneous revocation of access tokens.
* **Cons:**
  * Requires cross-service network calls from every microservice to `identity-service` on every request, defeating stateless JWT learning goals.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Short-Lived Stateless Access JWT + Stateful Hashed Refresh Tokens in PostgreSQL**

### Implementation Details

* **Service / API Impact:**
  * `POST /api/v1/auth/login`: Authenticates credentials, checks live user status (`DEACTIVATED` rejected), mints Access JWT + Refresh Token.
  * `POST /api/v1/auth/refresh`: Validates hashed refresh token in `identity_db`, queries `user-service` for live user status, revokes the used refresh token, and:
    * If `DEACTIVATED` → rejects refresh and revokes all user tokens.
    * If `SUSPENDED` → issues new Access Token with `"status": "SUSPENDED"` and new Refresh Token.
    * If `ACTIVE` → issues new Access Token with `"status": "ACTIVE"` and new Refresh Token.
  * `POST /api/v1/auth/logout`: Marks the presented refresh token `revoked = true`.
  * `POST /internal/v1/tokens/revoke-all/{userId}`: Called by `user-service` when transitioning a user to `SUSPENDED` or `DEACTIVATED` to immediately set `revoked = true` on all active refresh tokens for that user.
  * A `@Scheduled` job in `identity-service` periodically purges expired/revoked refresh tokens and expired OTPs.
* **Database / Schema Impact:**
  * `identity_db.refresh_tokens` (`id`, `user_id`, `token_hash`, `expires_at`, `revoked`, `created_at`), indexed on `token_hash` and `user_id`.
* **Security / Audit Impact:**
  * Refresh tokens are never stored in plaintext—only SHA-256 hashes are persisted.
  * Login, refresh, logout, and bulk revocation emit authentication audit events.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Stateless, fast JWT verification across all microservices without Redis.
* Secure refresh token rotation and immediate invalidation on logout, suspension, or deactivation.

### Negative Consequences & Mitigations

* **Trade-Off:** An already-issued Access Token can remain valid for up to 5–15 minutes after a user is suspended or deactivated.
  * **Mitigation:** Keep Access Token TTL short (e.g., 10 minutes) and immediately revoke all active Refresh Tokens on `SUSPENDED`/`DEACTIVATED` transitions so the client cannot silently refresh an older `ACTIVE` session.

---

## 6. Verification & Acceptance Criteria

* [ ] Refreshing a token revokes the old refresh token and issues a new pair; reusing a revoked refresh token fails.
* [ ] Logging out marks the refresh token `revoked = true` in `identity_db.refresh_tokens`.
* [ ] Suspending or deactivating a user in `user-service` immediately revokes all active refresh tokens for that user in `identity_db`.
* [ ] Refreshing as a `DEACTIVATED` user fails; refreshing as a `SUSPENDED` user issues an Access Token with `"status": "SUSPENDED"`.
