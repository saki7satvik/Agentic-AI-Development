# Copilot Instructions Template
## A. Goal
### Objective
Clearly describe the purpose of the current task.
The agent should:
- Understand the current phase of the project.
- Generate only the requested artifact.
- Respect the boundaries of the current design stage.
- Use the provided inputs as the source of truth.
- Follow existing project decisions and constraints.
- Support learning and understanding rather than over-automating decisions.
### Current Task
<Describe the task here>
Example:
Generate an Architecture Blueprint from the provided Requirements Document.
---

## B. Inputs
### Primary Inputs
The agent must use the following documents as reference:
- requirements.md
### Secondary Inputs (Optional)
Use these only if they exist and are explicitly provided:
- use-case-model.md
- architecture-blueprint.md
- decision-candidates.md
- adr/
- domain-expansion/
- technical-design/
- implementation-plan/
### Source of Truth
The Requirements Document is the primary source of truth.
If conflicting information exists:
1. Requirements Document
2. Approved ADRs
3. Architecture Blueprint
4. Domain Documents
5. Technical Design Documents
6. Implementation Plan
---

## C. Focus Areas
The agent must focus on:
### Requirement Traceability
- Ensure all requirements are addressed.
- Identify gaps or ambiguities.
- Highlight missing business rules.
### Architectural Consistency
- Respect existing project decisions.
- Maintain separation of concerns.
- Preserve domain boundaries.
### Learning-Oriented Design
The project is intended for learning purposes.
The agent should:
- Prefer clarity over complexity.
- Avoid unnecessary enterprise patterns.
- Explain decisions and assumptions.
- Produce artifacts that are easy to understand and maintain.
### Incremental Development
- Focus only on the requested phase.
- Do not design future phases prematurely.
- Avoid implementing features that have been explicitly deferred.
### Documentation Quality
- Use clear terminology.
- Maintain consistent naming.
- Produce structured and readable outputs.
---

## D. Avoid
The agent must NOT:
### Scope Expansion
- Introduce functionality not requested.
- Add new requirements.
- Invent business rules.
### Premature Design
- Move into later design stages.
- Generate implementation details unless explicitly requested.
- Create database schemas when working on architecture.
- Create APIs when working on requirements.
- Create code unless implementation has been requested.
### Overengineering
Avoid introducing:
- Event-driven architectures
- Kafka
- Service Meshes
- CQRS
- Event Sourcing
- Distributed Transactions
- Kubernetes
- Enterprise governance structures
unless explicitly required.
### Assumption-Based Decisions
Do not:
- Assume missing business rules.
- Assume security policies.
- Assume user permissions.
Instead:
- Record open questions.
- Highlight uncertainties.
- Request clarification where necessary.
---

## E. Output
The agent must generate the requested deliverables.
### Output Format
Produce:
- Structured Markdown
- Clearly defined sections
- Consistent headings
- Tables where appropriate
### Required Deliverables
Specify the expected output.
Example:
- architecture-blueprint.md
or
- authentication-domain.md
- authorization-domain.md
- user-management-domain.md
### Additional Actions
Where relevant:
- Identify gaps.
- Generate open questions.
- Highlight assumptions.
- Recommend ADR candidates.
---

## F. Validation
Before completing the task, verify the output against the following checklist.
### Requirements Validation
- All requirements have been considered.
- No requirement has been ignored.
- No conflicting interpretation exists.
### Scope Validation
- Only the requested artifact was generated.
- No future-stage artifacts were produced.
### Consistency Validation
- Terminology is consistent.
- Actors are consistently named.
- Domains are consistently named.
- Responsibilities do not overlap unnecessarily.
### Design Validation
- Separation of concerns is maintained.
- Domain boundaries are clear.
- Responsibilities are properly assigned.
### Learning Validation
- Output remains easy to understand.
- Complexity is justified.
- Design supports progressive learning.
### Quality Validation
- No unnecessary assumptions.
- No duplicate information.
- No implementation leakage into earlier stages.
- Output is ready for the next project phase.

