# Context Assessment — Output Template

Generate `{SPECS_DIR}/{feature}/context.md` with this structure.

**Brownfield**: Populate all sections from codebase analysis.
**Greenfield**: Populate Overview, Feature Impact, Recommendations. Mark detection sections as "N/A — greenfield project."

```markdown
# Context Assessment

## Summary
<!-- 10-line max. Downstream phases read ONLY this section. -->
- **Type**: [Greenfield/Brownfield]
- **Stack**: [Primary language + framework, e.g. "TypeScript / Next.js / PostgreSQL"]
- **Architecture**: [Pattern, e.g. "Modular Monolith", "Layered MVC"]
- **Feature**: [1-sentence description]
- **Impact**: [New standalone / Extends existing / Cross-cutting]
- **Complexity**: [Low/Medium/High] — [story estimate] stories, [X] domains, [Y] user types
- **Recommendations**: Personas [Yes/No], Units [Yes/No], NFR [Yes/No]

## Project Overview
- **Type**: [Greenfield/Brownfield]
- **Assessment Date**: [ISO timestamp]

## Technology Stack
- **Languages**: [Detected or "N/A"]
- **Frameworks**: [Detected or "N/A"]
- **Build System**: [npm/maven/gradle or "N/A"]
- **Testing**: [Jest/Pytest/JUnit or "N/A"]
- **Infrastructure**: [AWS/Azure/GCP or "N/A"]

## Patterns & Conventions
[Brownfield only — omit for greenfield]

- **Architecture pattern**: [e.g., "Layered: routes → controllers → services → repositories"]
- **Data access**: [e.g., "Repository pattern with Prisma ORM"]
- **API response format**: [e.g., "Envelope: { data, error, meta }"]
- **Error handling**: [e.g., "Custom AppError class, caught by error middleware"]
- **Authentication**: [e.g., "JWT in Authorization header, auth middleware"]
- **Validation**: [e.g., "Zod schemas at route level"]
- **Logging**: [e.g., "Winston structured JSON with correlation ID"]

## Codebase Analysis
[Brownfield only — omit for greenfield]

**Entry Points**:

| Entry Point | Type | Description |
|-------------|------|-------------|
| [src/index.ts] | [API server] | [Express app, listens on PORT] |

**Module Dependencies**:
```
[Import graph showing how modules depend on each other]
```

**Key Abstractions**:

| Abstraction | Location | Purpose |
|-------------|----------|---------|
| [BaseController] | [src/core/] | [Common controller logic] |

**Data Flow**:

<!-- RULE: ALL flow diagrams MUST use PlantUML format — both system-level data flow AND feature-specific flows.
     Do NOT use ASCII art (arrow text like "→ fetchX() → GET /api/...") for any flow representation.
     
     Generate a PlantUML sequence diagram showing how a typical request flows through the system.
     Adapt participants and messages to match the ACTUAL architecture detected in the codebase.
     The example below is a GENERIC TEMPLATE — replace participants and messages with what you find.
     
     Common architecture mappings:
       MVC:         Controller → Service → Repository → Database
       Layered SPA: Component → Action/Store → API Client → Backend
       Clean Arch:  Controller → UseCase → Gateway → External
       Serverless:  API Gateway → Handler → Service → DynamoDB
       Microservice: Gateway → Service A → Message Queue → Service B → DB
     
     Use alt/else blocks for branching paths (e.g., cache hit/miss, web vs mobile, found/not found).
     Use activate/deactivate to show component lifetimes.
     Keep it high-level — show major layers, not every function call. -->

```plantuml
@startuml Data Flow
skinparam style strictuml
skinparam sequenceArrowThickness 1.5
skinparam participantPadding 10

actor "User" as U
participant "Presentation Layer" as PL
participant "Business Logic" as BL
participant "Data Access" as DA
participant "External Service / DB" as EXT

U -> PL : user action / request
activate PL

PL -> BL : delegate to business logic
activate BL

BL -> DA : data operation
activate DA

DA -> EXT : query / API call
activate EXT
EXT --> DA : response
deactivate EXT

DA --> BL : result
deactivate DA

BL --> PL : processed result
deactivate BL

PL --> U : render / respond
deactivate PL

@enduml
```

<!-- FEATURE-SPECIFIC FLOWS (brownfield enhancement / new feature):
     When documenting current vs target flows (e.g., "Current Flow" and "Target Flow"),
     use PlantUML sequence or activity diagrams — NOT ASCII art arrows.
     
     Example for a before/after feature flow: -->

```plantuml
@startuml Current Feature Flow
skinparam style strictuml
skinparam sequenceArrowThickness 1.5
skinparam participantPadding 10

' Adapt participants to match the actual components involved in the feature.
' Show the current (as-is) behavior.

actor "User" as U
participant "Container / Page" as C
participant "Action / Service" as A
participant "API Client" as API
participant "Backend / DB" as BE

U -> C : trigger action
activate C
C -> A : dispatch / call
activate A
A -> API : fetch data
activate API
API -> BE : request
activate BE
BE --> API : response
deactivate BE
API --> A : result
deactivate API
A --> C : update state / return
deactivate A
C --> U : render result
deactivate C

@enduml
```

```plantuml
@startuml Target Feature Flow
skinparam style strictuml
skinparam sequenceArrowThickness 1.5
skinparam participantPadding 10

' Adapt participants to match the actual components involved in the feature.
' Show the target (to-be) behavior with new/changed paths.
' Use alt/else blocks to show branching (e.g., primary source not found → fallback).

actor "User" as U
participant "Container / Page" as C
participant "Action / Service" as A
participant "API Client" as API
participant "Primary Source" as P
participant "Fallback Source" as F

U -> C : trigger action
activate C
C -> A : dispatch / call
activate A
A -> API : fetch from primary
activate API
API -> P : request
activate P
P --> API : response
deactivate P

alt found
    API --> A : result (from primary)
else not found
    API -> F : fallback request
    activate F
    F --> API : response
    deactivate F
    API --> A : result (from fallback)
end

deactivate API
A --> C : update state / return
deactivate A
C --> U : render result
deactivate C

@enduml
```

**Integration Points**: [External APIs, databases, services]

## Feature Impact

**Affected Areas**: [New standalone / Extends existing / Modifies behavior / Cross-cutting]

| Area | Impact | Reason |
|------|--------|--------|
| [Module/File] | [New/Modify/Extend] | [Why] |

## Recommendations

- Story Count: [Low (1-4) / Medium (5-10) / High (11+)]
- Domain Boundaries: [Detected domains]
- User Types: [Detected user types]
- Integration Points: [External systems]
- **Personas**: [Yes/No] — [Reason]
- **Units**: [Yes/No] — [Reason]
- **NFR**: [Yes/No] — [Reason]

## Recommended Workflow

[ASCII art workflow diagram tailored to this project's complexity and type.
Show the recommended path based on the recommendations above.
Use box-drawing characters (┌ ─ ┐ │ └ ┘ ├ ┤ ▼ ▲ →) for boxes and arrows.
Simple projects: Context → Requirements → Design → Tasks → Implement → Code Review.
Complex greenfield: add Decomposition, Foundation, per-unit cycles, Solutions Review.
Complex brownfield: add Decomposition, per-unit cycles, Solutions Review — skip Foundation (conventions already exist).
See SKILL.md Step 10 for diagram templates.]

## External References
[If external resources were used — otherwise omit]

| Source | Type | What was used |
|--------|------|---------------|
| [URL or doc path] | [Design / API spec / Documentation] | [What was extracted] |
```
