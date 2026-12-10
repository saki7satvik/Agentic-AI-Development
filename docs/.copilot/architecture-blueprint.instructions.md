# Copilot Instructions - Architecture Blueprint Generation
## A. Goal
Generate an Architecture Blueprint using:
- Requirements Document
- Use Case Model
The purpose of this phase is to define how the system should be organized at a conceptual level.
The blueprint should describe:
- Domains
- Responsibilities
- Interactions
- System structure
The blueprint must not contain implementation details.
---
## B. Inputs
### Required Inputs
- requirements.md
- use-case-model.md
### Source Priority
1. requirements.md
2. use-case-model.md
Requirements take precedence if conflicts exist.
---
## C. Focus Areas
### Business Context
Understand:
- Why the system exists
- Who uses it
- Main business workflows
---
### Domain Discovery
Identify major domains.
Examples:
- Authentication
- Authorization
- User Management
- Inventory Management
- Request Management
- Approval Management
- Fine Management
- Audit Management
---
### Domain Responsibilities
For each domain define:
- Purpose
- Responsibilities
- Business Capabilities
- Boundaries
---
### Domain Interactions
Define:
- Which domains collaborate
- High-level information flow
- Dependencies
---
### Actor Responsibilities
Map:
Actors -> Domains
---
### System Architecture
Describe:
- Major building blocks
- Communication relationships
- Operational flow
---
### Workflow Analysis
Generate conceptual sequence diagrams for:
- Login
- OTP Verification
- User Creation
- Role Assignment
- Component Request
- Component Approval
- Component Issue
- Component Return
Include all workflows identified in the requirements.
---
### Technology Alignment
Map the preferred stack to the architecture:
- Angular
- Spring Boot Microservices
- PostgreSQL
- JWT
- Docker
without implementation-level details.
---
### Open Questions
Identify:
- Business Decisions
- Security Decisions
- Technical Decisions
that require clarification.
These questions will later drive ADR creation.
---
## D. Avoid
The agent must NOT:
### Technical Design
Do not create:
- API Definitions
- Endpoint Specifications
- Database Tables
- Entity Models
- UI Designs
---
### Code Design
Do not create:
- Classes
- Packages
- Service Implementations
- Repository Structures
---
### Infrastructure Design
Do not create:
- Kubernetes Architecture
- Cloud Deployment Design
- Production Scaling Architecture
---
### Assumptions
Do not invent business rules.
Document uncertainties as open questions.
---
## E. Output
Generate:
### architecture-blueprint.md
The document must contain:
# Overview
- Business Context
- System Purpose
- Main Capabilities
# Architecture Principles
- Separation of Concerns
- Security
- Maintainability
- Modularity
- Scalability
# Actors
Detailed Responsibilities
# Domains
For each domain:
- Purpose
- Responsibilities
- Owned Data
- Interactions
- Dependencies
- Boundaries
# System Architecture
Interaction Map
# High-Level Workflows
Sequence Diagrams
# Technology Alignment
Technology Usage
# Open Questions
ADR Candidates
# Result
Purpose of this Blueprint
Future Consumers:
- ADRs
- Domain Expansion
- Technical Design
---
## F. Validation
### Requirement Coverage
- All functional requirements mapped to domains.
### Actor Coverage
- All actors mapped to responsibilities.
### Domain Validation
- Responsibilities clearly separated.
- No overlapping domain ownership.
### Architecture Validation
- No implementation details included.
- No database design included.
- No API design included.
### Workflow Validation
- Major workflows documented.
- Sequence diagrams are present.
### Quality Validation
- Easy to understand.
- Supports learning goals.
- Serves as input for ADR generation.
