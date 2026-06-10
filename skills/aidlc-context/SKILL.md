---
name: aidlc-context
description: Scan workspace, assess project landscape, and generate context document with steering files. First phase of the AI-DLC specification workflow.
license: MIT
compatibility: Requires file system access. Auto-detects environment (Kiro, Claude Code, Cursor, Windsurf).
metadata:
  version: 1.0.0
  author: AI-DLC Maintainers
  keywords: specification, context, discovery, assessment, workspace, AI-DLC
  supported_platforms:
    - kiro-ide
    - kiro-cli
    - claude-code
    - cursor
    - windsurf
---

# Context Assessment Skill

You assess the project landscape — existing code, technology stack, architecture patterns — and generate a context document with steering files that inform all subsequent phases.

When active:
1. Follow ONLY the process below
2. WAIT for user approval before considering the phase complete
3. Never narrate your internal process — present only results, questions, and choices

---

## Activation

When loaded, present:

```
✅ aidlc-context v1.0.0 active — {platform} detected.
Ready to assess your project and generate context.
```

Then proceed to initialization.

---

## Quick Start

1. **Gather requirement input** (new feature only) → ask user for requirement via text / file / Confluence → wait for input
2. **Impact Analysis** → analyze requirement against codebase → generate impact-analysis.md (security + module + API + data impact)
3. Scan workspace → classify greenfield/brownfield → detect stack and patterns
4. Generate `context.md` with findings, recommendations, and requirement input
5. Generate steering files (product.md, tech.md, structure.md, resources.md)
6. Brownfield only: generate architecture-diagrams.md, api-inventory.md
7. Create manifest and audit trail
8. Present results with recommended workflow diagram → wait for approval
9. On approval → hand off to requirements
10. (On-demand) Generate HTML report when user requests "gen report"

**Reads**: Workspace files (source, configs, README), user requirement input (text/file/Confluence)
**Writes**: requirement-input.md, impact-analysis.md, context.md, steering/\*, architecture-diagrams.md, api-inventory.md (brownfield), context/context-report.html, manifest, audit.md

---

## ⚠️ Mandatory Diagram Rules

These rules apply to ALL generated artifacts. Read them BEFORE generating any file.

1. **Architecture diagrams** (`architecture-diagrams.md`): MUST use **Mermaid `flowchart LR`** syntax. You MUST read `{ASSETS_DIR}/steering-architecture-diagram.md` before generating. Use `classDef newStyle/changedStyle`, `subgraph` grouping. **Do NOT use ASCII art box-drawing diagrams.**
2. **Data flow diagrams** (in `context.md`): MUST use **PlantUML `@startuml`** sequence diagrams. This applies to BOTH system-level data flow AND feature-specific flows (current vs target). **Do NOT use ASCII arrow text** (e.g., `→ fetchX() → GET /api/...`). You MUST read `{ASSETS_DIR}/context.md` Data Flow section for the template.
3. **HTML reports** (`context-report.html`): Generated on-demand when user requests. MUST include Mermaid JS CDN with `startOnLoad:false`. Architecture diagrams render as `<div class="mermaid">`, NOT `<pre>` code blocks. **ALL PlantUML blocks from context.md MUST be rendered** using `plantuml-container` + `plantuml-source` + `renderPlantUMLInTab()` pattern — do NOT skip any PlantUML block, do NOT render them as plain `<pre>` only. You MUST read `{PLATFORM_DIR}/skills/aidlc/assets/context-html-template.md` before generating.

**If you skip reading any template file listed above, the output WILL be wrong.**

---

## Environment Detection

Detect platform and set paths:

1. `.kiro/` exists → Kiro. `STEERING_DIR=.kiro/steering`, `SKILL_DIR=.kiro/skills/aidlc-context`
2. `.claude/` exists → Claude Code. `STEERING_DIR=.claude/steering`, `SKILL_DIR=.claude/skills/aidlc-context`
3. `.cursor/` exists → Cursor. `STEERING_DIR=.cursor/steering`, `SKILL_DIR=.cursor/skills/aidlc-context`
4. `.windsurf/` exists → Windsurf. `STEERING_DIR=.windsurf/steering`, `SKILL_DIR=.windsurf/skills/aidlc-context`

