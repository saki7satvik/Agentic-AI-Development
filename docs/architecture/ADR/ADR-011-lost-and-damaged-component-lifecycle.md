# ADR-011: Lost vs. Damaged Component Lifecycle & Stock Accounting

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Deferred
* **Related Domains:** Inventory Management, Request Management, Fine Management, Audit Management
* **Related Microservices:** `inventory-service`, `request-service`, `fine-service`, `audit-service`

---

## 1. Context & Problem Statement

When a borrowed component is returned, the `Instructor` inspects it and determines whether it is `FUNCTIONAL`, `DAMAGED`, or `LOST`. Both `DAMAGED` and `LOST` items trigger a fine record in `fine-service` (applicable to both `Student` and `Faculty`). However, `DAMAGED` items are physically present in the lab (and may later be `DISCARDED`), whereas `LOST` items are permanently missing. Stock quantities and lifecycle states must distinguish these outcomes accurately.

* **Key Forces & Constraints:**
  * Stock accounting must never inflate `available_quantity` when a component is `DAMAGED` or `LOST`.
  * `LOST` items cannot undergo physical discard later.
  * Fine creation applies to both `Student` and `Faculty` (detailed fine calculation/settlement rules are deferred).

---

## 2. Decision Drivers

* **Security & Access Control:** Only `Instructor` can record inspection outcomes and create fine records.
* **Simplicity & Maintainability:** Clear, non-overlapping quantity buckets (`available_quantity`, `issued_quantity`, `damaged_quantity`, `lost_quantity`) and lifecycle states.
* **Data Consistency & Reliability:** Accurate financial and inventory audit trail for missing or broken laboratory property.
* **Performance & Resource Footprint:** Atomic stock counter updates within `inventory_db`.

---

## 3. Considered Options

### Option 1: Distinct `DAMAGED`, `DISCARDED`, and `LOST` States with Separate Stock Counters *(Chosen)*

* **Description:** Track `available_quantity`, `issued_quantity`, `damaged_quantity`, and `lost_quantity` in `inventory_db`:
  * On **Issue**: `available_quantity -= 1`, `issued_quantity += 1`.
  * On Return as **`FUNCTIONAL`**: `issued_quantity -= 1`, `available_quantity += 1`.
  * On Return as **`DAMAGED`**: `issued_quantity -= 1`, `damaged_quantity += 1` (`available_quantity` unchanged). Physical item can later transition to `DISCARDED` when written off by `Instructor`.
  * On Return as **`LOST`**: `issued_quantity -= 1`, `lost_quantity += 1` (`available_quantity` unchanged). Immediately closes the item's active lifecycle (cannot be discarded later) and triggers a mandatory fine record in `fine-service`.
* **Pros:**
  * Prevents `LOST` or `DAMAGED` items from being re-issued.
  * Preserves accurate distinction between physically present damaged goods and permanently missing goods for auditing and procurement.
* **Cons:**
  * Requires maintaining additional quantity counters (`damaged_quantity`, `lost_quantity`) in `inventory_db`.

### Option 2: Treat `LOST` Identically to `DAMAGED` / `DISCARDED`

* **Description:** Collapse `LOST` into `DAMAGED` or `DISCARDED`.
* **Pros:**
  * Fewer states.
* **Cons:**
  * Loses audit distinction between physically damaged equipment awaiting disposal and missing equipment, distorting procurement and fine records.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Distinct `DAMAGED`, `DISCARDED`, and `LOST` States with Separate Stock Counters**

### Implementation Details

* **Service / API Impact:**
  * `request-service` return endpoint accepts `Instructor` inspection outcome (`FUNCTIONAL`, `DAMAGED`, `LOST`) and updates `inventory-service` accordingly.
  * When outcome is `DAMAGED` or `LOST`, `Instructor` triggers fine record creation in `fine-service` (applicable to both `Student` and `Faculty`).
* **Database / Schema Impact:**
  * `inventory_db.components` tracks `available_quantity`, `issued_quantity`, `damaged_quantity`, `lost_quantity` (all `>= 0` via `CHECK` constraints).
  * `inventory_db.component_lifecycle_events` records `FUNCTIONAL`, `DAMAGED`, `DISCARDED`, and `LOST` transitions.
* **Security / Audit Impact:**
  * Every inspection, discard, loss, and fine creation emits an audit event.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Accurate stock accounting and financial accountability for both `Student` and `Faculty` borrowers.
* Clean separation between `DAMAGED` (physical disposal workflow) and `LOST` (immediate terminal state).

### Negative Consequences & Mitigations

* **Trade-Off:** More stock state columns to keep in sync during transitions.
  * **Mitigation:** Perform all counter updates inside a single ACID transaction in `inventory_db` with `CHECK (quantity >= 0)` constraints.

---

## 6. Verification & Acceptance Criteria

* [ ] Returning a component as `FUNCTIONAL` decrements `issued_quantity` and increments `available_quantity`.
* [ ] Returning a component as `DAMAGED` or `LOST` decrements `issued_quantity` without incrementing `available_quantity`.
* [ ] A `LOST` component cannot be transitioned to `DISCARDED` later, and triggers a fine record for either `Student` or `Faculty`.
