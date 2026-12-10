# Architecture Blueprint
## Lab Management System

---

# Overview

## Business Context
The **Lab Management System** digitizes the real-world operations of a college laboratory. Currently, laboratory staff and users manage inventory, borrowing requests, component issuance and returns, damage inspections, fines, and procurement through manual or informal processes. The system provides a structured, auditable digital platform that reflects these real-world workflows while serving as a progressive, learning-oriented software engineering project.

## System Purpose
The purpose of the system is to provide visibility, accountability, and controlled access over laboratory operations—ensuring that only authenticated and properly authorized users can perform protected actions, while maintaining clear ownership of responsibilities across domains.

## Main Capabilities
Based on [requirements.md](../requirement/requirements.md) and [use-case-model.md](./use-case-model.md), the system supports:
- **Phase 1 (Current Learning Focus):**
  - Authentication (Login, Logout, JWT Access Tokens, Refresh Tokens, Token Validation, Token Revocation)
  - OTP Management (Generate OTP, Verify OTP, OTP Expiry)
  - User Management (Create, Update, View, Suspend, Deactivate Users, Profile Management)
  - Authorization (RBAC, ABAC, Role Assignment, Permission Management, Permission Validation)
  - Monitoring and Audit (Authentication, Authorization, and Activity Logging; Audit Reports)
- **Deferred Phases:**
  - Inventory Management (Component Management, Stock Tracking, Lifecycle, Damage, Discard, Procurement Requests)
  - Request Management (Component Requests, Component Issue, Component Return, Request Status Tracking)
  - Approval Management (Lab Head / Admin approval for restricted, expensive, or limited-stock components and procurement)
  - Fine Management (Fine Calculation, Fine History, Payment Status Tracking)

---

# Architecture Principles

The architecture is guided by the quality requirements and constraints in [requirements.md](../requirement/requirements.md):

1. **Separation of Concerns:** Each domain owns a distinct business capability and its own conceptual data. Business logic remains independent of infrastructure and presentation concerns.
2. **Security:** Only authenticated users may access protected capabilities. Authorization (RBAC and ABAC) must be validated before executing protected actions, and sensitive operations must be auditable.
3. **Maintainability:** The architecture prioritizes clarity and simplicity over premature optimization so that an individual developer can understand, reason about, and evolve the system.
4. **Modularity:** Business domains are loosely coupled with explicit boundaries and clear interaction contracts, allowing Phase 1 capabilities to be built first and deferred domains to be added incrementally without major rewrites.
5. **Scalability & Extensibility:** New domains, roles, and permissions can be introduced cleanly. The design avoids closing off future extensions such as multiple roles per user, OAuth/MFA, notifications, or inventory forecasting.
6. **Auditability:** Critical business actions, authentication events, and authorization decisions are consistently recorded and traceable.

---

# Actors

| Actor | Conceptual Role | Detailed Responsibilities | Mapped Domains |
|---|---|---|---|
| **System Admin** | Platform Owner (Non-real user) | Platform-level administration, initial system setup, high-level user/role/permission administration, token revocation, and audit oversight. | Authentication, Authorization, User Management, Audit Management |
| **Admin** | Lab Owner / Lab Head | Oversees overall laboratory operations; manages users, roles, and permissions; approves restricted/expensive/limited-stock component requests and procurement requests; reviews fine records and audit reports. | Authentication, Authorization, User Management, Approval Management, Request Management, Fine Management, Audit Management |
| **Instructor** | Lab Staff | Maintains component inventory and stock; tracks component lifecycle, damage, and discards; creates procurement requests; processes requests; issues and accepts returned components; views/tracks fines. | Authentication, User Management (Profile), Inventory Management, Request Management, Approval Management, Fine Management |
| **Faculty** | Academic Borrower | Accesses and views all laboratory components (including restricted items); submits component requests; borrows and returns components; tracks own request status; manages own profile. | Authentication, User Management (Profile), Request Management |
| **Student** | Student Borrower | Requests and borrows approved laboratory components (subject to item restrictions); returns borrowed components; tracks own request status; views own fine history and payment status; manages own profile. | Authentication, User Management (Profile), Request Management, Fine Management |

---

# Domains

