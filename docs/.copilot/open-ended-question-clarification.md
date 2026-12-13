# Clarifications for Open Questions
## 1. System Admin vs Admin Boundaries
### System Admin

The System Admin is a platform-level account and represents the owner of the overall system. It is not associated with the day-to-day operation of any specific laboratory.

- Responsibilities:

Bootstrap the system during initial setup.
Create and manage laboratory instances.
Create and manage Admin accounts.
View system-wide audit and monitoring information.
Manage platform-level configurations.
Access all laboratory data across the system.

- Current Assumption:

The current implementation contains a single laboratory and a single Admin.
Future expansion may support multiple laboratories.
Each laboratory will have its own Admin account.
Only the System Admin can create or remove Admin accounts.
Admin

### The Admin represents the owner or head of a laboratory.

- Responsibilities:

Manage laboratory operations.
Create and manage Instructor, Faculty, and Student accounts.
Approve restricted component requests.
Approve procurement requests.
Monitor laboratory activity.
View laboratory-specific reports and analytics.

### 2. OTP Scope and Usage
- OTP Delivery

The current version will not integrate with external notification services such as:

Email
SMS
WhatsApp

OTP values may be exposed through application notifications, alerts, logs, or other development-friendly mechanisms.

- OTP Usage

OTP is used only for:

First-time login verification
Password reset verification

OTP is not used for:

Multi-factor authentication (MFA)
Regular login verification
Component issuance approval
Authorization workflows

### 3. Lab Head vs Admin Identity

For this system:

- Lab Head = Lab Owner = Admin


They represent the same actor.

Approval authority for restricted components and procurement requests belongs to the Admin.

Instructors do not possess approval authority for these workflows.

#### 4. Restricted Component Approval Rules
- Faculty

Faculty members may request and access all component types.

Faculty requests do not require Admin approval for restricted components.

- Students

Students may:

View restricted components.
Request restricted components.

Request workflow:

Student
    ↓
Component Request
    ↓
Instructor Validation
    ↓
Admin Approval
    ↓
Issue Component


If approval is rejected:

Request Status = Rejected

Restricted Components

During inventory management, an Instructor may classify a component as:

Normal
Restricted

Restricted components always require Admin approval before being issued to students.

### 5. Fine Management Rules
- Fine Assessment

When a component is returned:

Instructor inspects the component.
Instructor determines whether the component:
Is functional
Is damaged
Is lost

If damaged or lost:

The Instructor creates a fine record.
Future Expansion

Fine calculation rules, payment tracking, and fine settlement workflows have not yet been defined.

- For the current phase:

Fine Management should remain part of the Architecture Blueprint.
Detailed implementation and business rules can be deferred to future phases.
Applicability

- Fines may be applied to:

Students
Faculty

if laboratory property is damaged or lost.

### 6. User Creation Model

Self-registration is not supported.

Account creation is administrator-driven.

- Admin Responsibilities

The Admin can:

Create Student accounts
Create Faculty accounts
Create Instructor accounts
System Admin Responsibilities

- The System Admin can:

Create Admin accounts
### 7. Token Revocation and Account Suspension
- Logout

Logout invalidates the user's active refresh token.

- Explicit Token Revocation

Explicit token revocation beyond logout is not required in the current version.

The concept may be revisited in future iterations.

- Account Suspension

The system supports temporary user suspension.

- When suspended:

Authentication remains valid.
Existing accounts remain intact.
The user may log in.
The user is blocked from performing protected application operations.

This behavior allows administrators to temporarily restrict access without deleting user information.

### 8. Procurement Approval Workflow
- Procurement Request Creation

The Instructor is responsible for identifying inventory shortages and creating procurement requests.

A procurement request contains:

Required components
Required quantities
Supporting justification (optional)
Approval Workflow
Instructor
    ↓
Create Procurement Request
    ↓
Admin Review
    ↓
Approval / Rejection

Approved Requests

After approval:

The request is marked as Approved.
The Instructor may proceed with procurement activities.
Out of Scope

Integration with:

Purchase Department
Supplier Management
Vendor Management
Purchase Order Systems

is outside the scope of the current implementation.

Additional Business Rule I Would Add

You should add this before generating the Architecture Blueprint:

- Account Status Rules

Possible account states:

ACTIVE
SUSPENDED
DEACTIVATED

- ACTIVE
User can authenticate.
User can perform authorized operations.
- SUSPENDED
User may authenticate.
User cannot perform business operations.
- DEACTIVATED
User cannot authenticate.
User cannot perform operations.

This aligns with the suspension behavior you described and removes ambiguity for future architecture and authorization design.

Overall, these clarifications are strong enough for the agent to proceed to the Architecture Blueprint stage without making dangerous assumptions.