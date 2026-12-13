# Architecture Blueprint
## Lab Management System

---

# Overview

## Business Context
The **Lab Management System** digitizes the real-world operations of a college laboratory. Currently, laboratory staff and users manage inventory, borrowing requests, component issuance and returns, damage inspections, fines, and procurement through manual or informal processes. The system provides a structured, auditable digital platform that reflects these real-world workflows while serving as a progressive, learning-oriented software engineering project.

## System Purpose
The purpose of the system is to provide visibility, accountability, and controlled access over laboratory operations—ensuring that only authenticated and properly authorized users can perform protected actions, while maintaining clear ownership of responsibilities across domains.

## Main Capabilities
Based on [requirements.md](../requirement/requirements.md), [use-case-model.md](./use-case-model.md), and [open-ended-question-clarification.md](../.copilot/open-ended-question-clarification.md), the system supports:
- **Phase 1 (Current Learning Focus):**
  - Authentication (Login, Logout, JWT Access Tokens, Refresh Tokens, Token Validation, Refresh Token Invalidation on Logout)
  - OTP Management (Generate OTP, Verify OTP, OTP Expiry — strictly for first-time login verification and password reset verification)
  - User Management (Administrator-driven Create, Update, View, Suspend, Deactivate Users; Profile Management; `ACTIVE` / `SUSPENDED` / `DEACTIVATED` status rules)
  - Authorization (RBAC, ABAC, Role Assignment, Permission Management, Permission Validation, enforcement of `SUSPENDED` restrictions)
  - Monitoring and Audit (Authentication, Authorization, and Activity Logging; System-wide and Lab-specific Audit Reports)
- **Deferred Phases:**
  - Inventory Management (Component Management with `Normal`/`Restricted` classification, Stock Tracking, Lifecycle, Damage/Loss Inspection, Discard, Procurement Requests)
  - Request Management (Component Requests, Instructor Validation, Component Issue, Component Return, Request Status Tracking)
  - Approval Management (`Admin` / Lab Head approval for `Student` restricted component requests and procurement requests)
  - Fine Management (Fine creation by Instructor for damaged/lost components for `Student` and `Faculty`; detailed calculation/settlement rules deferred)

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
| **System Admin** | Platform Owner (Non-real user) | Bootstraps the system during initial setup; creates and manages laboratory instances (single lab initially, multi-lab in future); creates and removes `Admin` accounts; manages platform-level configurations; views system-wide audit/monitoring information and accesses all laboratory data across the system. | Authentication, Authorization, User Management, Audit Management |
| **Admin** | Lab Owner / Lab Head | Owns and manages a laboratory's operations (`Lab Head = Lab Owner = Admin`); creates and manages `Instructor`, `Faculty`, and `Student` accounts; assigns roles and permissions; approves `Student` requests for `Restricted` components; approves procurement requests; monitors laboratory activity and views lab-specific reports/analytics. | Authentication, Authorization, User Management, Approval Management, Request Management, Fine Management, Audit Management |
| **Instructor** | Lab Staff | Maintains component inventory and stock; classifies components as `Normal` or `Restricted`; tracks component lifecycle and discards unusable components; validates `Student` component requests (does *not* hold final approval authority for restricted components or procurement); creates procurement requests; issues and accepts returned components; inspects returns (`functional`, `damaged`, `lost`) and creates fine records. | Authentication, User Management (Profile), Inventory Management, Request Management, Fine Management |
| **Faculty** | Academic Borrower | Accesses and requests all component types (`Normal` and `Restricted`) without `Admin` approval; borrows and returns components; tracks own request status; subject to fines if laboratory property is damaged or lost; manages own profile. | Authentication, User Management (Profile), Request Management, Fine Management |
| **Student** | Student Borrower | Views and requests `Normal` and `Restricted` laboratory components (`Restricted` requests require `Instructor` validation and `Admin` approval); borrows and returns approved components; tracks own request status; subject to fines if laboratory property is damaged or lost; manages own profile. | Authentication, User Management (Profile), Request Management, Fine Management |

---

# Domains

The system is organized into **eight conceptual domains**, aligned with the functional requirements in [requirements.md](../requirement/requirements.md) and the use cases in [use-case-model.md](./use-case-model.md).

---