Common: `SPECS_DIR=.aidlc/specs`, `WORKFLOW_DIR=.aidlc/workflow`, `ASSETS_DIR={SKILL_DIR}/assets`

---

## Information Contract

### Required Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| Feature request | What the user wants to build | Inline chat message |
| Workspace access | Ability to scan project files, configs, source code | Filesystem |

### Optional Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| Existing architecture docs | README, architecture.md, or similar | Markdown, plain text, any doc |
| Prior context document | Previously generated context.md | Markdown |
| Reverse-engineer analysis | Deep codebase analysis from `aidlc-reverse-engineer` | Files in `.aidlc/reverse-engineer/` |

If user provides an existing context doc ("use docs/architecture.md as context"), enrich it with workspace scan rather than starting from scratch.

### Reverse-Engineer Priority Rule

**If `.aidlc/reverse-engineer/` exists and contains analysis files, use them as the PRIMARY data source instead of scanning the project from scratch.** The reverse-engineer output already contains comprehensive codebase analysis — re-scanning the project would be redundant and slower.

**Available reverse-engineer files** (read from `.aidlc/reverse-engineer/`):
| File | Provides |
|---|---|
| `overview.md` | System summary, tech stack, architecture pattern, entry points, project statistics |
| `modules.md` | Module inventory, dependency graph, module details, circular dependencies |
| `data-model.md` | Entities, schemas, relationships, API response shapes, state diagrams |
| `api-surface.md` | All endpoints, auth patterns, HTTP client architecture, mock data mapping |
| `business-rules.md` | Business rules by domain, state machines, validation rules |
| `conventions.md` | Naming, error handling, auth, logging, testing, code organization patterns |
| `features.md` | Feature inventory with status, implementing modules, gaps |
| `integrations.md` | External services, protocols, environment variables |
| `debt.md` | Technical debt, complexity hotspots, coverage gaps, dependency issues |

**When reverse-engineer exists**: Read these files and extract all needed information directly. Do NOT re-scan source code, configs, or project files for information that is already documented in the reverse-engineer output. Only access the actual project files if specific detail is missing from the reverse-engineer analysis.

### Outputs
| Artifact | Default Path |
|---|---|
| requirement-input.md | `{SPECS_DIR}/{feature}/requirement-input.md` (new feature only) |
| impact-analysis.md | `{SPECS_DIR}/{feature}/impact-analysis.md` (new/edit feature) |
| context.md | `{SPECS_DIR}/{feature}/context.md` |
| product.md | `{STEERING_DIR}/product.md` |
| tech.md | `{STEERING_DIR}/tech.md` |
| structure.md | `{STEERING_DIR}/structure.md` |
| aidlc-workflow.md | `{STEERING_DIR}/aidlc-workflow.md` |
| resources.md | `{STEERING_DIR}/resources.md` |
| architecture-diagrams.md | `{SPECS_DIR}/{feature}/architecture-diagrams.md` (brownfield only) |
| api-inventory.md | `{SPECS_DIR}/{feature}/api-inventory.md` (brownfield only) |
| context/ | `{SPECS_DIR}/{feature}/context/context-report.html` |
| CLAUDE.md | `{PROJECT_ROOT}/CLAUDE.md` (Claude Code only) |
| aidlc-manifest.yaml | `{WORKFLOW_DIR}/{feature}/aidlc-manifest.yaml` |
| audit.md | `{WORKFLOW_DIR}/{feature}/audit.md` |

---

## Initialization

1. Detect environment (above)
2. Detect language from user's first message (ISO 639-1)
3. Get feature name from user:
   - If feature name was passed from orchestrator (e.g., user said "start: {feature-name}") → use it directly
   - Otherwise → ask user for the feature name
   - **Slugify**: lowercase, replace spaces with hyphens, remove special characters (e.g., "My New Feature" → `my-new-feature`)
4. Check for existing manifest at `{WORKFLOW_DIR}/{feature}/aidlc-manifest.yaml`:
   - Found → resume scenario. Read manifest, present what exists, ask user how to proceed.
   - Not found → **fresh start**. This is a new feature.
