# ADR-007: First-Time Login, Password Reset & OTP Verification Flows

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Authentication, OTP Management, User Management, Audit Management
* **Related Microservices:** `identity-service`, `user-service`, `audit-service`

---

## 1. Context & Problem Statement

User creation is administrator-driven (no self-registration), and OTP is used strictly for **first-time login verification** and **password reset verification**—with no external Email, SMS, or WhatsApp integration. Furthermore, `SUSPENDED` users must still be able to reset a forgotten password without altering their `SUSPENDED` status. We need a secure, atomic flow for initial credential handoff, pre-auth password change + OTP verification, and password resets.

* **Key Forces & Constraints:**
  * No external notification providers (OTP exposed via internal/dev-friendly notifications, alerts, or logs).
  * OTP is NOT used for MFA, regular login, component issuance, or authorization.
  * Skipped or failed first-time verification must not leave the account with an unverified operational session.
  * `SUSPENDED` users may reset passwords (`ACTIVE` and `SUSPENDED` allowed; `DEACTIVATED` blocked), and password reset must never alter account status.

---

## 2. Decision Drivers

* **Security & Access Control:** Prevent newly created users from accessing operational endpoints until they verify via OTP and replace their administrator-issued temporary password.
* **Simplicity & Maintainability:** Handle OTP generation, verification, and password update atomically inside `identity-service` (`identity_db`).
* **Data Consistency & Reliability:** Ensure partial failures (e.g., browser closed mid-flow) cleanly resume the first-time verification flow on next login.
* **Performance & Resource Footprint:** Keep OTP attempts and TTL checks inside PostgreSQL without Redis.

---

## 3. Considered Options

### Option 1: Scoped Pre-Auth JWT + Atomic OTP & Password Completion in `identity-service` *(Chosen)*

* **Description:** On user creation, `identity-service` generates a random temporary password, stores its BCrypt hash, sets `must_change_password = true`, and returns the plaintext temporary password once for admin handoff. When the user logs in with the temporary password, `identity-service` returns `requiresPasswordChange: true` and a short-lived **Pre-Auth JWT** (`scope = FORCE_PASSWORD_CHANGE`, 10-min TTL). Using that Pre-Auth JWT, the user requests an OTP (`purpose = FIRST_LOGIN`) and submits `POST /api/v1/auth/first-login/complete` with `{ otp, newPassword }`, which atomically verifies the OTP, updates the password hash, sets `must_change_password = false`, and issues full Access + Refresh tokens. Password reset uses OTP (`purpose = PASSWORD_RESET`) for `ACTIVE` and `SUSPENDED` users without changing `status`.
* **Pros:**
  * Guarantees a user cannot obtain operational tokens before completing OTP verification and password change.
  * Resumes seamlessly if the user skips or closes the browser (`must_change_password` remains `true`).
  * Protects against brute-force OTP guessing via attempt limits (e.g., max 5 attempts) and 5-minute TTL.
* **Cons:**
  * Requires Spring Security to distinguish `FORCE_PASSWORD_CHANGE` Pre-Auth JWTs from full operational Access JWTs.

### Option 2: Issue Full Access JWT on First Login and Prompt Client-Side

* **Description:** Issue normal tokens and rely on the Angular frontend to redirect to a password-change screen.
* **Pros:**
  * Simpler token model.
* **Cons:**
  * Insecure: a user could call backend APIs directly with the full token without ever completing OTP verification or changing the temporary password.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Scoped Pre-Auth JWT + Atomic OTP & Password Completion in `identity-service`**

### Implementation Details

* **Service / API Impact:**
  * User creation returns the generated temporary password once to the creating administrator.
  * `POST /api/v1/auth/login`: If `must_change_password == true`, returns `{ requiresPasswordChange: true, preAuthToken }` (10-min TTL, `scope = FORCE_PASSWORD_CHANGE`).
  * `POST /api/v1/auth/first-login/complete`: Requires `FORCE_PASSWORD_CHANGE` Pre-Auth JWT; accepts `{ otp, newPassword }`; atomically verifies `FIRST_LOGIN` OTP, updates password hash, sets `must_change_password = false`, and returns full Access + Refresh tokens.
  * Password reset endpoints (`purpose = PASSWORD_RESET`): Allowed for `ACTIVE` and `SUSPENDED` users; rejected for `DEACTIVATED` users; never modifies account `status`.
  * OTP values are exposed via internal/dev-friendly mechanisms (logs/alerts/response in dev).
* **Database / Schema Impact:**
  * `identity_db.credentials` includes `must_change_password` (`BOOLEAN`).
  * `identity_db.otps` (`id`, `user_id`, `purpose` [`FIRST_LOGIN`, `PASSWORD_RESET`], `otp_hash`, `attempts`, `max_attempts`, `expires_at`, `used`, `created_at`).
* **Security / Audit Impact:**
  * Pre-Auth JWT is rejected on all endpoints except first-login OTP generation/completion.
  * Exceeding `max_attempts` (5) or 5-minute TTL invalidates the OTP.
  * OTP generation, verification success/failure, and password changes emit authentication audit events.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Enforces first-time OTP verification and password change server-side.
* Cleanly supports `SUSPENDED` user password recovery without leaking operational privileges.

### Negative Consequences & Mitigations

* **Trade-Off:** Plaintext temporary password must be handed over by the administrator because external email/SMS is out of scope.
  * **Mitigation:** Display/return the temporary password only once at creation time and force immediate change via OTP on first login.

---

## 6. Verification & Acceptance Criteria

* [ ] Newly created user logging in with temporary password receives `requiresPasswordChange: true` and a Pre-Auth JWT that is rejected (`403`) on operational endpoints.
* [ ] Completing `POST /api/v1/auth/first-login/complete` with valid OTP sets `must_change_password = false` and returns full Access + Refresh tokens.
* [ ] Entering an invalid OTP 5 times invalidates the OTP; expired OTPs (>5 min) are rejected.
* [ ] A `SUSPENDED` user can complete `PASSWORD_RESET` via OTP and remains `SUSPENDED`.
