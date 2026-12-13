# ADR-\[XXX\]: \[Short, Descriptive Title of the Decision\]

* **Status:** \[Proposed | Accepted | Deprecated | Superseded by ADR-XXX\]
* **Date:** YYYY-MM-DD
* **Phase:** \[Phase 1 | Deferred\]
* **Related Domains:** \[e.g., Authentication, Authorization, User Management, Audit Management\]
* **Related Microservices:** \[e.g., `identity-service`, `user-service`, `audit-service`\]

---

## 1. Context & Problem Statement

\[Describe the architectural problem, business requirement, or technical constraint you are solving. Include relevant context from your stack—such as Spring Boot, Angular, PostgreSQL database-per-service, Docker Compose, and the deliberate absence of Kafka, Redis, or Kubernetes.\]

* **Key Forces & Constraints:**
  * \[Constraint 1: e.g., No distributed cache (Redis) or message broker (Kafka) available.\]
  * \[Constraint 2: e.g., Must support `ACTIVE`, `SUSPENDED`, and `DEACTIVATED` user states.\]
  * \[Constraint 3: e.g., Single developer maintainability and local Docker resource limits.\]

---

## 2. Decision Drivers

\[List the quality attributes and project priorities that weighed most heavily on this choice.\]

* **Security & Access Control:** \[How does this protect data or enforce RBAC/ABAC?\]
* **Simplicity & Maintainability:** \[Can one developer build, debug, and test this easily?\]
* **Data Consistency & Reliability:** \[How does this prevent partial failures or lost audit logs?\]
* **Performance & Resource Footprint:** \[Does this keep latency and Docker container RAM reasonable?\]

---

## 3. Considered Options

### Option 1: \[Name of Option 1\] *(Chosen)*

* **Description:** \[Briefly explain how this option works in your stack.\]
* **Pros:**
  * \[Advantage 1\]
  * \[Advantage 2\]
* **Cons:**
  * \[Trade-off or limitation 1\]

### Option 2: \[Name of Option 2\]

* **Description:** \[Briefly explain how this alternative works.\]
* **Pros:**
  * \[Advantage 1\]
* **Cons:**
  * \[Why this was rejected—e.g., requires Kafka/Redis, adds extra network hops, or increases complexity.\]

### Option 3: \[Name of Option 3\] *(Optional)*

* **Description:** \[Briefly explain another alternative.\]
* **Pros:**
  * \[Advantage 1\]
* **Cons:**
  * \[Why this was rejected.\]

---

## 4. Decision Outcome

**Chosen Option:** **\[Option 1 Name\]**

### Implementation Details

\[Provide concrete, actionable rules for how this decision will be built in your codebase and database.\]

* **Service / API Impact:** \[e.g., Endpoints affected, `RestClient` / `@HttpExchange` contracts, HTTP headers.\]
* **Database / Schema Impact:** \[e.g., New tables, `UUID` keys, `CHECK` constraints, `JSONB` columns, indexes in Flyway.\]
* **Security / Audit Impact:** \[e.g., JWT claims required, Spring Security filter rules, Audit events emitted.\]

---

## 5. Consequences & Trade-Offs

### Positive Consequences

* \[Benefit 1: e.g., Eliminates inter-service network calls during token validation.\]
* \[Benefit 2: e.g., Preserves strict database-per-service isolation.\]

### Negative Consequences & Mitigations

* **Trade-Off:** \[e.g., JWT status claims can be stale for up to 10 minutes if a user is suspended mid-session.\]
  * **Mitigation:** \[e.g., Keep Access Token TTL short (10 min) and immediately revoke all active Refresh Tokens in PostgreSQL upon suspension.\]

---

## 6. Verification & Acceptance Criteria

\[How will you verify that this ADR is implemented properly in your application?\]

* \[ \] \[e.g., Flyway migration `V1__init.sql` applies cleanly on Docker Compose startup.\]
* \[ \] \[e.g., Integration test confirms `SUSPENDED` users receive `403 Forbidden` on write endpoints.\]
* \[ \] \[e.g., Audit log entry is persisted in `audit_db` even if `audit-service` restarts.\]