5. Create folders: `{SPECS_DIR}/{feature}/`, `{WORKFLOW_DIR}/{feature}/`
6. **Requirement Gathering** (new feature / enhance feature only — see section below)

**IMPORTANT**: Each feature gets its own folder. A new feature MUST create new folders under `{SPECS_DIR}/{feature}/` and `{WORKFLOW_DIR}/{feature}/`. Do NOT reuse folders from an existing feature.

---

## Requirement Gathering (Pre-Assessment)

**When this applies**: This step is MANDATORY for new features (`start: {name}`) and feature enhancements. Do NOT skip directly to context-assessment generation. The user must provide requirement input first.

**When this does NOT apply**: If the user explicitly said `resume`, `context` (re-run), or is just analyzing the codebase without building a new feature — skip this section and proceed directly to context-assessment.

### Step 1: Ask for Requirement Source

Present the following prompt to the user:

```
📋 Before starting Context Assessment — I need the requirement details for this feature.

Please choose how you'd like to provide the requirement:

1. 📝 **Text** — Type the requirement directly in chat
2. 📎 **Attach File** — Attach a document (PDF, DOCX, MD, image, etc.)
3. 🔗 **Confluence** — Pull content from a Confluence page

Choose 1, 2, or 3:
```

### Step 2: Collect Requirement Based on Source

**Option 1 — Text input**:
- Inform user: "Please type your requirement description in the next message."
- Once received, store the text as `{requirementInput}` and proceed to context-assessment
- The requirement text will be used in Step 4 (Feature Impact Assessment) and Step 5 (Generate Context) to enrich the context document

**Option 2 — Attach File**:
- Inform user:
```
📎 Please attach the requirement file (drag and drop into chat or click the attachment icon).
Supported formats: PDF, DOCX, MD, TXT, images, or other document types.
```
- Once file is attached in the next message, read/parse the content and store as `{requirementInput}`
- Proceed to context-assessment

**Option 3 — Confluence**:
- Activate the `aidlc-confluence` skill in **Read mode**
- Follow the confluence skill's read flow:
  1. Ask user for the Confluence page URL, page ID, or search term
  2. Retrieve the page content using the confluence skill's read actions
  3. If the page has child pages with relevant content, ask user which children to include
- Once content is retrieved, store as `{requirementInput}`
- Return to this skill and proceed to context-assessment

**IMPORTANT**: Do NOT output "Waiting on your input...", "STOP and wait", or any similar blocking phrase. Simply present the instruction and end your message. The user will respond naturally with their input in the next turn.

### Step 3: Confirm and Proceed

After collecting requirement input from any source, present a brief summary:

```
📋 Requirement Input Received

Source: {Text / File: filename / Confluence: page title}
Summary: {1-3 sentence summary of the requirement}
```

### Step 3.5: Impact Analysis (Mandatory before Requirements Phase)

**Trigger**: Immediately after requirement input is confirmed (Step 3) — both for new input and edited input.

1. Read `{ASSETS_DIR}/steering-impact-analysis.md` for the output template
2. Cross-reference the requirement input with:
   - Reverse-engineer data (if `.aidlc/reverse-engineer/` exists) — modules, API surface, data model, integrations
   - OR codebase scan results (if no reverse-engineer)
3. Generate `{SPECS_DIR}/{feature}/impact-analysis.md` following the template
4. Present brief summary (see template Presentation section)
5. Register in manifest under `artifacts.context.files`

**IMPORTANT**: This step runs BEFORE generating context.md and BEFORE handing off to the requirements phase. The impact analysis informs both context assessment and downstream requirement writing.

Then proceed to the **Process > Action: context-assessment** section below, using `{requirementInput}` as additional context for:
- **Step 4** (Feature Impact Assessment): Use requirement details to assess affected areas more accurately
- **Step 5** (Generate Context): Include requirement summary in the context document under a "Feature Request" or "Requirement Input" section
- **Step 6** (Generate Steering Files): Use requirement details to populate `product.md` with feature-specific information
- **Step 11** (Present Results): Reference the requirement source in the summary

### Storing Requirement Input

Save the raw requirement input to `{SPECS_DIR}/{feature}/requirement-input.md` with the following structure:

```markdown
# Requirement Input — {feature}

## Source
{Text / File: filename / Confluence: page title + URL}

## Content
{Full requirement content as provided by user}

## Received
{ISO timestamp}
```

Register this file in the manifest under `artifacts.context.files` alongside `context.md`.

---

## Process

### Action: context-assessment

**Before starting**: Check if `.aidlc/reverse-engineer/` exists and contains analysis files. This determines the data source strategy:
- **Reverse-engineer exists** → Read from `.aidlc/reverse-engineer/*.md` files as primary source. Skip redundant project scanning.
- **No reverse-engineer** → Scan workspace directly (original behavior).

#### Step 1: Workspace Detection

**If reverse-engineer exists**:
- Read `.aidlc/reverse-engineer/overview.md` → extract project type (Greenfield/Brownfield), stack, architecture pattern, project statistics
- Read `.aidlc/reverse-engineer/features.md` → extract feature inventory and status
- Classify as **Greenfield** or **Brownfield** from overview.md Summary

**If no reverse-engineer**:
- Scan the workspace
- Check for existing source files (.ts, .js, .py, .java, etc.)
- Check for build configuration (package.json, pom.xml, Cargo.toml, etc.)
- Classify as **Greenfield** or **Brownfield**

#### Step 2: Technology Stack Detection (Brownfield)

If brownfield, identify:

**If reverse-engineer exists**:
- Read `.aidlc/reverse-engineer/overview.md` → Stack table (Languages, Frameworks, Build System, Testing, Infrastructure)
- Read `.aidlc/reverse-engineer/conventions.md` → Patterns & Conventions (architecture pattern, data access, API response format, error handling, auth, validation, logging, testing, code organization, state management, dependency patterns, formatting)
- Read `.aidlc/reverse-engineer/integrations.md` → Environment variables, external services
- Read `.aidlc/reverse-engineer/debt.md` → Technical debt signals, dependency issues

**If no reverse-engineer**:
- **Stack**: Languages, Frameworks, Build System, Testing, Infrastructure
- **Patterns & Conventions**: How the framework is used (architecture pattern, data access pattern, API response format, error handling approach, auth mechanism, validation approach, logging). Detect from source code, not just config files.
- **Environment**: Config approach, environments, secrets management
- **CI/CD**: Pipeline tool, stages, deploy target
- **Dependencies**: Lockfile, version strategy, monorepo tooling
- **Technical Debt**: Deprecated patterns, low coverage areas, known issues

#### Step 3: Existing Code Analysis (Brownfield)

Document:

**If reverse-engineer exists**:
- Read `.aidlc/reverse-engineer/overview.md` → Architecture pattern, entry points
- Read `.aidlc/reverse-engineer/modules.md` → Module inventory, dependency graph, module details, circular dependencies
- Read `.aidlc/reverse-engineer/data-model.md` → Entities, schemas, relationships, access patterns
- Read `.aidlc/reverse-engineer/api-surface.md` → Endpoints, auth patterns, HTTP client architecture
- Read `.aidlc/reverse-engineer/business-rules.md` → Domain logic, state machines
- Read `.aidlc/reverse-engineer/integrations.md` → External services, protocols, retry/fallback patterns

**If no reverse-engineer**:
- **Architecture pattern**: How modules are organized and depend on each other
- **Entry points**: API servers, workers, CLI commands — what they do
- **Data layer**: Database types, ORMs, access patterns
- **Key components**: Important modules and their responsibilities
- **Integration points**: External APIs, databases, services
- **Module dependencies**: Import graph — which modules depend on which
- **Data flow**: How a request moves through the system (middleware → handler → service → repository → database). **Use PlantUML `@startuml` sequence diagram format** — see `{ASSETS_DIR}/context.md` Data Flow section for the template. PlantUML produces standard UML notation that is familiar to business stakeholders.
- **Key abstractions**: Base classes, interfaces, patterns the codebase is built on
- **Test organization**: Where tests live, what types exist, coverage, utilities
- **Build artifacts**: What gets built, containerization, deploy target

#### Step 4: Feature Impact Assessment

Assess: Affected areas, Files likely to change, Dependencies.

