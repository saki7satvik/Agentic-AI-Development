# Copilot Instructions - Use Case Model Generation
## A. Goal
Generate a Use Case Model from the provided Requirements Document.
The purpose of this phase is to identify:
- Actors
- Their responsibilities
- System interactions
- Major use cases
This document should describe what the system allows users to do.
This document serves as an intermediate artifact between Requirements and Architecture Blueprint.
---
## B. Inputs
### Required Inputs
- requirements.md
### Source of Truth
The Requirements Document is the sole source of truth for this phase.
The agent must not introduce functionality that does not exist in the Requirements Document.
---
## C. Focus Areas
### Actor Identification
Identify all actors mentioned in the Requirements Document.
For each actor:
- Name
- Description
- Responsibilities
---
### Use Case Identification
Identify all major system use cases.
Examples:
- Login
- Logout
- Generate OTP
- Verify OTP
- Create User
- Assign Role
- Request Component
- Approve Request
- Issue Component
- Return Component
---
### Actor to Use Case Mapping
Map actors to the use cases they can perform.
Example:
Student:
- Login
- Request Component
- Return Component
Instructor:
- Approve Request
- Issue Component
---
### Relationship Analysis
Identify:
- Include Relationships
- Extend Relationships
- Dependencies
Where applicable.
---
### Functional Coverage
Ensure all major functional requirements are represented by use cases.
---
## D. Avoid
The agent must NOT:
### Architecture Design
Do not:
- Create domains
- Create services
- Create microservice boundaries
- Create modules
---
### Technical Design
Do not:
- Design APIs
- Design databases
- Design entities
- Design frontend screens
- Design backend classes
---
### Implementation
Do not:
- Generate code
- Generate package structures
- Create deployment plans
---
### Assumptions
Do not invent:
- Actors
- Permissions
- Business rules
Record uncertainties as open questions.
---
## E. Output
Generate:
### use-case-model.md
The document should contain:
# Overview
Purpose of Use Case Model
# Actors
Actor List
# Use Cases
Organized by functionality
# Actor Responsibility Matrix
Actor vs Use Case
# Use Case Diagram
Generate a PlantUML Use Case Diagram
# Use Case Descriptions
Brief description of each use case
# Open Questions
Clarifications required
---
## F. Validation
### Actor Validation
- All actors are identified.
- No invalid actors introduced.
### Requirement Validation
- All functional requirements are represented.
- No requirement is omitted.
### Scope Validation
- No architecture decisions exist.
- No implementation details exist.
### Diagram Validation
- Diagram includes all actors.
- Diagram includes all major use cases.
### Quality Validation
- Terminology is consistent.
- Use cases are understandable.
- Output can be used as input for Architecture Blueprint.
