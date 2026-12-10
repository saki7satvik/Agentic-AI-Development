# Use Case Model
## Lab Management System

---

# Overview

This Use Case Model defines what the **Lab Management System** allows its users and system actors to do, based strictly on [requirements.md](./requirement/requirements.md).

Its purpose is to:
- Identify all actors interacting with the system and their responsibilities.
- Identify all major system use cases across all functional requirements.
- Map actors to the use cases they can perform.
- Capture relationships (`<<include>>`, `<<extend>>`, and dependencies) between use cases.
- Serve as the intermediate artifact between [requirements.md](./requirement/requirements.md) and the Architecture Blueprint, without introducing architectural, technical, or implementation details.

> **Note on Learning Phases:** [requirements.md](./requirement/requirements.md) marks Authentication, OTP Management, User Management, and Authorization (RBAC/ABAC) as the **Phase 1** learning focus, while Inventory Management, Request Management, Fine Management, and Procurement are **Deferred** to later phases. All functional requirements are represented in this Use Case Model for complete requirement coverage.

---

# Actors

| Actor | Type | Description | Responsibilities |
|---|---|---|---|
| **System Admin** | Non-human / Platform Account | System owner account responsible for platform administration. Not a real user. | - Platform-level administration.<br>- Initial/top-level system setup and oversight (exact boundaries with Admin are noted in Open Questions). |
| **Admin** | Human (Lab Owner / Lab Head) | Laboratory owner or laboratory head responsible for overall laboratory operations. | - Oversee laboratory operations.<br>- Approve and manage laboratory activities.<br>- Approve requests for expensive, restricted, or limited-stock components.<br>- Approve procurement requests.<br>- Manage users, roles, and permissions.<br>- Access audit reports and operational monitoring. |
| **Instructor** | Human (Staff) | Laboratory staff responsible for day-to-day inventory and component operations. | - Maintain inventory and component stock.<br>- Process component requests.<br>- Issue components to borrowers.<br>- Accept and inspect returned components.<br>- Track component damage and discard unusable components.<br>- Create procurement requests when stock is insufficient. |
| **Faculty** | Human (Borrower) | Academic staff who use laboratory components. | - View/access all laboratory components, including restricted components.<br>- Request and borrow laboratory components.<br>- Return borrowed components.<br>- Manage own profile and authentication session. |
| **Student** | Human (Borrower) | Student users who borrow approved laboratory components. | - Request and borrow approved laboratory components (with restricted access to certain items).<br>- Return borrowed components.<br>- View own fine history and payment status when fined for damaged components.<br>- Manage own profile and authentication session. |

*Note: Time/system-triggered behaviors (such as automatic OTP expiry and automatic audit event logging) are represented within the relevant use cases rather than inventing an unstated "System/Timer" actor.*

---

# Use Cases

Use cases are organized by the functional areas defined in Section 6 of [requirements.md](./requirement/requirements.md).

## 1. Authentication
- **UC-01: Login** — Authenticate a user and establish an authenticated session with access and refresh tokens.
- **UC-02: Logout** — End the user's current authenticated session.
- **UC-03: Refresh Access Token** — Obtain a new access token using a valid refresh token.
- **UC-04: Validate Token** — Verify the authenticity and validity of an access or refresh token.
- **UC-05: Revoke Token** — Invalidate an active token so it can no longer be used.

## 2. OTP Management
- **UC-06: Generate OTP** — Generate a one-time password for verification.
- **UC-07: Verify OTP** — Validate a submitted OTP against the generated OTP.
- **UC-08: Expire OTP** — Automatically invalidate an OTP after its validity period elapses.

## 3. User Management
- **UC-09: Create User** — Register or create a new user account in the system.
- **UC-10: Update User** — Modify existing user account details.
- **UC-11: View Users** — View user account information and listings.
- **UC-12: Suspend User** — Temporarily restrict a user account from accessing the system.
- **UC-13: Deactivate User** — Permanently or indefinitely disable a user account.
- **UC-14: Manage Profile** — Allow an authenticated user to view and update their own profile information.