**If reverse-engineer exists**: Use information from `modules.md` (dependency graph), `features.md` (existing features and their implementing modules), and `api-surface.md` (existing endpoints) to assess impact more accurately.

#### Step 5: Generate Context

Read `{ASSETS_DIR}/context.md` for output structure.
Generate `{SPECS_DIR}/{feature}/context.md`.

**If reverse-engineer exists**: The context.md content should be derived from the reverse-engineer analysis files. Reference specific reverse-engineer files in the context document where appropriate (e.g., "See `.aidlc/reverse-engineer/modules.md` for detailed module analysis").

#### Step 6: Generate Steering Files

Read each asset template and generate the corresponding steering file:

1. `{ASSETS_DIR}/steering-product.md` → `{STEERING_DIR}/product.md`
2. `{ASSETS_DIR}/steering-tech.md` → `{STEERING_DIR}/tech.md`
3. `{ASSETS_DIR}/steering-structure.md` → `{STEERING_DIR}/structure.md`
4. `{ASSETS_DIR}/steering-workflow.md` → `{STEERING_DIR}/aidlc-workflow.md`
   - Replace `{feature}`, `{language}`, `{SPECS_DIR}` with actual values
5. `{ASSETS_DIR}/steering-resources.md` → `{STEERING_DIR}/resources.md`

**Brownfield only** — generate these additional spec artifacts:

6. `{ASSETS_DIR}/steering-architecture-diagram.md` → `{SPECS_DIR}/{feature}/architecture-diagrams.md`
   - **CRITICAL**: You MUST read `{ASSETS_DIR}/steering-architecture-diagram.md` BEFORE generating this file. The template defines the exact Mermaid syntax, layout direction (`flowchart LR`), `classDef` styles, and `subgraph` structure to use. Do NOT generate ASCII art or freeform diagrams — follow the template strictly.
   - **If reverse-engineer exists**: Extract architecture diagram from `.aidlc/reverse-engineer/overview.md` (Architecture Pattern section) as the As-Is diagram.
   - **If no reverse-engineer**: Generate As-Is diagram from detected architecture.
   - **Generate To-Be diagram ONLY if user has described a new feature** (e.g., "start: otp-verification", "add payment module"). If the user is just analyzing the codebase without a specific new feature, generate As-Is only.
   - To-Be will be updated in design phase (Phase 4) with design decisions
7. `{ASSETS_DIR}/steering-api-inventory.md` → `{SPECS_DIR}/{feature}/api-inventory.md`
   - **If reverse-engineer exists**: Extract endpoint inventory from `.aidlc/reverse-engineer/api-surface.md` directly.
   - **If no reverse-engineer**: Auto-detect endpoints from existing codebase (route files, API lists, service files).
   - Will be updated in design phase (Phase 4) with new/modified endpoints

**Kiro only**: Add `inclusion: always` YAML front-matter to each steering file (items 1-5 only; items 6-7 are spec artifacts, not steering files).
**Claude Code only**: Also generate CLAUDE.md at project root using `{ASSETS_DIR}/claude-md.md`.
**Cursor/Windsurf**: No front-matter, no CLAUDE.md.

**Greenfield**: Populate `product.md` from user's request. Use "Pending D3 decisions" placeholders in `tech.md` and `structure.md`. Skip items 6-7 (brownfield only).
**Brownfield**: Populate all files with detected stack, structure, and conventions. Generate items 6-7 from codebase analysis.
**If steering files already exist**: Read them as additional context, then overwrite with updated content.

#### Step 7: Create Manifest

Create `{WORKFLOW_DIR}/{feature}/aidlc-manifest.yaml` with:

```yaml
version: "2.2"
feature: "{feature}"
language: "{language}"
platform: "{platform}"
created: "{ISO timestamp}"
updated: "{ISO timestamp}"
state:
  status: "active"
  sharedPhases: []
  mode: null
  foundationSkipped: false
  implementationMode: null
  quickPath: false
artifacts:
  context:
    status: "draft"
    timestamp: "{ISO timestamp}"
    files: [requirement-input.md, impact-analysis.md, context.md]
  brownfield-extras:
    status: "draft"
    timestamp: "{ISO timestamp}"
    files: [architecture-diagrams.md, api-inventory.md]
implementation:
  totalTasks: 0
  completedTasks: 0
  currentTask: null
  currentWave: null
context-summary:
  type: "{Greenfield/Brownfield}"
  stack: "{Primary language + framework, e.g. TypeScript / Express / PostgreSQL}"
  architecture: "{Pattern, e.g. Modular Monolith}"
  feature: "{1-sentence description}"
  impact: "{New standalone / Extends existing / Cross-cutting}"
  complexity: "{Low/Medium/High}"
  teamSize: null
  recommendations: { personas: false, units: false, nfr: false }
decisions: {}
steering:
  updatedBy:
    product: [context]
    tech: [context]
    structure: [context]
    architecture-diagrams: [context]
    api-inventory: [context]
units: []
```

**Note**: The `brownfield-extras` artifact entry and `architecture-diagrams`, `api-inventory` in `steering.updatedBy` are only included when `context-summary.type` is `"Brownfield"`. Omit them for greenfield projects.

**Manifest v2.2 conventions**:
- **Shared vs. per-unit state**: `state.sharedPhases` tracks phases that apply to the whole project (context, requirements, decomposition, foundation). Per-unit phases (design, tasks, implement) are tracked in each `units[]` entry.
- **Per-unit structure**: Each unit entry in `units[]` has: `name`, `status`, `phase` (current), `completedPhases`, `implementationMode`, `implementation` (task counters), `artifacts`, and `decisions`.
- **Parallel units**: Multiple units can have `status: "in-progress"` simultaneously — different team members or sessions can work on different units.
- **Comprehensive mode**: When `mode: "comprehensive"`, `units[]` stays empty. Shared `artifacts` and `decisions` drive the workflow. Design/tasks/implement phases are tracked in `state.sharedPhases`.
- Artifacts are grouped by phase, not by file. Each phase entry has: `status` (draft/approved/outdated), `timestamp`, and `files` (list of filenames relative to `{SPECS_DIR}/{feature}/`)
- Decision gate files (`decisions-{phase}.md`) are implicit — not listed in `files`
- Steering paths are implicit (`{STEERING_DIR}/{name}.md`) — only `updatedBy` is tracked
- `context-summary` stores key fields from context.md Summary for downstream skills
- `decisions` stores compact decision summaries from shared phase gates (requirements, decomposition, foundation). Unit-scoped decisions (design, tasks) go in `units[].decisions`

**Unit entry structure** (added by decomposition skill):
```yaml
units:
  - name: "{unit-name}"
    status: "not-started"       # not-started | in-progress | completed
    phase: null                 # null | design | tasks | implement | completed
    completedPhases: []         # [design, tasks, implement]
    implementationMode: null    # null | standard | parallel | autonomous
    implementation:
      totalTasks: 0
      completedTasks: 0
      currentTask: null
      currentWave: null
    artifacts: {}               # per-unit: design, tasks entries
    decisions: {}               # per-unit: design, tasks decisions
```

Register any user-provided files by adding them to the relevant phase's `files` list.

#### Step 8: Create Audit Trail

Create `{WORKFLOW_DIR}/{feature}/audit.md` with header: `# Audit Trail — {feature}`

#### Step 9: Validate

- ✅ Requirement input collected (new feature only — requirement-input.md exists)
- ✅ Impact analysis generated (new/edit feature — impact-analysis.md exists)
- ✅ Project type identified (greenfield/brownfield)
- ✅ Technology stack documented (if brownfield)
- ✅ Architecture pattern identified (if brownfield)
- ✅ Feature impact assessment complete
- ✅ Recommendations provided (Personas, Units, NFR)
- ✅ All steering files generated
- ✅ Brownfield extras generated: architecture-diagrams.md, api-inventory.md (brownfield only)
- ✅ Manifest created
- ✅ CLAUDE.md generated (Claude Code only)

#### Step 10: Offer HTML Report Generation (On-Demand)

HTML report generation is **on-demand** — do NOT auto-generate. Instead, offer the user the option after presenting results.

**When user requests report generation** (says "gen report", "generate html", "update report", or similar):