The system is organized into **eight conceptual domains**, aligned with the functional requirements in [requirements.md](../requirement/requirements.md) and the use cases in [use-case-model.md](./use-case-model.md).

---

## 1. Authentication Domain *(Phase 1)*
- **Purpose:** Verify user identities and manage authenticated sessions, tokens, and one-time passwords (OTPs).
- **Responsibilities:**
  - Authenticate users during login and establish sessions.
  - Issue and refresh JWT access tokens and refresh tokens.
  - Validate tokens for protected requests and revoke tokens on logout or administrative action.
  - Generate, verify, and expire OTPs.
- **Owned Data:** Credentials/authentication state, refresh token state and revocation records, OTP records and expiry metadata.
- **Interactions:**
  - Collaborates with **User Management** to verify user existence and account status (active, suspended, deactivated).
  - Collaborates with **Audit Management** to record authentication and OTP events.
- **Dependencies:** User Management (account status/identity lookup), Audit Management (event logging).
- **Boundaries:** Does *not* manage user profile attributes, roles, or authorization policies.

---

## 2. Authorization Domain *(Phase 1)*
- **Purpose:** Control what authenticated actors are permitted to do using Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC).
- **Responsibilities:**
  - Manage role assignments (constrained to one role per user in the current version).
  - Define and maintain roles, permissions, and ABAC policies/attributes.
  - Evaluate RBAC and ABAC rules to validate permissions before protected actions execute.
- **Owned Data:** Roles, permissions, role-to-user assignments, ABAC policy rules and attributes.
- **Interactions:**
  - Invoked across all protected domains to validate access before executing actions.
  - Collaborates with **User Management** for user identity/attribute context.
  - Collaborates with **Audit Management** to log authorization decisions and policy changes.
- **Dependencies:** Authentication (valid authenticated identity), User Management (user context), Audit Management (logging).
- **Boundaries:** Does *not* authenticate users or store user profile data.

---

## 3. User Management Domain *(Phase 1)*
- **Purpose:** Manage the lifecycle and profile information of laboratory users.
- **Responsibilities:**
  - Create, update, view, suspend, and deactivate user accounts.
  - Support self-service profile viewing and updates for authenticated users.
- **Owned Data:** User accounts, account statuses (active, suspended, deactivated), user profile details.
- **Interactions:**
  - Provides account status and identity information to **Authentication** and **Authorization**.
  - Emits user lifecycle events to **Audit Management**.
- **Dependencies:** Authorization (permission validation for administrative user actions), Audit Management (activity logging).
- **Boundaries:** Does *not* manage passwords/tokens/OTPs (Authentication) or roles/permissions (Authorization).

---

## 4. Inventory Management Domain *(Deferred)*
- **Purpose:** Maintain accurate records of laboratory components, stock levels, lifecycle states, damage, discards, and procurement needs.
- **Responsibilities:**
  - Create, update, and view laboratory component records and classifications (e.g., restricted, expensive, limited-stock).
  - Track available stock quantities as components are issued, returned, or discarded.
  - Track component lifecycle states and damage inspections upon return.
  - Discard damaged or unusable components.
  - Initiate procurement requests when stock is insufficient.
- **Owned Data:** Component catalog, stock quantities, component lifecycle/condition history, damage records, discard records, procurement request records.
- **Interactions:**
  - Collaborates with **Request Management** to check availability and update stock/condition during issue and return.
  - Collaborates with **Approval Management** for procurement request approvals.
  - Collaborates with **Fine Management** when component damage is attributed to a borrower.
  - Collaborates with **Audit Management** to log inventory changes.
- **Dependencies:** Authorization, Audit Management.
- **Boundaries:** Does *not* manage borrowing workflows (Request Management), approval rules (Approval Management), or fine calculations (Fine Management).

---

## 5. Request Management Domain *(Deferred)*
- **Purpose:** Manage the end-to-end borrowing lifecycle from component request through issuance, return, and status tracking.
- **Responsibilities:**
  - Accept component borrow requests from Faculty and Students.
  - Track request statuses throughout the lifecycle.
  - Issue approved/available components to borrowers.
  - Accept returned components and trigger damage inspection.