## 4. Authorization
- **UC-15: Assign Role** — Assign a role to a user (one role per user, per system constraints).
- **UC-16: Manage Permissions** — Define and maintain permissions and access policies (RBAC and ABAC).
- **UC-17: Validate Permission** — Evaluate RBAC and ABAC rules before allowing a protected action.

## 5. Inventory Management
- **UC-18: Manage Components** — Add, update, and view laboratory component records.
- **UC-19: Track Stock** — Monitor and update available component stock quantities.
- **UC-20: Track Component Lifecycle** — Track the state and history of components across their lifecycle.
- **UC-21: Track Component Damage** — Inspect returned components and record damage details.
- **UC-22: Discard Component** — Mark and remove damaged or unusable components from active inventory.
- **UC-23: Create Procurement Request** — Submit a procurement request when component stock is insufficient.

## 6. Request Management
- **UC-24: Request Component** — Submit a request to borrow one or more laboratory components.
- **UC-25: Approve Request** — Review and approve or reject requests (component requests requiring Lab Head/Admin approval, or procurement requests).
- **UC-26: Issue Component** — Hand over approved/available components to the requesting Faculty or Student.
- **UC-27: Return Component** — Receive borrowed components back into the laboratory.
- **UC-28: Track Request Status** — View the current status and progress of component or procurement requests.

## 7. Fine Management
- **UC-29: Calculate Fine** — Determine the fine amount for damaged components (for Students).
- **UC-30: View Fine History** — View past and current fines.
- **UC-31: Track Fine Payment Status** — Track and update whether a fine has been paid or remains pending.

## 8. Monitoring and Audit
- **UC-32: Log Activity** — Record operational activities performed in the system.
- **UC-33: Log Authentication Events** — Record login, logout, token, and OTP authentication events.
- **UC-34: Log Authorization Events** — Record permission checks, role assignments, and access decisions.
- **UC-35: View Audit Reports** — Review audit trails and operational monitoring reports.

---

# Actor Responsibility Matrix

Legend: **P** = Primary Actor (initiates/performs), **S** = Secondary / Supporting or Subject where applicable, **—** = Not applicable / Not specified in requirements.

| Use Case ID | Use Case | System Admin | Admin | Instructor | Faculty | Student |
|---|---|---|---|---|---|---|
| UC-01 | Login | P | P | P | P | P |
| UC-02 | Logout | P | P | P | P | P |
| UC-03 | Refresh Access Token | P | P | P | P | P |
| UC-04 | Validate Token | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-05 | Revoke Token | P | P | — | — | — |
| UC-06 | Generate OTP | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* |
| UC-07 | Verify OTP | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* | — *(See Q2)* |
| UC-08 | Expire OTP | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-09 | Create User | P | P | — | — | — |
| UC-10 | Update User | P | P | — | — | — |
| UC-11 | View Users | P | P | — | — | — |
| UC-12 | Suspend User | P | P | — | — | — |
| UC-13 | Deactivate User | P | P | — | — | — |
| UC-14 | Manage Profile | — | P | P | P | P |
| UC-15 | Assign Role | P | P | — | — | — |
| UC-16 | Manage Permissions | P | P | — | — | — |
| UC-17 | Validate Permission | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-18 | Manage Components | — | — | P | — | — |
| UC-19 | Track Stock | — | — | P | — | — |
| UC-20 | Track Component Lifecycle | — | — | P | — | — |
| UC-21 | Track Component Damage | — | — | P | — | — |
| UC-22 | Discard Component | — | — | P | — | — |
| UC-23 | Create Procurement Request | — | — | P | — | — |
| UC-24 | Request Component | — | — | — | P | P |
| UC-25 | Approve Request | — | P | P *(Process)* | — | — |
| UC-26 | Issue Component | — | — | P | — | — |
| UC-27 | Return Component | — | — | P *(Accept)* | P *(Return)* | P *(Return)* |
| UC-28 | Track Request Status | — | P | P | P | P |
| UC-29 | Calculate Fine | — | — *(See Q5)* | — *(See Q5)* | — | — |
| UC-30 | View Fine History | — | P *(See Q5)* | P *(See Q5)* | — | P |
| UC-31 | Track Fine Payment Status | — | P *(See Q5)* | P *(See Q5)* | — | P *(View)* |
| UC-32 | Log Activity | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-33 | Log Authentication Events | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-34 | Log Authorization Events | — *(System)* | — *(System)* | — *(System)* | — *(System)* | — *(System)* |
| UC-35 | View Audit Reports | P | P | — | — | — |

