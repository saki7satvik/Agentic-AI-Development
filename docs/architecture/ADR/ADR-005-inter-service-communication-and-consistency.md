# ADR-005: Inter-Service Communication & Consistency (Without Kafka)

* **Status:** Accepted
* **Date:** 2026-12-12
* **Phase:** Phase 1
* **Related Domains:** All Domains
* **Related Microservices:** `identity-service`, `user-service`, `audit-service` (Phase 1); `inventory-service`, `request-service`, `approval-service`, `fine-service` (Deferred)

---

## 1. Context & Problem Statement

The system uses Spring Boot microservices communicating over REST, while Kafka and other event-streaming platforms are explicitly excluded. Cross-service workflows (such as `User Service` revoking tokens in `Identity Service`, or `Request Service` decrementing stock in `Inventory Service`) must handle network timeouts, retries, and partial failures safely without distributed two-phase commit (2PC).

* **Key Forces & Constraints:**
  * REST communication style only; no Kafka or RabbitMQ.
  * Relational databases per service (no distributed transactions across PostgreSQL databases).
  * Must prevent duplicate mutations on retries and recover from partial multi-service failures.

---

## 2. Decision Drivers

* **Security & Access Control:** Internal service-to-service REST calls must propagate the caller's JWT identity for authorization and auditing.
* **Simplicity & Maintainability:** Use standard Spring Boot 3 HTTP client abstractions without heavy service mesh or broker infrastructure.
* **Data Consistency & Reliability:** Prevent duplicate writes via idempotency keys and compensate on partial failures.
* **Performance & Resource Footprint:** Bounded timeouts prevent cascading thread exhaustion across services.

---

## 3. Considered Options

### Option 1: Spring `RestClient` + `@HttpExchange` with Timeouts, Idempotency Keys, and Saga-Lite Compensation *(Chosen)*

* **Description:** Use declarative `@HttpExchange` interfaces backed by Spring `RestClient` over Docker Compose DNS, configured with strict timeouts (`2s` connect / `5s` read), automatic `Authorization` header forwarding, `X-Idempotency-Key` deduplication on mutating internal `POST` endpoints, and explicit compensating rollbacks (`try/catch`) for synchronous multi-service mutations.
* **Pros:**
  * Native to Spring Boot with minimal boilerplate.
  * Prevents duplicate writes during retries via `processed_idempotency_keys`.
  * Handles partial failures cleanly without Kafka or distributed transactions.
* **Cons:**
  * Compensating calls themselves can fail in rare edge cases, requiring clear error logging and audit trails.

### Option 2: Plain `RestTemplate` / Unbounded Synchronous Calls

* **Description:** Ad-hoc HTTP calls without timeouts, idempotency keys, or compensating actions.
* **Pros:**
  * Fastest to write initially.
* **Cons:**
  * Risk of duplicate stock decrements/writes on retry and inconsistent state on partial failures.

---

## 4. Decision Outcome

**Chosen Option:** **Option 1: Spring `RestClient` + `@HttpExchange` with Timeouts, Idempotency Keys, and Saga-Lite Compensation**

### Implementation Details

* **Service / API Impact:**
  * Configure `RestClient` with `2s` connect timeout and `5s` read timeout.
  * Add a `ClientHttpRequestInterceptor` to forward the incoming `Authorization` Bearer token on internal calls.
  * Mutating internal `POST` endpoints require an `X-Idempotency-Key` UUID header.
  * Multi-service workflows (e.g., `Request Service` calling `Inventory Service` to decrement stock before committing `ISSUED`) wrap the local DB commit in a `try/catch` that invokes a compensating endpoint (e.g., `/increment`) if the local commit fails.
* **Database / Schema Impact:**
  * Receiving services maintain a `processed_idempotency_keys` table (`idempotency_key`, `created_at`) to deduplicate retried `POST` requests.
* **Security / Audit Impact:**
  * Propagated JWT ensures the target service can validate caller identity/role and record accurate actor attribution in audit logs.

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* Safe, predictable synchronous REST communication without external message brokers.
* Protects data integrity across separate service databases.

### Negative Consequences & Mitigations

* **Trade-Off:** Synchronous calls couple availability of caller and callee during the request.
  * **Mitigation:** Short timeouts (`2s`/`5s`) prevent thread starvation, while audit logging uses the Transactional Outbox pattern (ADR-006) to decouple non-blocking audit writes.

---

## 6. Verification & Acceptance Criteria

* [ ] All internal REST clients use `@HttpExchange` + `RestClient` with `2s` connect / `5s` read timeouts.
* [ ] Replaying a mutating internal `POST` with the same `X-Idempotency-Key` does not apply the mutation twice.
* [ ] Simulated local commit failure after a remote stock decrement triggers the compensating `/increment` call.
