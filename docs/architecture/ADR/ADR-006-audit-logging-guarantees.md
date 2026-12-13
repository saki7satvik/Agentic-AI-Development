# ADR-006: Audit Logging Guarantees (Sync vs. Async Without Kafka)

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** Audit Management, Authentication, Authorization, User Management (Phase 1); All Deferred Domains
* **Related Microservices:** `audit-service`, `identity-service`, `user-service` (and all future services)

---

## 1. Context & Problem Statement

Critical business actions, authentication events, and authorization decisions must be reliably audited in `audit-service` (`audit_db`). However, Kafka/event streaming is excluded from the stack. Purely synchronous REST calls to `audit-service` risk failing business operations or losing audit logs if `audit-service` is temporarily unavailable or restarting, while fire-and-forget async calls risk silent data loss.

* **Key Forces & Constraints:**
  * No Kafka or external message broker.
  * Relational database per service (PostgreSQL).
  * Zero lost audit logs for committed business/security actions.
  * Low user-facing API latency.

---

## 2. Decision Drivers

* **Security & Access Control:** Authentication, authorization, and user lifecycle events must never be silently dropped.
* **Simplicity & Maintainability:** Implementable using standard PostgreSQL tables and Spring `@Scheduled` jobs.
* **Data Consistency & Reliability:** Guarantee at-least-once delivery of audit events even if `audit-service` restarts.
* **Performance & Resource Footprint:** Keep audit delivery off the critical request path for normal operations.

---

## 3. Considered Options

### Option 1: Hybrid Transactional Outbox + `@Scheduled` Poller (with Optional Sync for Critical Security Overrides) *(Chosen)*

* **Description:** Each microservice writes its business change and a `PENDING` `audit_outbox` row inside the **same local PostgreSQL ACID transaction**. A `@Scheduled(fixedDelay = 3000)` background worker dispatches pending rows to `audit-service` via `@HttpExchange` using `eventId` for idempotency. High-stakes administrative security mutations (e.g., role changes, status transitions) may optionally dispatch synchronously when immediate audit confirmation is required.
* **Pros:**
  * Guarantees zero lost audit logs—if the business transaction commits, the outbox row is persisted atomically.
  * Resilient to temporary `audit-service` restarts.
  * Requires no external broker beyond PostgreSQL.
* **Cons:**
  * Slight eventual consistency delay (up to ~3 seconds) for outbox-dispatched audit events.
  * Requires an `audit_outbox` table and poller in each emitting service.

### Option 2: Synchronous REST Calls Only

* **Description:** Every service makes a blocking REST call to `audit-service` before returning a response.
* **Pros:**
  * Immediate visibility in `audit_db`.
* **Cons:**
  * Any `audit-service` downtime blocks all login, user, and lab operations—or loses logs if errors are swallowed.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Hybrid Transactional Outbox + `@Scheduled` Poller**

### Implementation Details

* **Service / API Impact:**
  * `audit-service` exposes an internal idempotent ingestion endpoint accepting `eventId` (`UUID`), `eventType`, `actorId`, `laboratoryId`, `details`, and `occurredAt`.
  * Emitting services run a `@Scheduled(fixedDelay = 3000)` outbox dispatcher using `@HttpExchange` (`RestClient`).
* **Database / Schema Impact:**
  * Each emitting service's database includes an `audit_outbox` table (`id`, `event_id`, `payload_json`, `status` [`PENDING`, `SENT`], `retry_count`, `created_at`, `sent_at`).
  * `audit_db` enforces uniqueness on `event_id` for idempotent ingestion.
* **Security / Audit Impact:**
  * Guarantees traceability of all authentication, authorization, and operational events even across service restarts.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Zero lost audit logs without Kafka or RabbitMQ.
* Decouples user-facing API latency and availability from `audit-service` uptime.

### Negative Consequences & Mitigations

* **Trade-Off:** At-least-once delivery means the same `eventId` could be sent twice if a network timeout occurs after `audit-service` commits.
  * **Mitigation:** `audit-service` deduplicates incoming events using a unique constraint on `event_id`.

---

## 6. Verification & Acceptance Criteria

* [ ] Stopping `audit-service` while performing user/auth operations persists `PENDING` rows in `audit_outbox`.
* [ ] Restarting `audit-service` results in all `PENDING` outbox rows being delivered and marked `SENT`.
* [ ] Re-sending the same `eventId` to `audit-service` does not create duplicate rows in `audit_db`.
