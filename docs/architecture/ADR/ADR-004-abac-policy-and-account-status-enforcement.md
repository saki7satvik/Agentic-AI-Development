# ADR-004: ABAC Policy & Account Status Enforcement

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Authorization, User Management, Audit Management (Phase 1); Request Management, Inventory Management, Approval Management, Fine Management (Deferred)
* **Related Microservices:** `identity-service`, `user-service`, `audit-service` (and all future services)

---

## 1. Context & Problem Statement

The system requires both Role-Based Access Control (RBAC, one role per user) and Attribute-Based Access Control (ABAC), as well as strict enforcement of three account states: `ACTIVE`, `SUSPENDED` (can authenticate, blocked from protected business operations), and `DEACTIVATED` (cannot authenticate or perform operations). We must define which attributes ABAC evaluates and where `SUSPENDED` restrictions are enforced.

* **Key Forces & Constraints:**
  * One role per user (`SYSTEM_ADMIN`, `ADMIN`, `INSTRUCTOR`, `FACULTY`, `STUDENT`).
  * `SUSPENDED` users must be able to log in, refresh tokens, log out, reset passwords, and view their own read-only profile/status, while being blocked from all state-mutating and laboratory operations.
  * Future multi-lab support requires laboratory-scoped data isolation for `ADMIN`.

---

## 2. Decision Drivers

* **Security & Access Control:** Enforce defense-in-depth inside every microservice rather than relying solely on frontend hiding or a single edge proxy.
* **Simplicity & Maintainability:** Standard Spring Security filters and method-security annotations/evaluators that are easy to reason about.
* **Data Consistency & Reliability:** Consistent enforcement across `identity-service`, `user-service`, `audit-service`, and all deferred services.
* **Performance & Resource Footprint:** Evaluate RBAC and ABAC using JWT claims and local resource attributes without extra network calls on every request.

---

## 3. Considered Options

### Option 1: Spring Security Authorization Layer Enforcement with JWT Claims + Local ABAC Evaluators *(Chosen)*

* **Description:** Embed `role`, `accountStatus` (`ACTIVE` | `SUSPENDED`), and `laboratoryId` in the short-lived Access JWT. Enforce `SUSPENDED` restrictions and RBAC/ABAC rules inside the Spring Security / Authorization layer of each microservice.
* **Pros:**
  * Zero extra network calls to validate role, status, or laboratory scope on each request.
  * Defense-in-depth: protects every service even if called internally.
  * Cleanly models ABAC attributes (`laboratoryId`, `componentClassification`, `requestState`, `isSelf`).
* **Cons:**
  * Shared Spring Security filter/claim-parsing logic must be replicated or shared as a lightweight library across microservices.

### Option 2: Edge/Gateway-Only Enforcement

* **Description:** Enforce `SUSPENDED` blocking and ABAC only in an API Gateway.
* **Pros:**
  * Centralized configuration.
* **Cons:**
  * Gateway cannot easily evaluate domain-specific resource attributes (`componentClassification`, `requestState`, `resourceLaboratoryId`) without duplicating domain state, and internal service-to-service calls would bypass it.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Spring Security Authorization Layer Enforcement with JWT Claims + Local ABAC Evaluators**

### Implementation Details

* **Service / API Impact:**
  * **Evaluated Subject Attributes:** `role` (`SYSTEM_ADMIN`, `ADMIN`, `INSTRUCTOR`, `FACULTY`, `STUDENT`), `accountStatus` (`ACTIVE`, `SUSPENDED`), `laboratoryId`.
  * **Evaluated Resource/Action Attributes:** `resourceLaboratoryId`, `componentClassification` (`NORMAL`, `RESTRICTED`), `requestState`, `isSelf` (`targetUserId == actorId`).
  * **Allowed for `SUSPENDED`:** `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, OTP password reset endpoints, and `GET /api/v1/users/me`.
  * **Blocked (`403 Forbidden`) for `SUSPENDED`:** All state-mutating endpoints (including `PUT/PATCH /api/v1/users/me`) and all operational laboratory endpoints.
* **Database / Schema Impact:**
  * `identity_db` stores RBAC roles, permissions, and ABAC policy definitions/mappings.
* **Security / Audit Impact:**
  * Authorization decisions (especially denials due to `SUSPENDED` status or ABAC policy) emit authorization audit events to `audit-service`.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Fast, stateless RBAC + ABAC evaluation per request without extra DB or REST calls.
* Clear, uniform handling of `SUSPENDED` users across all Phase 1 and Deferred services.

### Negative Consequences & Mitigations

* **Trade-Off:** Security configuration and JWT claim extraction appear in each microservice.
  * **Mitigation:** Keep JWT claim structure and Spring Security filter configuration standardized across services.

---

## 6. Verification & Acceptance Criteria

* [ ] A `SUSPENDED` user can call `POST /api/v1/auth/login` and `GET /api/v1/users/me` (`200 OK`).
* [ ] A `SUSPENDED` user receives `403 Forbidden` on `PUT/PATCH /api/v1/users/me` and all other mutating/operational endpoints.
* [ ] An `ADMIN` can only access users and audit records matching their `laboratoryId`, whereas `SYSTEM_ADMIN` (`laboratoryId = null`) has system-wide access.
* [ ] Authorization denials are recorded in `audit_db`.
