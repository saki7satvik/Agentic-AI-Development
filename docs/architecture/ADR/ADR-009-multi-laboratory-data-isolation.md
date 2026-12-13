# ADR-009: Multi-Laboratory Data Isolation

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** User Management, Authorization, Audit Management (Phase 1); Inventory Management, Request Management, Approval Management, Fine Management (Deferred)
* **Related Microservices:** `identity-service`, `user-service`, `audit-service` (and all future services)

---

## 1. Context & Problem Statement

The current implementation operates with a single laboratory and a single `Admin`, but `System Admin` is expected to support creating and managing multiple laboratory instances in the future, each with its own `Admin`. Retrofitting `laboratory_id` across databases, JWT claims, and audit logs after Phase 1 would require breaking schema migrations and token format changes.

* **Key Forces & Constraints:**
  * Single laboratory in the initial implementation, multi-laboratory in future expansion.
  * `System Admin` has system-wide visibility across all laboratories.
  * `Admin` (and lab staff/borrowers) must be scoped to their assigned laboratory.

---

## 2. Decision Drivers

* **Security & Access Control:** Enforce tenant/laboratory-level isolation for `Admin` queries and operations via ABAC (`resourceLaboratoryId == actorLaboratoryId`).
* **Simplicity & Maintainability:** Avoid breaking schema and JWT rewrites when multi-lab support is activated later.
* **Data Consistency & Reliability:** Every user (except `System Admin`) and every audit record is unambiguously associated with a `laboratory_id`.
* **Performance & Resource Footprint:** Indexed `UUID` column filtering adds negligible overhead.

---

## 3. Considered Options

### Option 1: Include `laboratories` Table and Nullable `laboratory_id` (`UUID`) from Phase 1 *(Chosen)*

* **Description:** Create a `laboratories` table in `user_db` during Phase 1 (seeded with a default laboratory by `System Admin`). Attach `laboratory_id` (`UUID`, nullable) to user records in `user_db`, embed `laboratoryId` in JWT claims, and include `laboratory_id` on every record in `audit_db`. `System Admin` has `laboratory_id = NULL` (system-wide visibility), while `Admin` queries are scoped by `WHERE laboratory_id = :actorLabId`.
* **Pros:**
  * Future-proofs schemas, JWTs, and audit logs for multi-lab support with minimal Phase 1 effort.
  * Enables clean ABAC laboratory-scoping rules from day one.
* **Cons:**
  * Slightly more initial schema setup (`laboratories` table and `laboratory_id` column).

### Option 2: Implicit Single Laboratory (Omit `laboratory_id` in Phase 1)

* **Description:** Assume a single lab in Phase 1 and add `laboratory_id` columns and JWT claims later.
* **Pros:**
  * One fewer table in Phase 1.
* **Cons:**
  * Requires breaking Flyway migrations, backfilling existing rows, and updating all JWT/ABAC logic later.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Include `laboratories` Table and Nullable `laboratory_id` (`UUID`) from Phase 1**

### Implementation Details

* **Service / API Impact:**
  * `user-service` exposes `POST /api/v1/admin/labs` (and lab listing) for `System Admin`.
  * `identity-service` embeds `laboratoryId` (nullable `UUID`) in Access JWT claims.
  * `audit-service` accepts and indexes `laboratory_id` on all audit log entries; `Admin` queries filter by `actor.laboratoryId`, while `System Admin` (`laboratoryId == null`) can query across all labs.
* **Database / Schema Impact:**
  * `user_db.laboratories` (`id`, `name`, `code`, `created_at`).
  * `user_db.users.laboratory_id` (`UUID`, nullable, FK to `laboratories.id`).
  * `audit_db.audit_logs.laboratory_id` (`UUID`, nullable, indexed).
* **Security / Audit Impact:**
  * ABAC enforces that `Admin` cannot view or modify users or audit logs belonging to another `laboratory_id`.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Clean multi-lab readiness without future breaking changes.
* Clear separation between `System Admin` (system-wide) and `Admin` (lab-scoped) visibility.

### Negative Consequences & Mitigations

* **Trade-Off:** Requires a default laboratory to be seeded or created before creating human users.
  * **Mitigation:** Seed a default laboratory during initial `System Admin` bootstrap or via `POST /api/v1/admin/labs`.

---

## 6. Verification & Acceptance Criteria

* [ ] `user_db` contains `laboratories` and `users.laboratory_id`.
* [ ] `System Admin` JWT has `laboratoryId: null` and can view all audit logs.
* [ ] `Admin` JWT has a non-null `laboratoryId` and queries are scoped to that laboratory only.