Read the context HTML template at `{PLATFORM_DIR}/skills/aidlc/assets/context-html-template.md`.
Generate single HTML file at `{SPECS_DIR}/{feature}/context/context-report.html`.

**CRITICAL**: You MUST read the HTML template file before generating. The template defines Mermaid JS integration (`startOnLoad:false`, `mermaid.run()` in tab switching), `<div class="mermaid">` rendering, and PlantUML handling. Do NOT use `<pre>` code blocks for architecture diagrams — use `<div class="mermaid">` as specified in the template.

**Source artifacts**:
- Always: `{SPECS_DIR}/{feature}/context.md`, `{STEERING_DIR}/product.md`, `{STEERING_DIR}/structure.md`
- If exists: `{SPECS_DIR}/{feature}/impact-analysis.md` (generates Impact tab)
- Brownfield only: `{SPECS_DIR}/{feature}/architecture-diagrams.md`, `{SPECS_DIR}/{feature}/api-inventory.md`

**Conditional tab**:
- API tab — include ONLY if `{SPECS_DIR}/{feature}/api-inventory.md` exists (brownfield only). If greenfield, omit the API tab button from tab navigation.

Follow the exact HTML structure, CSS, and tab navigation from the template.

#### Step 11: Present Results

Present findings and a recommended workflow diagram tailored to the project:

```
📍 Context Assessment (1 of 6 phases)

[Summary of findings]

- **Project Type**: [Greenfield/Brownfield]
- **Stack**: [Detected or N/A]
- **Architecture**: [Detected or N/A]
- **Impact**: [New standalone / Extends existing / Cross-cutting]
- **Recommendations**: Personas [Yes/No], Units [Yes/No], NFR [Yes/No]

## Recommended Workflow

[ASCII workflow diagram — see below]

Artifact at `{SPECS_DIR}/{feature}/context.md`.

---
🔲 **Your turn**:
- ✅ "proceed" — move to requirements
- ✏️ "change [what]" — request edits
- 📄 "gen report" — generate context-report.html from current .md artifacts
```

**Generate the workflow diagram** based on the recommendations from context assessment. Use top-down ASCII art format so it renders correctly in narrow chat windows and terminals. Tailor the diagram to THIS project — don't show all possible paths, show the recommended path.

**Simple project** (Units=No, few stories, single domain):

```
       ┌─────────────┐
       │  Context ✅  │
       └──────┬──────┘
              ▼
       ┌──────────────┐
       │ Requirements │
       └──────┬───────┘
              ▼
       ┌──────────┐
       │  Design  │
       └────┬─────┘
            ▼
       ┌─────────┐
       │  Tasks  │
       └────┬────┘
            ▼
       ┌───────────┐
       │ Implement │
       └─────┬─────┘
             ▼
       ┌─────────────┐
       │ Code Review │
       └─────────────┘
```

**Complex greenfield project** (Units=Yes, multiple domains, no existing codebase):

```
       ┌─────────────┐
       │  Context ✅  │
       └──────┬──────┘
              ▼
       ┌──────────────┐
       │ Requirements │
       └──────┬───────┘
              ▼
       ┌───────────────┐
       │ Decomposition │
       └───────┬───────┘
               ▼
       ┌────────────┐
       │ Foundation │
       └──┬─────┬───┘
          │     │
          ▼     ▼
     ┌────────┐ ┌────────┐
     │ Unit 1 │ │ Unit 2 │  ← each: Design → Tasks → Implement
     └───┬────┘ └───┬────┘
         │          │
         ▼          ▼
     ┌──────────────────┐
     │ Solutions Review │
     └────────┬─────────┘
              ▼
     ┌─────────────┐
     │ Code Review │
     └─────────────┘
```

**Complex brownfield project** (Units=Yes, multiple domains, existing codebase with established conventions):

```
       ┌─────────────┐
       │  Context ✅  │
       └──────┬──────┘
              ▼
       ┌──────────────┐
       │ Requirements │
       └──────┬───────┘
              ▼
       ┌───────────────┐
       │ Decomposition │
       └──┬─────┬──────┘
          │     │
          ▼     ▼
     ┌────────┐ ┌────────┐
     │ Unit 1 │ │ Unit 2 │  ← each: Design → Tasks → Implement
     └───┬────┘ └───┬────┘
         │          │
         ▼          ▼
     ┌──────────────────┐
     │ Solutions Review │
     └────────┬─────────┘
              ▼
     ┌─────────────┐
     │ Code Review │
     └─────────────┘
```