- **Owned Data:** Component borrow requests, request statuses, issuance records, return records.
- **Interactions:**
  - Collaborates with **Inventory Management** to verify availability, reserve/decrement stock on issue, and update condition/stock on return.
  - Collaborates with **Approval Management** when a request requires Lab Head/Admin approval.
  - Collaborates with **Authorization** to enforce role and attribute rules (e.g., Student vs. Faculty access to restricted items).
  - Collaborates with **Audit Management** to log request, issue, and return activities.
- **Dependencies:** Authorization, Inventory Management, Approval Management (conditional), Audit Management.
- **Boundaries:** Does *not* own component stock master data, approval decision rules, or fine records.

---

## 6. Approval Management Domain *(Deferred)*
- **Purpose:** Govern approval workflows for sensitive laboratory activities, including restricted/expensive/limited-stock component requests and procurement requests.
- **Responsibilities:**
  - Route requests requiring oversight to the appropriate approver (Admin / Lab Head or Instructor).
  - Record approval or rejection decisions and reasons.
- **Owned Data:** Approval tasks, approval decisions, approval history.
- **Interactions:**
  - Receives approval requests from **Request Management** (component requests) and **Inventory Management** (procurement requests).
  - Notifies requesting domains of approval or rejection outcomes.
  - Collaborates with **Audit Management** to log approval decisions.
- **Dependencies:** Authorization, Audit Management.
- **Boundaries:** Does *not* issue components, manage stock, or execute procurement externally.

---

## 7. Fine Management Domain *(Deferred)*
- **Purpose:** Manage financial accountability for damaged laboratory components.
- **Responsibilities:**
  - Calculate fines when a Student returns a damaged component.
  - Maintain fine history for borrowers and laboratory staff.
  - Track fine payment statuses (paid/unpaid).
- **Owned Data:** Fine records, calculated fine amounts, payment status records.
- **Interactions:**
  - Triggered by **Inventory Management** / **Request Management** when a returned component is recorded as damaged.
  - Collaborates with **Audit Management** to log fine creation and payment status updates.
- **Dependencies:** Authorization, User Management (borrower reference), Inventory Management (damage reference), Audit Management.
- **Boundaries:** Does *not* inspect components (Inventory Management) or process external payment gateways.

---

## 8. Audit Management Domain *(Phase 1)*
- **Purpose:** Provide centralized traceability and operational monitoring across all system domains.
- **Responsibilities:**
  - Record authentication events (login, logout, token refresh/revocation, OTP events).
  - Record authorization events (permission validations, role/permission changes).
  - Record critical operational activities across all domains.
  - Provide audit reports to System Admin and Admin.
- **Owned Data:** Activity logs, authentication logs, authorization logs, audit report views.
- **Interactions:**
  - Receives audit events from all other domains.
  - Validates access via **Authorization** before allowing System Admin or Admin to view audit reports.
- **Dependencies:** Authorization (for viewing audit reports).
- **Boundaries:** Read-only observer of other domains; does *not* enforce business rules or block operations in other domains.

---

# System Architecture

## Major Building Blocks
At a conceptual level, the system is structured into:
1. **Client Application:** Provides role-appropriate interfaces for Admin, Instructor, Faculty, and Student users.
2. **Entry / Edge Layer:** Receives client requests, enforces token validation, and routes requests to the appropriate domain.
3. **Domain Layer:** Independent, loosely coupled domains (Phase 1: Authentication, Authorization, User Management, Audit Management; Deferred: Inventory, Request, Approval, Fine Management) encapsulating business rules.
4. **Relational Persistence:** Relational data storage per domain boundary (or logically separated schemas) to maintain data ownership.

## Conceptual Interaction Map