---

# Use Case Diagram

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "System Admin" as SysAdmin
actor "Admin" as Admin
actor "Instructor" as Instructor
actor "Faculty" as Faculty
actor "Student" as Student

rectangle "Lab Management System" {

  ' Authentication & OTP
  usecase "UC-01: Login" as UC01
  usecase "UC-02: Logout" as UC02
  usecase "UC-03: Refresh Access Token" as UC03
  usecase "UC-04: Validate Token" as UC04
  usecase "UC-05: Revoke Token" as UC05
  usecase "UC-06: Generate OTP" as UC06
  usecase "UC-07: Verify OTP" as UC07
  usecase "UC-08: Expire OTP" as UC08

  ' User & Authorization Management
  usecase "UC-09: Create User" as UC09
  usecase "UC-10: Update User" as UC10
  usecase "UC-11: View Users" as UC11
  usecase "UC-12: Suspend User" as UC12
  usecase "UC-13: Deactivate User" as UC13
  usecase "UC-14: Manage Profile" as UC14
  usecase "UC-15: Assign Role" as UC15
  usecase "UC-16: Manage Permissions" as UC16
  usecase "UC-17: Validate Permission" as UC17

  ' Inventory Management
  usecase "UC-18: Manage Components" as UC18
  usecase "UC-19: Track Stock" as UC19
  usecase "UC-20: Track Component Lifecycle" as UC20
  usecase "UC-21: Track Component Damage" as UC21
  usecase "UC-22: Discard Component" as UC22
  usecase "UC-23: Create Procurement Request" as UC23

  ' Request & Borrowing Workflow
  usecase "UC-24: Request Component" as UC24
  usecase "UC-25: Approve Request" as UC25
  usecase "UC-26: Issue Component" as UC26
  usecase "UC-27: Return Component" as UC27
  usecase "UC-28: Track Request Status" as UC28

  ' Fine Management
  usecase "UC-29: Calculate Fine" as UC29
  usecase "UC-30: View Fine History" as UC30
  usecase "UC-31: Track Fine Payment Status" as UC31

  ' Monitoring & Audit
  usecase "UC-32: Log Activity" as UC32
  usecase "UC-33: Log Authentication Events" as UC33
  usecase "UC-34: Log Authorization Events" as UC34
  usecase "UC-35: View Audit Reports" as UC35
}

' Actor Associations
SysAdmin --> UC01
SysAdmin --> UC02
SysAdmin --> UC03
SysAdmin --> UC05
SysAdmin --> UC09
SysAdmin --> UC10
SysAdmin --> UC11
SysAdmin --> UC12
SysAdmin --> UC13
SysAdmin --> UC15
SysAdmin --> UC16
SysAdmin --> UC35

Admin --> UC01
Admin --> UC02
Admin --> UC03
Admin --> UC05
Admin --> UC09
Admin --> UC10
Admin --> UC11
Admin --> UC12
Admin --> UC13
Admin --> UC14
Admin --> UC15
Admin --> UC16
Admin --> UC25
Admin --> UC28
Admin --> UC30
Admin --> UC31
Admin --> UC35

Instructor --> UC01
Instructor --> UC02
Instructor --> UC03
Instructor --> UC14
Instructor --> UC18
Instructor --> UC19
Instructor --> UC20
Instructor --> UC21
Instructor --> UC22
Instructor --> UC23
Instructor --> UC25
Instructor --> UC26
Instructor --> UC27
Instructor --> UC28
Instructor --> UC30
Instructor --> UC31