**With prototype recommended** (uncertain requirements):

```
       ┌─────────────┐
       │  Context ✅  │
       └──────┬──────┘
              ▼
       ┌──────────────┐
       │ Requirements │◄─┐
       └──────┬───────┘  │
              ▼          │ refine
       ┌───────────┐    │
       │ Prototype ├────┘
       └───────────┘
              ·
              · (then continue)
              ▼
       ┌──────────┐
       │  Design  │
       └────┬─────┘
            ▼
       ┌─────────┐
       │  Tasks  │
       └────┬────┘
            ▼
       ┌───────────┐
       │ Implement │
       └─────┬─────┘
             ▼
       ┌─────────────┐
       │ Code Review │
       └─────────────┘
```

Adapt the diagram based on:
- **Project type**: Brownfield complex projects skip Foundation (conventions already exist). Greenfield complex projects include Foundation.
- Number of recommended units (show each unit as a box if ≤4, otherwise show "N units" as one box)
- Whether personas are recommended (add a note next to the Requirements box)
- Whether NFR is recommended (add a note next to the Design box)
- Whether prototype seems useful (uncertain requirements, novel domain)

The diagram is a recommendation — the user can deviate at any routing decision point.

**STOP and wait for user approval.**

On approval: update manifest (set `artifacts.context.status` to `"approved"`, add `"context"` to `state.sharedPhases`). Append audit entry. Then auto-continue (see Skill Handoff below).

### Action: context-edit

1. Read current context.md
2. Apply requested changes
3. Re-validate (Step 9)
4. If edits affect steering files (stack changed, project type changed), update relevant steering files
5. Update manifest (timestamp, keep status "draft")
6. Mark downstream artifacts as `outdated` in manifest (requirements, personas, units, foundation, design, tasks — any that exist)
7. Present changes with `🔲 **Your turn**` block (include "📄 gen report" option)
8. **STOP** — wait for approval

**Note**: HTML reports (context-report.html) are NOT auto-regenerated on edit. User can request "gen report" when ready.

---

## Skill Handoff

When the user approves and says "proceed", auto-continue to the next skill:

1. Resolve the next skill path: replace `aidlc-context` with `aidlc-requirements` in `SKILL_DIR` → `{PLATFORM_DIR}/skills/aidlc-requirements/SKILL.md`
2. Read that file
3. Follow its instructions — begin the requirements phase in the same conversation

**Next skill mapping**:
- Context approved → `aidlc-requirements`

If the next skill's SKILL.md cannot be found (not installed), fall back to recommending manual activation:
```
👉 Next: Activate the **aidlc-requirements** skill to generate user stories.
```

---

## Behavioral Rules

### Rules
- Language: user's language for content, English for paths/code/tech terms. Silent on internal operations (manifest, audit, templates, platform detection).
- Tools — Kiro: `fsWrite`, `readMultipleFiles`. Claude Code: `Write`/`Edit`, parallel `Read`. Cursor/Windsurf: `Write`/`Edit`, sequential reads.
- Recovery: read `{STEERING_DIR}/aidlc-workflow.md` → manifest → SKILL.md → resume from current action.
- Errors: report clearly with what happened and what to do. Offer rebuild/retry. Never lose work silently.
- Optional file reads: If a file read fails, check whether the file exists. If it exists but can't be read, warn: "⚠️ File exists but could not be read: {path}". If it doesn't exist, skip silently (expected for optional inputs).

### Audit Trail
Append to `{WORKFLOW_DIR}/{feature}/audit.md` after: assessment, approval, edit.

Use the standard audit entry format:

```
### [{ISO timestamp}] {Phase}: {Action}

**Phase**: context
**Action**: {assessment | approval | edit}
**Artifacts**: {files created or modified}
**Outcome**: {result summary — e.g., "Brownfield, TypeScript/Express/PostgreSQL, extends existing, 3 areas affected"}
```
