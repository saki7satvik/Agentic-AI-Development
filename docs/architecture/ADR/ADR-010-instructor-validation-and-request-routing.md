# ADR-010: Instructor Validation & Request Routing Rules

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Deferred
* **Related Domains:** Request Management, Approval Management, Inventory Management, Authorization, Audit Management
* **Related Microservices:** `request-service`, `approval-service`, `inventory-service`, `audit-service`

---

## 1. Context & Problem Statement

In the component borrowing workflow, `Faculty` and `Student` have different access rules, and components are classified as either `Normal` or `Restricted`. We need clear, unambiguous routing rules defining when `Instructor` validation and `Admin` (`Lab Head = Lab Owner = Admin`) approval are required, and whether `Instructor` can reject invalid `Student` requests during validation.

* **Key Forces & Constraints:**
  * `Faculty` may access and request all component types (`Normal` and `Restricted`) without `Admin` approval.
  * `Instructor` does not hold final approval authority for `Restricted` components or procurement, but validates `Student` requests.
  * Invalid `Student` requests should not clutter the `Admin` approval queue.

---

## 2. Decision Drivers

* **Security & Access Control:** Enforce role- and classification-based routing (`Student` vs. `Faculty`, `Normal` vs. `Restricted`) consistently.
* **Simplicity & Maintainability:** Deterministic state machine for request statuses.
* **Data Consistency & Reliability:** Explicit `REJECTED` state with mandatory rejection reason for traceability.
* **Performance & Resource Footprint:** Avoid unnecessary `approval-service` calls for `Faculty` or `Student` + `Normal` requests.

---

## 3. Considered Options

### Option 1: Role- and Classification-Based Routing with Instructor Gatekeeping *(Chosen)*

* **Description:** Route component requests based on borrower role and component classification (`NORMAL` vs. `RESTRICTED`):
  * `Student` + `NORMAL`: `Instructor` validation (checks stock availability, student course/lab eligibility, quantity reasonableness, suitability) $\rightarrow$ `PENDING_ISSUE` (or `REJECTED` with reason).
  * `Student` + `RESTRICTED`: `Instructor` validation $\rightarrow$ `PENDING_ADMIN_APPROVAL` $\rightarrow$ `Admin` approval $\rightarrow$ `PENDING_ISSUE` (or `REJECTED` at either stage).
  * `Faculty` + `NORMAL` or `RESTRICTED`: Bypasses `Instructor` validation and `Admin` approval $\rightarrow$ transitions directly to `PENDING_ISSUE`.
* **Pros:**
  * Reflects real-world college lab workflow accurately.
  * Allows `Instructor` to filter out invalid `Student` requests before they reach `Admin`.
  * Keeps `Faculty` workflow frictionless.
* **Cons:**
  * Request state machine has distinct paths for `Student` vs. `Faculty` and `NORMAL` vs. `RESTRICTED`.

### Option 2: Route All Requests Through Both Instructor and Admin

* **Description:** Require `Instructor` validation and `Admin` approval for all requests regardless of role or classification.
* **Pros:**
  * Single linear state machine.
* **Cons:**
  * Violates requirements (`Faculty` must not require `Admin` approval; `Normal` components must not require `Admin` approval).

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Role- and Classification-Based Routing with Instructor Gatekeeping**

### Implementation Details

* **Service / API Impact:**
  * `request-service` queries `inventory-service` for component classification (`NORMAL` / `RESTRICTED`) and stock availability at request submission.
  * `Instructor` validation endpoint allows transitioning `Student` requests to `PENDING_ISSUE` (if `NORMAL`), `PENDING_ADMIN_APPROVAL` (if `RESTRICTED`), or `REJECTED` (with mandatory `rejectionReason`).
  * Only `PENDING_ADMIN_APPROVAL` requests create an approval task in `approval-service` for `Admin`.
* **Database / Schema Impact:**
  * `request_db.component_requests` stores `status` (`PENDING_INSTRUCTOR_VALIDATION`, `PENDING_ADMIN_APPROVAL`, `PENDING_ISSUE`, `ISSUED`, `RETURNED`, `REJECTED`), `component_classification`, and `rejection_reason`.
* **Security / Audit Impact:**
  * ABAC enforces that only `Instructor` can perform validation and only `Admin` can approve `PENDING_ADMIN_APPROVAL` tasks.
  * All state transitions emit audit events.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Prevents invalid `Student` requests from reaching `Admin`.
* Clearly separates `Instructor` operational validation from `Admin` approval authority.

### Negative Consequences & Mitigations

* **Trade-Off:** `request-service` must handle conditional branching based on role and component classification.
  * **Mitigation:** Model request transitions explicitly via a clean state-machine/transition validator in `request-service`.

---

## 6. Verification & Acceptance Criteria

* [ ] `Faculty` request for a `RESTRICTED` component transitions directly to `PENDING_ISSUE`.
* [ ] `Student` request for a `NORMAL` component goes to `Instructor` validation and then `PENDING_ISSUE` (no `Admin` step).
* [ ] `Student` request for a `RESTRICTED` component goes to `Instructor` validation, then `PENDING_ADMIN_APPROVAL`, then `PENDING_ISSUE` upon `Admin` approval.
* [ ] `Instructor` can reject a `Student` request with a mandatory reason, setting status to `REJECTED`.