Faculty --> UC01
Faculty --> UC02
Faculty --> UC03
Faculty --> UC14
Faculty --> UC24
Faculty --> UC27
Faculty --> UC28

Student --> UC01
Student --> UC02
Student --> UC03
Student --> UC14
Student --> UC24
Student --> UC27
Student --> UC28
Student --> UC30
Student --> UC31

' Include Relationships
UC01 ..> UC33 : <<include>>
UC02 ..> UC05 : <<include>>
UC02 ..> UC33 : <<include>>
UC03 ..> UC04 : <<include>>
UC17 ..> UC34 : <<include>>
UC27 ..> UC21 : <<include>>

' Extend Relationships
UC23 ..> UC19 : <<extend>>\n[stock insufficient]
UC25 ..> UC24 : <<extend>>\n[restricted/expensive/limited]
UC29 ..> UC21 : <<extend>>\n[damaged by student]
UC22 ..> UC21 : <<extend>>\n[unusable component]
UC08 ..> UC06 : <<extend>>\n[validity period elapsed]

@enduml
```

---

# Use Case Descriptions

## Authentication

### UC-01: Login
- **Actors:** System Admin, Admin, Instructor, Faculty, Student
- **Description:** Authenticates a user and issues JWT access and refresh tokens for accessing protected functionality.
- **Relationships:**
  - `<<include>>` UC-33 (Log Authentication Events)
  - Dependency: Suspended or deactivated users (UC-12, UC-13) cannot establish an active session.

### UC-02: Logout
- **Actors:** System Admin, Admin, Instructor, Faculty, Student
- **Description:** Terminates the user's authenticated session.
- **Relationships:**
  - `<<include>>` UC-05 (Revoke Token)
  - `<<include>>` UC-33 (Log Authentication Events)
  - Dependency: Requires an active authenticated session from UC-01 (Login).

### UC-03: Refresh Access Token
- **Actors:** System Admin, Admin, Instructor, Faculty, Student
- **Description:** Issues a new JWT access token when presented with a valid, non-revoked refresh token.
- **Relationships:**
  - `<<include>>` UC-04 (Validate Token)
  - `<<include>>` UC-33 (Log Authentication Events)
  - Dependency: Requires tokens issued via UC-01 (Login).

### UC-04: Validate Token
- **Actors:** System-internal (invoked during protected requests and token refresh)
- **Description:** Verifies that a JWT access token or refresh token is authentic, unexpired, and not revoked.
- **Relationships:**
  - Included by UC-03 (Refresh Access Token); prerequisite for protected use cases.

### UC-05: Revoke Token
- **Actors:** System Admin, Admin (or triggered by UC-02 Logout)
- **Description:** Explicitly invalidates a refresh or access token so it can no longer be used for authentication or token refresh.
- **Relationships:**
  - Included by UC-02 (Logout).
  - `<<include>>` UC-33 (Log Authentication Events).

---

## OTP Management

### UC-06: Generate OTP
- **Actors:** Pending clarification (see Open Questions Q2)
- **Description:** Generates a time-bound one-time password for verification workflows.
- **Relationships:**
  - `<<include>>` UC-33 (Log Authentication Events)

### UC-07: Verify OTP
- **Actors:** Pending clarification (see Open Questions Q2)
- **Description:** Checks a user-provided OTP against the active generated OTP and confirms whether it is valid and unexpired.
- **Relationships:**
  - `<<include>>` UC-33 (Log Authentication Events)
  - Dependency: Requires an active OTP from UC-06 (Generate OTP) that has not triggered UC-08 (Expire OTP).

### UC-08: Expire OTP
- **Actors:** System-internal
- **Description:** Invalidates a generated OTP once its configured expiry window has elapsed.
- **Relationships:**
  - `<<extend>>` UC-06 (Generate OTP) when the validity period elapses without verification.

---

## User Management

### UC-09: Create User
- **Actors:** System Admin, Admin
- **Description:** Creates a new user account in the system.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

### UC-10: Update User
- **Actors:** System Admin, Admin
- **Description:** Updates account details of an existing user.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Requires an existing user created via UC-09 (Create User).

### UC-11: View Users
- **Actors:** System Admin, Admin
- **Description:** Retrieves and views user accounts and their statuses.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)

### UC-12: Suspend User
- **Actors:** System Admin, Admin
- **Description:** Temporarily suspends a user account, preventing access until restored.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Requires an existing user from UC-09 (Create User).

### UC-13: Deactivate User
- **Actors:** System Admin, Admin
- **Description:** Deactivates a user account so it can no longer access the system.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Requires an existing user from UC-09 (Create User).

### UC-14: Manage Profile
- **Actors:** Admin, Instructor, Faculty, Student
- **Description:** Allows an authenticated user to view and update their own profile details.
- **Relationships:**
  - `<<include>>` UC-04 (Validate Token), UC-32 (Log Activity)

---

## Authorization

### UC-15: Assign Role
- **Actors:** System Admin, Admin
- **Description:** Assigns a role to a user (constrained to one role per user in the current version).
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-34 (Log Authorization Events)
  - Dependency: Requires an existing user from UC-09 (Create User).

### UC-16: Manage Permissions
- **Actors:** System Admin, Admin
- **Description:** Defines and updates RBAC role permissions and ABAC access attributes/rules.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-34 (Log Authorization Events)

### UC-17: Validate Permission
- **Actors:** System-internal (invoked on protected actions)
- **Description:** Evaluates RBAC and ABAC rules to verify whether the authenticated actor is authorized to perform the requested action.
- **Relationships:**
  - `<<include>>` UC-34 (Log Authorization Events)
  - Dependency: Requires a valid authenticated identity from UC-04 (Validate Token).

---

## Inventory Management

### UC-18: Manage Components
- **Actors:** Instructor
- **Description:** Creates, updates, and views laboratory components in the inventory.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

### UC-19: Track Stock
- **Actors:** Instructor
- **Description:** Monitors and updates available stock quantities as components are added, issued, returned, or discarded.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)
  - Dependency: Operates on components from UC-18 (Manage Components).

### UC-20: Track Component Lifecycle
- **Actors:** Instructor
- **Description:** Tracks the lifecycle status and movement history of laboratory components (available, issued, damaged, discarded).
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)
  - Dependency: Updated by UC-26 (Issue Component), UC-27 (Return Component), UC-21 (Track Component Damage), and UC-22 (Discard Component).

### UC-21: Track Component Damage
- **Actors:** Instructor
- **Description:** Inspects returned components and records any damage found.
- **Relationships:**
  - Included by UC-27 (Return Component) during inspection of returned items.
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

### UC-22: Discard Component
- **Actors:** Instructor
- **Description:** Removes damaged or unusable components from active laboratory inventory.
- **Relationships:**
  - `<<extend>>` UC-21 (Track Component Damage) when a component is determined to be unusable.
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

### UC-23: Create Procurement Request
- **Actors:** Instructor
- **Description:** Creates a procurement request when laboratory component stock is insufficient.
- **Relationships:**
  - `<<extend>>` UC-19 (Track Stock) when stock falls below required levels.
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

---

## Request Management

### UC-24: Request Component
- **Actors:** Faculty, Student
- **Description:** Submits a request to borrow laboratory components. Faculty can request all components (including restricted items); Students have restricted access to certain items.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

### UC-25: Approve Request
- **Actors:** Admin (Lab Head), Instructor (processes standard requests)
- **Description:** Reviews and approves or rejects component requests (especially expensive, restricted, or limited-stock components for Students) and procurement requests.
- **Relationships:**
  - `<<extend>>` UC-24 (Request Component) when approval is required.
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Can also approve procurement requests created via UC-23 (Create Procurement Request).

### UC-26: Issue Component
- **Actors:** Instructor
- **Description:** Issues requested (and approved, where required) components to Faculty or Students and updates stock.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Requires UC-24 (Request Component) and, when applicable, UC-25 (Approve Request).

### UC-27: Return Component
- **Actors:** Instructor (accepts return), Faculty (returns), Student (returns)
- **Description:** Processes the return of borrowed laboratory components and triggers inspection.
- **Relationships:**
  - `<<include>>` UC-21 (Track Component Damage) for inspection upon return.
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)
  - Dependency: Requires prior issuance via UC-26 (Issue Component).

### UC-28: Track Request Status
- **Actors:** Admin, Instructor, Faculty, Student
- **Description:** Views the current status and history of component or procurement requests.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)
  - Dependency: Tracks requests created in UC-24 (Request Component) or UC-23 (Create Procurement Request).

---

## Fine Management

### UC-29: Calculate Fine
- **Actors:** System-internal or Instructor/Admin (see Open Questions Q5)
- **Description:** Calculates the fine applicable when a Student returns a damaged component.
- **Relationships:**
  - `<<extend>>` UC-21 (Track Component Damage) when damage is attributed to a Student.
  - `<<include>>` UC-32 (Log Activity)

### UC-30: View Fine History
- **Actors:** Admin, Instructor, Student
- **Description:** Views historical and active fine records.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)

### UC-31: Track Fine Payment Status
- **Actors:** Admin, Instructor, Student (view own status)
- **Description:** Tracks whether fines are unpaid or paid.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission), UC-32 (Log Activity)

---

## Monitoring and Audit

### UC-32: Log Activity
- **Actors:** System-internal
- **Description:** Records operational actions performed across the system for traceability and auditing.

### UC-33: Log Authentication Events
- **Actors:** System-internal
- **Description:** Records authentication events including login, logout, token refresh/revocation, and OTP actions.

### UC-34: Log Authorization Events
- **Actors:** System-internal
- **Description:** Records authorization checks, permission validations, and role/permission changes.

### UC-35: View Audit Reports
- **Actors:** System Admin, Admin
- **Description:** Views audit logs and generated audit reports covering system activity, authentication, and authorization events.
- **Relationships:**
  - `<<include>>` UC-17 (Validate Permission)
  - Dependency: Reads data recorded by UC-32, UC-33, and UC-34.

---

# Open Questions

The following ambiguities and unstated business rules were identified in [requirements.md](./requirement/requirements.md) and require clarification before or during the Architecture Blueprint phase:

1. **System Admin vs. Admin Boundaries:** Both `System Admin` ("system owner account responsible for platform administration, not a real user") and `Admin` ("laboratory owner or laboratory head") are defined. What exact actions are exclusive to `System Admin` versus `Admin` (e.g., creating the initial `Admin`, revoking tokens, viewing audit reports, managing RBAC/ABAC policies)?
2. **OTP Trigger & Scope:** [requirements.md](./requirement/requirements.md) specifies OTP Generation, Verification, and Expiry, while also stating MFA is Not Included. Which specific workflows use OTP (e.g., user registration/activation, password reset, login verification, or component issuance/return)?
3. **Lab Head vs. Admin Identity:** Section 1 mentions "Lab Head Approval" and "Lab Owner / Admin", while Section 5 lists `Admin` as "Laboratory owner or laboratory head". Should "Lab Head" always be treated as the `Admin` actor, or can an `Instructor` also hold approval authority for certain requests?
4. **Component Approval Rules:** Which component requests require `Admin` (Lab Head) approval versus direct processing by an `Instructor`? Does `Faculty` ever require approval for restricted/expensive items, or only `Student`?
5. **Fine Management Ownership & Rules:** Who calculates fines (automatic rule vs. `Instructor` vs. `Admin`) and who updates fine payment status? Can `Faculty` also be fined for damaged components, or only `Student`?
6. **Self-Registration vs. Admin User Creation:** Can `Student` or `Faculty` self-register, or are all user accounts created exclusively by `System Admin` / `Admin`?
7. **Token Revocation Scope:** Can regular users (`Instructor`, `Faculty`, `Student`) revoke their own refresh tokens (beyond logging out), or is explicit token revocation restricted to `System Admin` / `Admin`?
8. **Procurement Approval Workflow:** Who approves procurement requests created by `Instructor` (`Admin` only?), and what happens once a procurement request is approved?