## 1. Authentication Domain *(Phase 1)*
- **Purpose:** Verify user identities and manage authenticated sessions, tokens, and one-time passwords (OTPs).
- **Responsibilities:**
  - Authenticate users during login and establish sessions (`ACTIVE` and `SUSPENDED` users may authenticate; `DEACTIVATED` users are blocked from authenticating).
  - Issue and refresh JWT access tokens and refresh tokens.
  - Validate tokens for protected requests and invalidate the active refresh token on logout (explicit token revocation beyond logout is not required in the current version).
  - Generate, verify, and expire OTPs **strictly** for first-time login verification and password reset verification (not for MFA, regular login, component issuance, or authorization).
  - Expose OTP values via internal/development-friendly mechanisms (application notifications, alerts, or logs), with no external Email, SMS, or WhatsApp integration in the current version.
- **Owned Data:** Credentials/authentication state, refresh token state and invalidation records, OTP records and expiry metadata.
- **Interactions:**
  - Collaborates with **User Management** to verify user existence and account status (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`).
  - Collaborates with **Audit Management** to record authentication and OTP events.
- **Dependencies:** User Management (account status/identity lookup), Audit Management (event logging).
- **Boundaries:** Does *not* manage user profile attributes, roles, or authorization policies, and does *not* integrate with external notification providers.

---

## 2. Authorization Domain *(Phase 1)*
- **Purpose:** Control what authenticated actors are permitted to do using Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC).
- **Responsibilities:**
  - Manage role assignments (constrained to one role per user in the current version).
  - Define and maintain roles, permissions, and ABAC policies/attributes.
  - Evaluate RBAC, ABAC rules, and account operational eligibility (blocking `SUSPENDED` users from protected business operations even when authenticated) before protected actions execute.
- **Owned Data:** Roles, permissions, role-to-user assignments, ABAC policy rules and attributes.
- **Interactions:**
  - Invoked across all protected domains to validate access before executing actions.
  - Collaborates with **User Management** for user identity, account status (`ACTIVE` vs `SUSPENDED`), and attribute context.
  - Collaborates with **Audit Management** to log authorization decisions and policy changes.
- **Dependencies:** Authentication (valid authenticated identity), User Management (user context), Audit Management (logging).
- **Boundaries:** Does *not* authenticate users or store user profile data.

---

## 3. User Management Domain *(Phase 1)*
- **Purpose:** Manage the lifecycle and profile information of laboratory users.
- **Responsibilities:**
  - Support administrator-driven user creation (self-registration is not supported): `System Admin` creates/removes `Admin` accounts; `Admin` creates and manages `Instructor`, `Faculty`, and `Student` accounts.
  - Update, view, suspend, and deactivate user accounts.
  - Enforce account status semantics:
    - `ACTIVE`: Can authenticate and perform authorized operations.
    - `SUSPENDED`: Can authenticate, but blocked from performing protected business operations.
    - `DEACTIVATED`: Cannot authenticate and cannot perform operations.
  - Support self-service profile viewing and updates for authenticated users.
- **Owned Data:** User accounts, account statuses (`ACTIVE`, `SUSPENDED`, `DEACTIVATED`), user profile details, laboratory associations (for future multi-lab expansion).
- **Interactions:**
  - Provides account status and identity information to **Authentication** and **Authorization**.
  - Emits user lifecycle events to **Audit Management**.
- **Dependencies:** Authorization (permission validation for administrative user actions), Audit Management (activity logging).
- **Boundaries:** Does *not* manage passwords/tokens/OTPs (Authentication) or roles/permissions (Authorization).

---

## 4. Inventory Management Domain *(Deferred)*
- **Purpose:** Maintain accurate records of laboratory components, stock levels, lifecycle states, damage/loss inspections, discards, and procurement needs.
- **Responsibilities:**
  - Create, update, and view laboratory component records and classify components as `Normal` or `Restricted`.
  - Track available stock quantities as components are issued, returned, lost, or discarded.
  - Track component lifecycle states and record return inspection outcomes (`functional`, `damaged`, `lost`).
  - Discard damaged or unusable components.
  - Initiate procurement requests (containing required components, required quantities, and optional supporting justification) when stock is insufficient.
- **Owned Data:** Component catalog, `Normal`/`Restricted` classifications, stock quantities, component lifecycle/condition history, damage/loss inspection records, discard records, procurement request records.
- **Interactions:**
  - Collaborates with **Request Management** to check availability/classification and update stock/condition during issue and return.
  - Collaborates with **Approval Management** for `Admin` approval of procurement requests.
  - Collaborates with **Fine Management** when a returned component is `damaged` or `lost`.
  - Collaborates with **Audit Management** to log inventory changes.
- **Dependencies:** Authorization, Audit Management.
- **Boundaries:** Does *not* manage borrowing workflows (Request Management), approval decisions (Approval Management), fine calculations (Fine Management), or external purchasing/supplier/vendor/PO systems (out of scope).

---

## 5. Request Management Domain *(Deferred)*
- **Purpose:** Manage the end-to-end borrowing lifecycle from component request through validation, issuance, return, and status tracking.
- **Responsibilities:**
  - Accept component borrow requests from `Faculty` (all component types without `Admin` approval) and `Student` (`Normal` and `Restricted` components).
  - Support `Instructor` validation of `Student` component requests prior to `Admin` approval for `Restricted` components.
  - Track request statuses throughout the lifecycle (including `Rejected` if approval is denied).
  - Issue approved/available components to borrowers (`Instructor`).
  - Accept returned components and trigger `Instructor` inspection (`functional`, `damaged`, `lost`).
- **Owned Data:** Component borrow requests, request statuses, validation records, issuance records, return records.
- **Interactions:**
  - Collaborates with **Inventory Management** to verify availability and `Normal`/`Restricted` classification, decrement stock on issue, and update condition/stock on return.
  - Collaborates with **Approval Management** when a `Student` requests a `Restricted` component (after `Instructor` validation).
  - Collaborates with **Authorization** to enforce role and attribute rules (`Faculty` vs. `Student` workflows).
  - Collaborates with **Audit Management** to log request, issue, and return activities.
- **Dependencies:** Authorization, Inventory Management, Approval Management (conditional for `Student` `Restricted` requests), Audit Management.
- **Boundaries:** Does *not* own component stock master data, approval decision rules, or fine records.

---

## 6. Approval Management Domain *(Deferred)*
- **Purpose:** Govern `Admin` (`Lab Head = Lab Owner = Admin`) approval workflows for `Student` `Restricted` component requests and `Instructor` procurement requests.
- **Responsibilities:**
  - Route `Student` `Restricted` component requests (post-`Instructor` validation) and `Instructor` procurement requests to `Admin` for review (`Instructor` does *not* possess approval authority).
  - Record approval or rejection decisions (`Approved` / `Rejected`) and reasons.
- **Owned Data:** Approval tasks, approval decisions, approval history.
- **Interactions:**
  - Receives approval requests from **Request Management** (`Student` `Restricted` component requests) and **Inventory Management** (procurement requests).
  - Notifies requesting domains of `Approved` or `Rejected` outcomes.
  - Collaborates with **Audit Management** to log approval decisions.
- **Dependencies:** Authorization, Audit Management.
- **Boundaries:** Does *not* issue components, manage stock, or execute external procurement activities (Purchase Department/Vendor/PO systems are out of scope).

---

## 7. Fine Management Domain *(Deferred)*
- **Purpose:** Manage financial accountability when laboratory property is damaged or lost by `Student` or `Faculty` borrowers.
- **Responsibilities:**
  - Allow `Instructor` to create fine records when a returned component is inspected as `damaged` or `lost` (applicable to both `Student` and `Faculty`).
  - Maintain fine history for borrowers (`Student`, `Faculty`) and laboratory staff (`Instructor`, `Admin`).
  - Support future expansion for fine calculation rules, payment tracking, and fine settlement workflows (deferred from current detailed scope).
- **Owned Data:** Fine records, borrower/component/damage-or-loss references, payment status records (future expansion).
- **Interactions:**
  - Triggered by **Inventory Management** / **Request Management** when `Instructor` records a component as `damaged` or `lost`.
  - Collaborates with **Audit Management** to log fine creation and updates.
- **Dependencies:** Authorization, User Management (borrower reference), Inventory Management (damage/loss reference), Audit Management.
- **Boundaries:** Does *not* inspect components (Inventory Management) or process external payment gateways; detailed calculation and settlement rules are deferred.

---

## 8. Audit Management Domain *(Phase 1)*
- **Purpose:** Provide centralized traceability and operational monitoring across all system domains.
- **Responsibilities:**
  - Record authentication events (login, logout, refresh token invalidation, OTP events).
  - Record authorization events (permission validations, `SUSPENDED` access blocks, role/permission changes).
  - Record critical operational activities across all domains.
  - Provide system-wide audit and monitoring reports to `System Admin` and laboratory-specific reports and analytics to `Admin`.
- **Owned Data:** Activity logs, authentication logs, authorization logs, audit report views.
- **Interactions:**
  - Receives audit events from all other domains.
  - Validates access via **Authorization** before allowing `System Admin` (system-wide) or `Admin` (lab-specific) to view audit reports.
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
UserMgmt --> Auth : Status (ACTIVE / SUSPENDED / DEACTIVATED)
alt Valid credentials & ACTIVE or SUSPENDED
  Auth -> Auth : Generate JWT access & refresh tokens
  Auth -> Audit : Log successful authentication (with account status)
  Auth --> Client : Return tokens
  Client --> User : Session established\n(SUSPENDED blocked from protected ops by Authorization)
else Invalid credentials or DEACTIVATED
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

note over User, Auth : OTP is used strictly for:\n1) First-time login verification\n2) Password reset verification

User -> Client : Trigger first-time login or password reset
Client -> Auth : Request OTP generation
Auth -> Auth : Generate OTP with expiry window
Auth -> Audit : Log OTP generated
Auth --> Client : Expose OTP via internal/dev mechanism\n(no Email/SMS/WhatsApp)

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
actor "System Admin / Admin" as AdminActor
participant "Client" as Client
participant "Authentication" as Auth
participant "Authorization" as Authz
participant "User Management" as UserMgmt
participant "Audit Management" as Audit

note over AdminActor, UserMgmt : Administrator-driven only (no self-registration):\n- System Admin creates Admin accounts\n- Admin creates Instructor, Faculty, Student accounts

AdminActor -> Client : Enter new user details
Client -> Auth : Validate token
Auth --> Client : Identity valid
Client -> Authz : Validate permission & ACTIVE status (Create User)
Authz -> Audit : Log authorization check
alt Authorized
  Authz --> Client : Allowed
  Client -> UserMgmt : Create user account
  UserMgmt -> Audit : Log user creation activity
  UserMgmt --> Client : User created
  Client --> AdminActor : Confirmation
else Unauthorized or SUSPENDED
  Authz --> Client : Denied
  Client --> AdminActor : Access denied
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
actor Instructor
participant "Client" as Client
participant "Authorization" as Authz
participant "Request Management" as Request
participant "Inventory Management" as Inventory
participant "Approval Management" as Approval
participant "Audit Management" as Audit

Borrower -> Client : Request component(s)
Client -> Authz : Validate RBAC, ABAC & ACTIVE status
Authz -> Audit : Log authorization check
alt Authorized
  Client -> Request : Submit component request
  Request -> Inventory : Check availability & classification (Normal / Restricted)
  Inventory --> Request : Availability & classification
  alt Borrower is Student AND Component is Restricted
    Request -> Request : Route for Instructor Validation
    Instructor -> Request : Validate Student request
    Request -> Approval : Route to Admin (Lab Head) for Approval
    Request -> Request : Set status Pending Admin Approval
  else Faculty (Normal or Restricted) OR Student (Normal)
    Request -> Request : Set status Pending Issue
  end
  Request -> Audit : Log component request
  Request --> Client : Request submitted
  Client --> Borrower : Show request status
else Access denied or SUSPENDED
  Authz --> Client : Denied
  Client --> Borrower : Access denied
end
@enduml
```

## 6. Component Approval (Deferred)

```plantuml
@startuml
actor "Admin (Lab Head = Lab Owner)" as Admin
participant "Client" as Client
participant "Authorization" as Authz
participant "Approval Management" as Approval
participant "Request Management" as Request
participant "Audit Management" as Audit

Admin -> Client : Review validated Student Restricted request
Client -> Authz : Validate permission (Approve Request)
Authz -> Audit : Log authorization check
Client -> Approval : Record decision (Approved / Rejected)
alt Approved
  Approval -> Request : Update request status (Approved / Pending Issue)
else Rejected
  Approval -> Request : Update request status (Rejected)
end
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
Instructor -> Client : Record return & inspect (functional / damaged / lost)
Client -> Request : Process component return
Request -> Inventory : Record inspection & update stock/lifecycle
alt Component damaged or lost
  Inventory -> Inventory : Track component damage / loss
  opt Unusable component
    Inventory -> Inventory : Discard component
  end
  Note over Instructor, Fine : Applies to both Student and Faculty
  Instructor -> Fine : Create fine record (detailed calculation deferred)
  Fine -> Audit : Log fine record created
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

# Open Questions (ADR Candidates)

With the business and actor clarifications from [open-ended-question-clarification.md](../.copilot/open-ended-question-clarification.md) incorporated, the following **Security** and **Technical** ADR candidates remain to be decided before Domain Expansion and Technical Design:

## Security Decisions (ADR Candidates)
1. **Token Lifecycle & Refresh Persistence:** How should JWT access token expiration and refresh token rotation/invalidation on logout be managed using only PostgreSQL (since Redis is excluded)?
2. **ABAC Policy & Account Status Enforcement:** What attributes (user role, account status `ACTIVE`/`SUSPENDED`, laboratory association, component classification `Normal`/`Restricted`, stock levels) will ABAC evaluate, and should `SUSPENDED` blocking be enforced at the Authorization layer, an Edge/Gateway layer, or both?
3. **Audit Logging Guarantees:** Should audit logging be synchronous (strong consistency, potential latency) or asynchronous within Spring Boot (since Kafka/event streaming is excluded)?

## Technical Decisions (ADR Candidates)
4. **Microservice Granularity for Phase 1 vs. Deferred:** Should Phase 1 domains (`Authentication`, `Authorization`, `User Management`, `Audit Management`) be deployed as separate Spring Boot microservices from day one, or consolidated initially and split incrementally?
5. **Database Ownership Pattern:** Should each microservice use a separate PostgreSQL database instance, separate schemas within one PostgreSQL instance, or another isolation strategy?
6. **Inter-Service Communication & Consistency:** With REST as the communication style and no Kafka/event streaming, how will cross-domain workflows (e.g., Request → Inventory → Approval → Audit) handle partial failures and consistency?

---

# Result

## Purpose of this Blueprint
This Architecture Blueprint translates the functional requirements, use cases, and clarified business rules of the **Lab Management System** into a clear, modular, domain-oriented conceptual architecture—without premature technical or implementation details.

## Future Consumers
This document serves as the direct input for:
1. **Architecture Decision Records (ADRs):** Resolving the Security and Technical ADR candidates listed above.
2. **Domain Expansion Documents:** Detailing domain boundaries, invariants, and domain-level behaviors (starting with Phase 1 domains).
3. **Technical Design Documents:** Defining API contracts, data models, and service internals once ADRs and Domain Expansions are complete.

---

# Open-Ended Clarifications Required

Before proceeding to **Phase 1 Domain Expansion** and **Technical Design** (and later **Deferred Phases**), please clarify any of the following open-ended questions:

1. **First-Time Login & Initial Credentials:** Since user creation is administrator-driven and OTP is used for first-time login verification, how does a newly created user receive their initial credentials/temporary password, and what happens if they fail or skip first-time OTP verification?
2. **Password Reset Flow:** When a user requests a password reset using OTP, can `SUSPENDED` users reset their password (since they can still authenticate), or is password reset restricted to `ACTIVE` users only?
3. **System Admin Authentication & Bootstrapping:** Since `System Admin` is a non-real platform account used to bootstrap the system and manage `Admin` accounts, how is `System Admin` provisioned initially, and does it follow the same JWT/OTP/Account Status lifecycle as human users?
4. **Multi-Laboratory Data Isolation:** Since `System Admin` may manage multiple laboratory instances in the future (each with its own `Admin`), should Phase 1 user/audit/authorization models include a `laboratory` association from the start, or treat single-lab as implicit until multi-lab expansion?
5. **Instructor Validation Scope (Deferred):** In the `Student → Component Request → Instructor Validation → Admin Approval → Issue Component` workflow, what is the `Instructor` validating (e.g., stock availability, student eligibility, or request completeness), and can `Instructor` reject a `Student` request during validation before it reaches `Admin`? Also, do `Student` requests for `Normal` components require `Instructor` validation or go directly to `Pending Issue`?
6. **Lost Component Lifecycle (Deferred):** When an `Instructor` marks a returned component as `lost` (and creates a fine record), how should `lost` be reflected in Inventory stock and component lifecycle compared to `damaged` and `discarded`?
7. **Token Invalidation on Suspension / Deactivation:** If an `Admin` changes an already logged-in user's status to `SUSPENDED` or `DEACTIVATED`, should existing active refresh tokens be invalidated immediately, or is blocking at the next token refresh / authorization check sufficient?
