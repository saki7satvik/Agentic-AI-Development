# ADR-002: Database Ownership Pattern

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** All Domains (Authentication, Authorization, User Management, Audit Management, Inventory Management, Request Management, Approval Management, Fine Management)
* **Related Microservices:** `identity-service`, `user-service`, `audit-service` (Phase 1); `inventory-service`, `request-service`, `approval-service`, `fine-service` (Deferred)

---

## 1. Context & Problem Statement

The system uses a microservice architecture backed exclusively by PostgreSQL ("relational database only"). Each microservice must own its data without cross-service SQL joins, while running comfortably inside a local Docker Compose environment on a single developer's machine.

* **Key Forces & Constraints:**
  * Relational database only (PostgreSQL).
  * Running 4–7 separate PostgreSQL containers consumes excessive RAM locally.
  * Each microservice needs independent schema evolution and strict data ownership.

---

## 2. Decision Drivers

* **Security & Access Control:** Each service should only have database credentials for its own data, preventing accidental or unauthorized cross-service table access.
* **Simplicity & Maintainability:** Single PostgreSQL container to back up, inspect, and manage in Docker Compose.
* **Data Consistency & Reliability:** Independent Flyway migration histories per microservice with strict schema validation (`ddl-auto: validate`).
* **Performance & Resource Footprint:** Avoid running multiple PostgreSQL server processes locally.

---

## 3. Considered Options

### Option 1: Database-per-Service Inside a Single PostgreSQL Container (`postgres:16-alpine`) *(Chosen)*

* **Description:** Run a single `postgres:16-alpine` container in Docker Compose, initialized with separate logical databases and dedicated least-privilege database users per microservice (`identity_db` / `identity_user`, `user_db` / `user_user`, `audit_db` / `audit_user`, and deferred `inventory_db`, `request_db`, `approval_db`, `fine_db`). Each service manages its own schema with Flyway.
* **Pros:**
  * Enforces strict database-per-service isolation (PostgreSQL prevents cross-database joins).
  * Dedicated DB user per service enforces credential-level isolation.
  * Independent Flyway migration histories per microservice.
  * Minimal RAM footprint (one PostgreSQL container).
* **Cons:**
  * Single PostgreSQL container is a shared runtime process (acceptable for a local learning environment).

### Option 2: Separate PostgreSQL Container per Microservice

* **Description:** Run one `postgres:16-alpine` container for each microservice.
* **Pros:**
  * Complete process and storage isolation per service.
* **Cons:**
  * High RAM and port-management overhead for 3–7 database containers in local Docker Compose.

### Option 3: Shared Single Database with Separate Schemas

* **Description:** Use one database (`lab_db`) with schemas (`identity`, `users`, `audit`).
* **Pros:**
  * Simple initialization.
* **Cons:**
  * Easier to accidentally write cross-schema SQL joins, weakening microservice boundary discipline.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Database-per-Service Inside a Single PostgreSQL Container**

### Implementation Details

* **Service / API Impact:**
  * Services never share database connections or query another service's database; cross-service data access occurs strictly via REST (`RestClient` / `@HttpExchange`).
* **Database / Schema Impact:**
  * Phase 1 databases and owners in `postgres:16-alpine`:
    * `identity_db` owned by `identity_user`
    * `user_db` owned by `user_user`
    * `audit_db` owned by `audit_user`
  * Deferred databases: `inventory_db`, `request_db`, `approval_db`, `fine_db`.
  * All services configure `spring.jpa.hibernate.ddl-auto=validate` and use Flyway (`db/migration/V1__init.sql`, etc.).
* **Security / Audit Impact:**
  * Each service's DB user is granted privileges only on its own database.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Preserves strict database-per-service ownership and independent Flyway histories.
* Keeps local Docker Compose lightweight and fast to start.

### Negative Consequences & Mitigations

* **Trade-Off:** Requires an initialization script (`init-databases.sql`) on first PostgreSQL container boot to create all databases and users.
  * **Mitigation:** Mount a version-controlled SQL initialization script into `/docker-entrypoint-initdb.d/` in Docker Compose.

---

## 6. Verification & Acceptance Criteria

* [ ] PostgreSQL container initialization creates `identity_db`, `user_db`, and `audit_db` with dedicated users.
* [ ] Each service fails fast on startup if Flyway migrations do not match JPA entities (`ddl-auto: validate`).
* [ ] No service has credentials or SQL references to another service's database.