```plantuml
@startuml
skinparam componentStyle rectangle

actor "Users\n(Admin, Instructor, Faculty, Student, System Admin)" as Users

rectangle "Client Application (Frontend)" as Client

rectangle "Lab Management System" {
  component "Authentication\n[Phase 1]" as Auth
  component "Authorization\n(RBAC & ABAC)\n[Phase 1]" as Authz
  component "User Management\n[Phase 1]" as UserMgmt
  component "Audit Management\n[Phase 1]" as Audit

  component "Inventory Management\n[Deferred]" as Inventory
  component "Request Management\n[Deferred]" as Request
  component "Approval Management\n[Deferred]" as Approval
  component "Fine Management\n[Deferred]" as Fine
}

Users --> Client : interacts with
Client --> Auth : login, logout, refresh, OTP
Client --> UserMgmt : user & profile operations
Client --> Authz : role & permission management
Client --> Inventory : component & stock operations
Client --> Request : borrow, issue, return, status
Client --> Approval : approve / reject workflows
Client --> Fine : fine history & payment status
Client --> Audit : audit reports

Auth --> UserMgmt : verify account status
Authz --> UserMgmt : user context
Request --> Inventory : stock & condition check/update
Request --> Approval : request approval (if required)
Inventory --> Approval : procurement approval
Inventory --> Fine : damage triggers fine

Auth ..> Audit : auth events
Authz ..> Audit : authz events
UserMgmt ..> Audit : user events
Inventory ..> Audit : inventory events
Request ..> Audit : request events
Approval ..> Audit : approval events
Fine ..> Audit : fine events

@enduml
```

## Operational Flow
1. A user initiates an action through the Client Application.
2. For unauthenticated actions (e.g., Login, OTP verification), the request goes to **Authentication**, which verifies account status with **User Management** and logs the outcome to **Audit Management**.
3. For protected actions, the token is validated by **Authentication**, and **Authorization** evaluates RBAC/ABAC policies before the target domain executes the business action.
4. The target domain performs the operation on its own data, coordinates with collaborating domains where needed, and emits an audit event to **Audit Management**.

---

# High-Level Workflows

The following conceptual sequence diagrams illustrate the major system workflows from [requirements.md](../requirement/requirements.md) and [use-case-model.md](./use-case-model.md).

## 1. Login (Phase 1)

```plantuml
@startuml
actor User
participant "Client" as Client
participant "Authentication" as Auth
participant "User Management" as UserMgmt
participant "Audit Management" as Audit

User -> Client : Submit credentials
Client -> Auth : Request login
Auth -> UserMgmt : Verify user & account status
UserMgmt --> Auth : Account active / status
alt Valid credentials & active account
  Auth -> Auth : Generate JWT access & refresh tokens
  Auth -> Audit : Log successful authentication
  Auth --> Client : Return tokens
  Client --> User : Session established
else Invalid credentials or suspended/deactivated
  Auth -> Audit : Log failed authentication
  Auth --> Client : Reject login
  Client --> User : Show authentication error
end
@enduml
```

## 2. OTP Verification (Phase 1)

```plantuml
@startuml
actor User
participant "Client" as Client
participant "Authentication" as Auth
participant "Audit Management" as Audit

User -> Client : Trigger OTP action
Client -> Auth : Request OTP generation
Auth -> Auth : Generate OTP with expiry window
Auth -> Audit : Log OTP generated
Auth --> Client : OTP issued (delivery pending Q2)

User -> Client : Submit OTP code
Client -> Auth : Verify OTP
alt OTP valid and not expired
  Auth -> Audit : Log OTP verification success
  Auth --> Client : Verification confirmed
else OTP invalid or expired
  Auth -> Audit : Log OTP verification failure
  Auth --> Client : Verification rejected
end
@enduml
```

## 3. User Creation (Phase 1)

```plantuml
@startuml
actor "Admin / System Admin" as Admin
participant "Client" as Client
participant "Authentication" as Auth
participant "Authorization" as Authz
participant "User Management" as UserMgmt
participant "Audit Management" as Audit

Admin -> Client : Enter new user details
Client -> Auth : Validate token
Auth --> Client : Identity valid
Client -> Authz : Validate permission (Create User)
Authz -> Audit : Log authorization check
alt Authorized
  Authz --> Client : Allowed
  Client -> UserMgmt : Create user account
  UserMgmt -> Audit : Log user creation activity
  UserMgmt --> Client : User created
  Client --> Admin : Confirmation
else Unauthorized
  Authz --> Client : Denied
  Client --> Admin : Access denied
end
@enduml
```

## 4. Role Assignment (Phase 1)

