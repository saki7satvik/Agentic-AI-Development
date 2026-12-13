# ADR-001: Service Granularity for Phase 1 vs. Deferred Phases

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Authentication, OTP Management, Authorization, User Management, Audit Management (Phase 1); Inventory Management, Request Management, Approval Management, Fine Management (Deferred)
* **Related Microservices:** `identity-service`, `user-service`, `audit-service` (Phase 1); `inventory-service`, `request-service`, `approval-service`, `fine-service` (Deferred)

---

## 1. Context & Problem Statement

The Architecture Blueprint defines eight logical domains, four of which belong to the Phase 1 learning focus (`Authentication` including OTP, `Authorization`, `User Management`, and `Audit Management`) and four of which are deferred (`Inventory Management`, `Request Management`, `Approval Management`, `Fine Management`). Deploying every logical domain as a separate Spring Boot microservice from day one introduces significant local Docker resource overhead and inter-service network hops during login and permission checks. Conversely, collapsing everything into a single monolith defeats the microservice learning goals.

* **Key Forces & Constraints:**
  * Stack is Spring Boot microservices, Angular, PostgreSQL, and Docker Compose.
  * No Redis, Kafka, or Kubernetes is available.
  * Single developer maintainability and local Docker RAM/CPU limits.
  * Must support incremental delivery of Deferred domains without rewriting Phase 1 services.

---

## 2. Decision Drivers

* **Security & Access Control:** Login, OTP verification, JWT minting, and RBAC/ABAC checks must be fast, atomic, and tamper-resistant.
* **Simplicity & Maintainability:** A single developer must be able to run, debug, and test all Phase 1 services comfortably on a local machine.
* **Data Consistency & Reliability:** Issuing JWTs with embedded `role` and `status` claims should not fail due to partial network failures between Auth and Authorization services.
* **Performance & Resource Footprint:** Minimize JVM container count and inter-service REST hops on every authenticated request.

---

## 3. Considered Options

### Option 1: Three Phase 1 Microservices (`identity-service`, `user-service`, `audit-service`) *(Chosen)*

* **Description:** Consolidate the tightly coupled security domains (`Authentication`, `OTP Management`, and `Authorization`) into `identity-service` separated internally by clean Java packages (`authn`, `otp`, `authz`), while keeping `user-service` and `audit-service` as separate deployable microservices. Add `inventory-service`, `request-service`, `approval-service`, and `fine-service` incrementally in later phases.
* **Pros:**
  * Eliminates inter-service network hops between authentication, OTP, and role/permission lookup during login and token refresh.
  * Allows JWTs to be minted with `role` and `status` claims in a single local ACID transaction.
  * Keeps Phase 1 Docker Compose footprint manageable (3 Spring Boot services + 1 PostgreSQL container) while preserving clean microservice boundaries.
* **Cons:**
  * `identity-service` owns three logical domains internally, requiring package-level discipline to keep `authn`, `otp`, and `authz` decoupled.

### Option 2: Four Separate Phase 1 Microservices (One per Domain)

* **Description:** Deploy `auth-service`, `authz-service`, `user-service`, and `audit-service` as four separate Spring Boot applications from day one.
* **Pros:**
  * Strict 1:1 mapping between logical domains and deployable services.
* **Cons:**
  * Adds extra REST calls on every login and token refresh to fetch roles/permissions from `authz-service`.
  * Increases local Docker RAM usage and boilerplate configuration for minimal learning benefit.

### Option 3: Modular Monolith for Phase 1

* **Description:** Build a single Spring Boot application for all Phase 1 domains and split later.
* **Pros:**
  * Lowest initial operational overhead.
* **Cons:**
  * Delays learning inter-service REST communication, independent Flyway migrations, and distributed audit patterns required by the project's learning goals.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Three Phase 1 Microservices (`identity-service`, `user-service`, `audit-service`)**

### Implementation Details

* **Service / API Impact:**
  * `identity-service`: Exposes authentication (`/api/v1/auth/**`), OTP (`/api/v1/otp/**` or `/api/v1/auth/first-login/**`), and RBAC/ABAC management (`/api/v1/roles/**`, `/api/v1/permissions/**`).
  * `user-service`: Exposes user lifecycle, laboratory management, and profile endpoints (`/api/v1/users/**`, `/api/v1/admin/labs/**`).
  * `audit-service`: Exposes internal log ingestion and `System Admin` / `Admin` audit report endpoints (`/api/v1/audit/**`).
  * Deferred services (`inventory-service`, `request-service`, `approval-service`, `fine-service`) will be added as separate Spring Boot services in subsequent phases.
* **Database / Schema Impact:**
  * Three Phase 1 databases: `identity_db`, `user_db`, `audit_db` (see ADR-002).
  * Inside `identity-service`, organize packages strictly as `authn`, `otp`, and `authz` so `authz` can be extracted later if needed.
* **Security / Audit Impact:**
  * `identity-service` mints JWTs containing `sub` (`userId`), `role`, `laboratoryId`, and `status` in one atomic flow.
  * Each service independently validates JWTs and enforces RBAC/ABAC/status rules locally.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Eliminates extra network hops during login, OTP verification, and role/permission lookup.
* Preserves clear microservice boundaries for User Management and Audit Management from day one.
* Keeps local Docker Compose resource usage reasonable for an individual developer.

### Negative Consequences & Mitigations

* **Trade-Off:** `identity-service` has a broader scope than `user-service` or `audit-service`.
  * **Mitigation:** Enforce strict package boundaries (`authn`, `otp`, `authz`) and separate Flyway migration prefixes or tables within `identity_db`.

---

## 6. Verification & Acceptance Criteria

* [ ] Docker Compose starts `identity-service`, `user-service`, `audit-service`, and PostgreSQL cleanly.
* [ ] `identity-service` source code is organized into distinct `authn`, `otp`, and `authz` packages with no circular dependencies.
* [ ] Login and token refresh complete without synchronous calls to a separate authorization service.
