# Requirements Document
## Lab Management System

---

# 1. Context

This project aims to build a **Lab Management System** for a college laboratory. The system should accurately reflect the real-world processes followed within the laboratory and provide a digital platform for managing laboratory operations.

The laboratory is responsible for:

- Maintaining inventory and component stock.
- Handling component requests from students and faculty.
- Issuing and receiving laboratory components.
- Tracking component damage, fines, and stock movement.
- Managing procurement requests and approval workflows.
- Managing users, permissions, and operational activities.

### Current Real-World Workflow

**Instructor**

- Maintains inventory and stock.
- Processes component requests.
- Issues components.
- Accepts returned components.
- Inspects returned components.
- Creates procurement requests when stock is insufficient.
- Discards damaged or unusable components.

**Faculty**

- Can access all laboratory components.
- Can request and borrow components.

**Student**

- Can request laboratory components.
- Has restricted access to certain items.
- May be fined for damaged components.

**Lab Owner / Admin**

- Oversees laboratory operations.
- Approves and manages laboratory activities.
- Manages users and permissions.

**Lab Head Approval**

Certain expensive, restricted, or limited-stock components require approval before being issued to students.

### Business Objectives

The system should provide visibility and control over:

- Inventory movement
- Component issuance and return
- Damaged component tracking
- Fine management
- User management
- Authorization and access control
- Approval workflows
- Operational monitoring and auditing

---

# 2. Goals

## 2.1 Project Goals

The system should:

- Manage laboratory inventory and component lifecycle.
- Support request, approval, issuance, return, and fine workflows.
- Provide role-based and attribute-based authorization.
- Handle concurrent user activity safely.
- Maintain clear ownership of responsibilities.
- Be easy to understand, maintain, and extend.
- Model real-world laboratory operations accurately.

## 2.2 Learning Goals

This project is primarily a learning-oriented system intended to help understand and implement:

- Authentication systems
- Authorization mechanisms
- Role-Based Access Control (RBAC)
- Attribute-Based Access Control (ABAC)
- OTP workflows
- JWT token lifecycle management
- Refresh token management
- Modular application design
- Microservice architecture
- Agentic AI development workflows
- Documentation-driven development
- Incremental system design

The project should be built progressively as concepts are learned rather than attempting to implement all functionality at once.

## 2.3 Agentic Development Goals

The project will be developed using AI-assisted workflows inspired by GH-600 concepts.

The AI agent should:

- Follow the defined design stages.
- Respect architectural boundaries.
- Generate outputs appropriate to the current phase.
- Avoid introducing unnecessary complexity.
- Support learning rather than replacing understanding.

## 2.4 Current Learning Focus (Phase 1)
Included:
- Authentication
- JWT
- Refresh Tokens
- OTP Management
- User Management
- RBAC
- ABAC
Deferred:
- Inventory Management
- Request Management
- Approval Workflow
- Fine Management
- Procurement

---

# 3. Scope

## Included

### Security & Identity

- Authentication
- JWT Access Tokens
- Refresh Tokens
- OTP Verification
- User Management

### Authorization

- Role-Based Access Control (RBAC)
- Attribute-Based Access Control (ABAC)
- Role Assignment
- Permission Management

### Inventory Management

- Component Management
- Stock Tracking
- Component Request Workflow
- Issue Workflow
- Return Workflow
- Damage Tracking
- Fine Management

### Operations

- Approval Workflows
- Audit Logging
- Activity Monitoring

### Engineering

- Spring Microservices
- Angular Frontend
- PostgreSQL Database
- REST APIs
- Docker Containerization
- Git & GitHub Version Control

## Not Included

### Authentication

- Multi-Factor Authentication (MFA)
- OAuth2
- OpenID Connect
- Single Sign-On (SSO)

### Infrastructure

- Redis Caching
- Kafka/Event Streaming
- Kubernetes
- Service Mesh

### Deployment

- Production Deployment
- CI/CD Pipelines
- Cloud Infrastructure

### AI Features

- AI Assistants
- AI Agents within the application
- Intelligent Recommendations

---

# 4. Technology Preferences and Constraints

| Category | Technology |
|-----------|------------|
| Frontend | Angular |
| Backend | Spring Boot Microservices |
| Database | PostgreSQL |
| Authentication | JWT |
| API Style | REST |
| Containerization | Docker |
| Version Control | Git & GitHub |

---

# 5. Actors

| Actor | Description |
|---------|-------------|
| System Admin | System owner account responsible for platform administration. Not a real user. |
| Admin | Laboratory owner or laboratory head responsible for overall operations. |
| Instructor | Maintains inventory, issues components, processes returns, and handles procurement requests. |
| Faculty | Can access and request laboratory components, including restricted components. |
| Student | Can request and borrow approved laboratory components. |

---

# 6. Functional Requirements

## 6.1 Authentication (High)

- Login
- Logout
- JWT Access Tokens
- Refresh Tokens
- Token Validation
- Token Revocation

## 6.2 OTP Management (High)

- Generate OTP
- Verify OTP
- OTP Expiry

## 6.3 User Management (High)

- Create Users
- Update Users
- View Users
- Suspend Users
- Deactivate Users
- Profile Management

## 6.4 Authorization (High)

- RBAC
- ABAC
- Role Assignment
- Permission Management
- Permission Validation

## 6.5 Inventory Management (High)

- Component Management
- Stock Tracking
- Component Lifecycle Tracking
- Damage Tracking
- Discard Management

## 6.6 Request Management (High)

- Component Requests
- Approval Workflow
- Component Issue
- Component Return
- Request Status Tracking

## 6.7 Fine Management (Medium)

- Fine Calculation
- Fine History
- Payment Status Tracking

## 6.8 Monitoring and Audit (High)

- Activity Logging
- Authentication Logging
- Authorization Logging
- Audit Reports

---

# 7. Quality Requirements

## Security

- Only authenticated users may access protected functionality.
- Authorization must be validated before executing protected actions.
- Sensitive operations must be auditable.

## Maintainability

- The solution should remain understandable for an individual developer.
- The project should prioritize clarity over optimization.

## Modularity

- Business domains should remain loosely coupled.
- New features should not require major changes to unrelated modules.

## Scalability

- New modules should be easily added.
- Authorization should support additional roles and permissions in the future.

## Separation of Concerns

- Domains should have clearly defined responsibilities.
- Business logic should remain independent from infrastructure concerns.

## Auditability

- Critical actions should be logged.
- Authentication and authorization events should be traceable.

## Extensibility

The architecture should allow future support for:

- Multiple roles per user
- OAuth authentication
- MFA support
- Notification services
- Inventory forecasting

---

# 8. Constraints

- Intended for learning purposes.
- Not intended for production deployment.
- More advanced than a basic CRUD application.
- Simpler than a large-scale enterprise system.
- Relational database only.
- One role per user.
- No AI functionality inside the application for the current version.
- Features should be implemented incrementally.
- Understanding and learning take priority over feature completion.

---

# Deliverables Generated From This Document

1. Use Case Model
2. Architecture Blueprint
3. Architecture Decision Records (ADRs)
4. Domain Expansion Documents
5. Technical Design Documents
6. Implementation Plan