```plantuml
@startuml
actor "Admin / System Admin" as Admin
participant "Client" as Client
participant "Authorization" as Authz
participant "User Management" as UserMgmt
participant "Audit Management" as Audit

Admin -> Client : Select user and role
Client -> Authz : Validate permission (Assign Role)
Authz -> UserMgmt : Verify target user exists
UserMgmt --> Authz : User exists
Authz -> Authz : Assign single role to user
Authz -> Audit : Log role assignment event
Authz --> Client : Role assigned
Client --> Admin : Confirmation
@enduml
```

## 5. Component Request (Deferred)

```plantuml
@startuml
actor "Faculty / Student" as Borrower
participant "Client" as Client
participant "Authorization" as Authz
participant "Request Management" as Request
participant "Inventory Management" as Inventory
participant "Approval Management" as Approval
participant "Audit Management" as Audit

Borrower -> Client : Request component(s)
Client -> Authz : Validate RBAC & ABAC access
Authz -> Audit : Log authorization check
alt Authorized
  Client -> Request : Submit component request
  Request -> Inventory : Check component availability & restrictions
  Inventory --> Request : Availability & restriction info
  alt Approval required (e.g., restricted/expensive/limited-stock)
    Request -> Approval : Create approval task
    Request -> Request : Set status Pending Approval
  else No extra approval required
    Request -> Request : Set status Pending Issue
  end
  Request -> Audit : Log component request
  Request --> Client : Request submitted
  Client --> Borrower : Show request status
else Access restricted
  Authz --> Client : Denied
  Client --> Borrower : Access denied
end
@enduml
```

## 6. Component Approval (Deferred)

```plantuml
@startuml
actor "Admin (Lab Head)" as Admin
participant "Client" as Client
participant "Authorization" as Authz
participant "Approval Management" as Approval
participant "Request Management" as Request
participant "Audit Management" as Audit

Admin -> Client : Review pending request
Client -> Authz : Validate permission (Approve Request)
Authz -> Audit : Log authorization check
Client -> Approval : Record decision (Approve / Reject)
Approval -> Request : Update request status
Request -> Audit : Log approval outcome
Approval --> Client : Decision recorded
Client --> Admin : Confirmation
@enduml
```

## 7. Component Issue (Deferred)

```plantuml
@startuml
actor Instructor
participant "Client" as Client
participant "Authorization" as Authz
participant "Request Management" as Request
participant "Inventory Management" as Inventory
participant "Audit Management" as Audit

Instructor -> Client : Issue approved component
Client -> Authz : Validate permission (Issue Component)
Authz -> Audit : Log authorization check
Client -> Request : Process issuance
Request -> Inventory : Decrement stock & update component lifecycle
Inventory --> Request : Stock updated
Request -> Request : Mark request as Issued
Request -> Audit : Log component issuance
Request --> Client : Issuance complete
Client --> Instructor : Confirmation
@enduml
```

## 8. Component Return (Deferred)

```plantuml
@startuml
actor "Borrower (Faculty / Student)" as Borrower
actor Instructor
participant "Client" as Client
participant "Request Management" as Request
participant "Inventory Management" as Inventory
participant "Fine Management" as Fine
participant "Audit Management" as Audit

Borrower -> Instructor : Return component
Instructor -> Client : Record return & inspect component
Client -> Request : Process component return
Request -> Inventory : Record inspection & update stock/lifecycle
alt Component damaged
  Inventory -> Inventory : Track component damage
  opt Unusable component
    Inventory -> Inventory : Discard component
  end
  opt Borrower is Student
    Inventory -> Fine : Trigger fine calculation
    Fine -> Audit : Log fine created
  end
end
Request -> Request : Mark request as Returned
Request -> Audit : Log return & inspection activity
Request --> Client : Return complete
Client --> Instructor : Confirmation
@enduml
```

---

# Technology Alignment

The preferred technology stack from [requirements.md](../requirement/requirements.md) maps to the conceptual architecture as follows:

| Technology | Role in Architecture | Alignment & Constraints |
|---|---|---|
| **Angular** | Client Application (Frontend) | Provides the web interface for all human actors (`Admin`, `Instructor`, `Faculty`, `Student`). Interacts with backend domains via REST. |
| **Spring Boot Microservices** | Domain Layer (Backend) | Enables each conceptual domain (starting with Phase 1 domains) to be developed as an independent, loosely coupled microservice. |
| **PostgreSQL** | Relational Persistence | Satisfies the "relational database only" constraint. Supports logical/physical separation of domain-owned data. |
| **JWT** | Authentication & Identity Propagation | Used by the Authentication domain for stateless access tokens and refresh token workflows; validated on protected requests. |
| **REST** | Inter-Service & Client Communication | Standard synchronous request/response communication style between Angular frontend and backend services. |
| **Docker** | Containerization | Packages services and PostgreSQL instances consistently for local learning and development environments. |
| **Git & GitHub** | Version Control | Tracks incremental development across phases and documentation artifacts. |

### Explicitly Excluded Technologies (Per Requirements)
- No Redis caching, Kafka/event streaming, Kubernetes, or service mesh.
- No OAuth2, OpenID Connect, SSO, or MFA.
- No cloud production deployment or CI/CD pipelines.
- No AI assistants or intelligent recommendations inside the application.

---

# Open Questions

The following questions represent **ADR Candidates** across Business, Security, and Technical dimensions that must be resolved before Domain Expansion and Technical Design:

## Business Decisions (ADR Candidates)
1. **System Admin vs. Admin Boundaries:** What exact capabilities belong exclusively to `System Admin` versus `Admin` (e.g., initial `Admin` creation, global policy management, audit access)?
2. **Lab Head & Approval Authority:** Is "Lab Head" always the `Admin` actor, or can `Instructor` also approve certain component requests? Which component attributes (cost, restriction level, stock threshold) trigger mandatory `Admin` approval?
3. **Faculty vs. Student Borrowing & Fines:** Does `Faculty` ever require approval for restricted components? Can `Faculty` be fined for damaged components, or are fines strictly limited to `Student`?
4. **Procurement Lifecycle:** Who approves procurement requests created by `Instructor`, and what states exist after procurement approval?
5. **User Onboarding:** Are all user accounts created by `System Admin` / `Admin`, or is self-registration supported for `Student` / `Faculty`?

## Security Decisions (ADR Candidates)
6. **OTP Purpose & Delivery:** Since MFA is explicitly excluded, which workflows require OTP (e.g., account verification, password reset, sensitive actions), and what delivery mechanism is used (e.g., email, console/log for learning)?
7. **Token Lifecycle & Revocation Strategy:** How should JWT access token expiration and refresh token rotation/revocation be handled without Redis (since Redis is excluded and only PostgreSQL is allowed)?
8. **ABAC Policy Model:** What attributes (user attributes, component attributes, stock levels, request context) will ABAC evaluate, and how are RBAC and ABAC combined?
9. **Audit Logging Guarantees:** Should audit logging be synchronous (strong consistency, potential latency) or asynchronous within Spring Boot (since Kafka/event streaming is excluded)?

## Technical Decisions (ADR Candidates)
10. **Microservice Granularity for Phase 1 vs. Deferred:** Should Phase 1 domains (`Authentication`, `Authorization`, `User Management`, `Audit Management`) be deployed as separate Spring Boot microservices from day one, or consolidated initially and split incrementally?
11. **Database Ownership Pattern:** Should each microservice use a separate PostgreSQL database instance, separate schemas within one PostgreSQL instance, or another isolation strategy?
12. **Inter-Service Communication & Consistency:** With REST as the communication style and no Kafka/event streaming, how will cross-domain workflows (e.g., Request → Inventory → Approval → Audit) handle partial failures and consistency?

---

# Result

## Purpose of this Blueprint
This Architecture Blueprint translates the functional requirements and use cases of the **Lab Management System** into a clear, modular, domain-oriented conceptual architecture—without premature technical or implementation details.

## Future Consumers
This document serves as the direct input for:
1. **Architecture Decision Records (ADRs):** Resolving the Business, Security, and Technical open questions listed above.
2. **Domain Expansion Documents:** Detailing domain boundaries, invariants, and domain-level behaviors (starting with Phase 1 domains).
3. **Technical Design Documents:** Defining API contracts, data models, and service internals once ADRs and Domain Expansions are complete.
