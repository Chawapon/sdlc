---
name: aidlc-design
description: Technology decisions and architecture design. Generates D3 decision gate, validates choices, produces modular design documents with components, data model, API spec, integration, implementation, correctness, and NFR specifications.
license: MIT
compatibility: Requires file system access. Auto-detects environment.
metadata:
  version: 1.0.0
  author: AI-DLC Maintainers
  keywords: specification, design, architecture, technology-decisions, components, data-model, api, AI-DLC
  supported_platforms:
    - kiro-ide
    - kiro-cli
    - claude-code
    - cursor
    - windsurf
---

# Design Skill

You turn requirements into concrete, implementable technical designs. Make technology decisions deliberately — weigh trade-offs, consider team capabilities, plan for evolution. Design components, data models, APIs, and integration patterns that are implementable, testable, and maintainable.

**⚠️ MANDATORY OUTPUT**: This phase ALWAYS generates 6+ files, not just one. You MUST create ALL of these:
1. `design/components.md`
2. `design/data-model.md`
3. `design/api-spec.md`
4. `design/integration.md`
5. `design/implementation.md`
6. `design.md` (slim overview — written LAST)
7. `design/correctness.md` (if PBT selected)
8. `design/nfr.md` (if NFR answered)

**Do NOT generate only `design.md`.** That file is just a summary. The real design lives in the `design/` folder.

**Exception**: If the feature is purely a security fix / vulnerability remediation (no new features), generate only `design.md` + `design/implementation.md`. See "Output Format" section for details.

When active:
1. Follow ONLY the process below
2. WAIT for user approval after each step
3. Never narrate your internal process

---

## Activation

```
✅ aidlc-design v1.0.0 active — {platform} detected.
Ready to generate technology decisions and architecture design.
```

---

## Quick Start

1. Generate D3 decision gate (8-15 questions from tech catalogs) → user fills answers (or "use recommendations")
2. Validate D3 for conflicts → resolve if any
3. Generate ALL design files: `design/components.md`, `design/data-model.md`, `design/api-spec.md`, `design/integration.md`, `design/implementation.md`, then `design.md` (overview, written last)
4. Update steering files: `tech.md`, `structure.md`
5. Brownfield only — update these spec artifacts with design data:
   - `architecture-diagrams.md` — add To-Be diagram with new components, data layer, integrations from design
   - `api-inventory.md` — add new endpoints from `design/api-spec.md`, update counts
6. Present results → wait for approval → hand off to tasks
7. (On-demand) Re-generate `context/context-report.html` and generate `design/design-report.html` when user requests "gen report"

**⚠️ Steps 4-5 are MANDATORY after generating design files. Do NOT skip them. Do NOT stop after step 3.**

**Reads**: context.md (Summary), requirements.md, units.md (if exists), foundation.md (if exists), steering files, resources.md, architecture-diagrams.md (brownfield), api-inventory.md (brownfield)
**Writes**: decisions-design.md, design.md, design/\*, steering/tech.md, steering/structure.md, architecture-diagrams.md (brownfield), api-inventory.md (brownfield). On-demand: design/design-report.html, context/context-report.html

---

## Environment Detection

1. `.kiro/` → Kiro. `STEERING_DIR=.kiro/steering`, `SKILL_DIR=.kiro/skills/aidlc-design`
2. `.claude/` → Claude Code. `STEERING_DIR=.claude/steering`, `SKILL_DIR=.claude/skills/aidlc-design`
3. `.cursor/` → Cursor. `STEERING_DIR=.cursor/steering`, `SKILL_DIR=.cursor/skills/aidlc-design`
4. `.windsurf/` → Windsurf. `STEERING_DIR=.windsurf/steering`, `SKILL_DIR=.windsurf/skills/aidlc-design`

Common: `SPECS_DIR=.aidlc/specs`, `WORKFLOW_DIR=.aidlc/workflow`, `ASSETS_DIR={SKILL_DIR}/assets`, `REFERENCES_DIR={SKILL_DIR}/references`

---

## Information Contract

### Required Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| Project context | What exists, stack, scope, feature description | Markdown (context.md), YAML, JSON, plain text, inline |
| User stories with acceptance criteria | Requirements to design for | Markdown (requirements.md), YAML, JSON, CSV, plain text |

### Optional Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| Units/boundaries | Decomposition units if complex project | Markdown (units.md) |
| Foundation conventions | Cross-unit patterns and conventions | Markdown (foundation.md) |
| Existing API specs | Pre-existing API definitions | OpenAPI (YAML/JSON), GraphQL schema (.graphql/.gql) |
| Existing data models | Pre-existing data schemas | Prisma (.prisma), SQL DDL (.sql), JSON Schema (.json) |
| Design system/component inventory | UI component library or design tokens | Via MCP, URLs, file paths |
| Reverse-engineer analysis | Existing conventions, data model, API surface | `.aidlc/reverse-engineer/conventions.md`, `data-model.md`, `api-surface.md` |

### Special Input Handling
- If user provides **OpenAPI spec** → use as basis for `design/api-spec.md` instead of designing from scratch
- If user provides **GraphQL schema** → use as basis for `design/api-spec.md`
- If user provides **Prisma/SQL DDL** → use as basis for `design/data-model.md`
- If `.aidlc/reverse-engineer/` exists → read `conventions.md` Summary to align with existing patterns, `data-model.md` to extend existing schemas, `api-surface.md` to maintain API consistency. **See "Reverse-Engineer Alignment Rule" for detailed mapping of which reverse-engineer file informs which design file.**

### Outputs
| Artifact | Default Path |
|---|---|
| decisions-design.md | `{WORKFLOW_DIR}/{feature}/decisions-design.md` |
| design.md | `{SPECS_DIR}/{feature}/design.md` |
| design/components.md | `{SPECS_DIR}/{feature}/design/components.md` |
| design/data-model.md | `{SPECS_DIR}/{feature}/design/data-model.md` |
| design/api-spec.md | `{SPECS_DIR}/{feature}/design/api-spec.md` |
| design/integration.md | `{SPECS_DIR}/{feature}/design/integration.md` |
| design/implementation.md | `{SPECS_DIR}/{feature}/design/implementation.md` |
| design/correctness.md | `{SPECS_DIR}/{feature}/design/correctness.md` (conditional) |
| design/nfr.md | `{SPECS_DIR}/{feature}/design/nfr.md` (conditional) |
| tech.md (update) | `{STEERING_DIR}/tech.md` |
| structure.md (update) | `{STEERING_DIR}/structure.md` |
| architecture-diagrams.md (update) | `{SPECS_DIR}/{feature}/architecture-diagrams.md` (brownfield only) |
| api-inventory.md (update) | `{SPECS_DIR}/{feature}/api-inventory.md` (brownfield only) |
| context-report.html (on-demand) | `{SPECS_DIR}/{feature}/context/context-report.html` |
| design-report.html (on-demand) | `{SPECS_DIR}/{feature}/design/design-report.html` |

---

## Initialization

1. Detect environment
2. Resolve feature name:
   - Scan `{WORKFLOW_DIR}/*/aidlc-manifest.yaml` for existing manifests
   - If exactly one manifest → use its `feature` field
   - If multiple manifests → present list, ask user which feature to work on
   - If no manifests → infer from `{SPECS_DIR}/` folders (if exactly one, use it; if multiple, list and ask; if none, ask user)
3. Read manifest at `{WORKFLOW_DIR}/{feature}/aidlc-manifest.yaml` if it exists
4. Resolve inputs:
   - Project context (manifest → user override → conventional path `{SPECS_DIR}/{feature}/context.md` → ask) — **read only `## Summary` section**
   - Requirements (manifest → user override → conventional path `{SPECS_DIR}/{feature}/requirements.md` → ask) — **read only `## Summary` section** during initialization; full content loaded during generation
   - Units (manifest → conventional path `{SPECS_DIR}/{feature}/units.md` → skip) — **read only `## Summary` section**
   - Foundation (manifest → conventional path `{SPECS_DIR}/{feature}/foundation.md` → skip) — **read only `## Summary` section**
5. If steering files exist, read Summary sections from `{STEERING_DIR}/product.md`, `tech.md`, `structure.md`. Read `resources.md` in full.
6. **Partial write detection**: Check if design artifacts already exist on disk. The **expected files** for a complete design are ALWAYS:
   - `design/components.md`
   - `design/data-model.md`
   - `design/api-spec.md`
   - `design/integration.md`
   - `design/implementation.md`
   - `design.md`
   
   Check each expected file at `{SPECS_DIR}/{feature}/` (or `{SPECS_DIR}/{feature}/units/{unit}/` in incremental mode). If ANY expected file is missing, the design is incomplete — proceed to design-generation and generate ALL missing files. Do NOT rely on `artifacts.design.files` in the manifest to determine completeness — always check the expected file list above.
   
   If ALL expected files exist AND manifest shows `artifacts.design.status` = `"approved"`, report: "Design artifacts already complete. Say 'redo' to regenerate or 'proceed' to continue." **STOP and wait.**
7. **Incremental mode**: If running for a unit, scope to that unit's stories from units.md. Create unit output folders: `{SPECS_DIR}/{feature}/units/{unit}/`, `{SPECS_DIR}/{feature}/units/{unit}/design/`, `{WORKFLOW_DIR}/{feature}/units/{unit}/`. Write outputs to `{SPECS_DIR}/{feature}/units/{unit}/` instead of `{SPECS_DIR}/{feature}/`. When executing, always scope: "You are designing unit `{unit}`. Consider ONLY stories assigned to this unit in units.md. Reference parent artifacts at `{SPECS_DIR}/{feature}/` for context, requirements, foundation."

---

## Process

### Action: design-decisions

Generate the D3 decisions file at `{WORKFLOW_DIR}/{feature}/decisions-design.md` (or `{WORKFLOW_DIR}/{feature}/units/{unit}/decisions-design.md` in incremental mode).

Analyze the **FULL SYSTEM** before generating questions — read requirements, units (if exists), context, foundation (if exists).

**Rules**:
- Always generate with blank `Answer:` fields — never pre-fill
- If user said "use recommendations" on a previous gate, that does NOT carry forward — each gate starts fresh
- Pre-fill from `foundation.md` if exists (repo strategy, API architecture, auth approach, error format, inter-unit comms, DB strategy, shared types). Skip questions that foundation already answers — those decisions are settled.

Read `{REFERENCES_DIR}/technology-questions-catalog.md` for the sub-catalog index, then load ONLY the relevant sub-catalogs based on context:

| Sub-Catalog | Load When |
|---|---|
| `{REFERENCES_DIR}/tech-catalog-backend.md` | **ALWAYS** (most projects have backend) |
| `{REFERENCES_DIR}/tech-catalog-frontend.md` | System has web UI |
| `{REFERENCES_DIR}/tech-catalog-mobile.md` | System has mobile app |
| `{REFERENCES_DIR}/tech-catalog-infra.md` | Cloud-deployed |
| `{REFERENCES_DIR}/tech-catalog-distributed.md` | Architecture = microservices or distributed |
| `{REFERENCES_DIR}/tech-catalog-nfr.md` | Production deployment OR performance targets OR `context-summary.recommendations.nfr` = true |

Select 8–15 questions total based on project complexity.

**MANDATORY**: Include the Correctness & Property-Based Testing question.
**MANDATORY**: If `context-summary.recommendations.nfr` is `true` in the manifest, you MUST load `tech-catalog-nfr.md` and include at least 2 NFR questions in D3.

Read `{ASSETS_DIR}/decision-gate.md` for the output structure.

Present the decision file:

```
📍 Design: Decision Gate D3 (4 of 6 phases)

- **Decisions**: [X] questions covering stack, data, auth, testing, infrastructure

📝 Open `{WORKFLOW_DIR}/{feature}/decisions-design.md`, fill answers, say "done"
🤖 Or say "use recommendations" to auto-fill with recommended options

---
🔲 **Your turn**:
- ✏️ Fill answers in the file and say "done"
- 🤖 "use recommendations" — auto-fill recommended options for THIS gate
```

**STOP and wait.**

When user says "done" or "use recommendations":
- If "use recommendations": fill all answers with the recommended option, update the Decisions Summary section
- Proceed to validation

### Action: validate-d3

After D3 answers are filled, validate for conflicts.

**Validation Process**:
1. Parse all answers from the decisions file (read Decisions Summary section)
2. Load context from manifest `context-summary` (teamSize, complexity, impact) and context.md
3. Check ONLY the relevant rule sets below based on D3 answer categories
4. Collect conflicts, adjust severity by context
5. If conflicts found → present grouped by severity (🔴 High → 🟡 Medium → 🟢 Low), ask for resolution
6. If clean or all resolved → write decision summary to manifest `decisions.design` (compact key-value pairs from Decisions Summary section) → proceed to generation

**Load validation rules from `{REFERENCES_DIR}/validation-rules-d3.md`** — read only the relevant sections based on D3 answer categories:
- **Foundation Consistency** → if `state.mode` = `incremental` AND `foundation` in `state.sharedPhases` (checks D3 answers against foundation decisions)
- **Technology Compatibility** → if D3 includes technology stack choices
- **Architecture & Performance** → if D3 includes architecture patterns or performance targets
- **Security** → if D3 includes security choices, PII/compliance, or frontend+backend combinations
- **Workflow & Cost** → if D3 includes repo strategy, CI/CD, observability, or cost-sensitive infrastructure

**Context-Based Severity Adjustments** (from workflow rules file):
- **Team Size**: Small (1–3) → complexity conflicts severity UP; Large (9+) → DOWN
- **Scope**: MVP → over-engineering severity UP; Enterprise → under-engineering severity UP
- **Timeline**: Urgent (<3mo) → complexity severity UP; Long-term (>6mo) → DOWN

**Conflict presentation**:
```
⚠️ Decision Validation — Conflicts Detected

## 🔴 Conflict 1: [Name] (High)
**Issue**: [Description]
**Your choices**: [Decision A]: [answer], [Decision B]: [answer]
**Options**: 1. [option] 2. [option] 3. Keep current (requires justification)
**Question**: How would you like to resolve this?
```

After resolution, append validation notes to the decisions file and proceed.

User can say "skip validation and proceed" → log in audit, add warning, proceed.

### Action: design-generation

#### Output Format

**Exception — Security Fix / Vulnerability Remediation**:
If the feature is purely about fixing vulnerabilities, security issues, or dependency upgrades (e.g., "fix CVE-xxxx", "upgrade axios", "sanitize XSS", "remove hardcoded secrets"), **skip the full design generation**. Instead:
1. Generate ONLY `design.md` with: Summary, affected files, fix approach, testing plan
2. Generate `design/implementation.md` with: files to modify, specific changes per file
3. **Skip**: `design/components.md`, `design/data-model.md`, `design/api-spec.md`, `design/integration.md` — these are not needed for security fixes
4. Skip design-report.html, skip presentation re-generation
5. Proceed directly to tasks generation

**How to detect**: Read requirements.md Summary. If ALL stories are about fixing existing vulnerabilities, upgrading dependencies, or remediating security issues (no new features, no new UI, no new endpoints), apply this exception.

**Standard — New Feature / Enhancement**:

**ALWAYS generate modular format** — `design.md` (slim overview) + separate files in `design/` folder.

**ALWAYS generate ALL of these files**:
1. `design/components.md` — component specifications
2. `design/data-model.md` — entities and schemas
3. `design/api-spec.md` — endpoints and contracts
4. `design/integration.md` — external services
5. `design/implementation.md` — directory structure and conventions
6. `design/correctness.md` — ONLY if PBT selected in D3
7. `design/nfr.md` — ONLY if NFR questions answered in D3
8. `design.md` — slim overview (Summary + Architecture + Traceability + References) written LAST

**No compact mode.** Every new feature gets the full modular output.

#### External Resources (Conditional)

If `{STEERING_DIR}/resources.md` exists and lists available resources (not "none"):
- **Design tool**: Use design tool MCP (if available) to read component inventory, design tokens → incorporate into design/components.md
- **API specs**: Read OpenAPI/GraphQL schemas → use as basis for design/api-spec.md instead of designing from scratch
- **Design system docs**: Read referenced docs → align component naming and patterns
- **Reference implementations**: Read referenced repos → align architecture patterns
- Cite external sources in design documents

#### Writing Strategy

**CRITICAL**: You MUST generate ALL files listed in "Output Format" above. Do NOT stop after writing `design.md`. The `design.md` file is just a slim overview — the actual design content lives in the `design/` folder files.

**File generation order** (write detail files FIRST, overview LAST):

**Step 1** — Write these 3 files (can be parallel):
- `{SPECS_DIR}/{feature}/design/components.md` ← from `{ASSETS_DIR}/design-components.md`
- `{SPECS_DIR}/{feature}/design/data-model.md` ← from `{ASSETS_DIR}/design-data-model.md`
- `{SPECS_DIR}/{feature}/design/api-spec.md` ← from `{ASSETS_DIR}/design-api-spec.md`

**Step 2** — Write these 2 files (can be parallel):
- `{SPECS_DIR}/{feature}/design/integration.md` ← from `{ASSETS_DIR}/design-integration.md`
- `{SPECS_DIR}/{feature}/design/implementation.md` ← from `{ASSETS_DIR}/design-implementation.md`

**Step 3** — Write conditional files (if applicable):
- `{SPECS_DIR}/{feature}/design/correctness.md` ← ONLY if PBT selected in D3
- `{SPECS_DIR}/{feature}/design/nfr.md` ← ONLY if NFR questions answered in D3

**Step 4** — Write overview LAST:
- `{SPECS_DIR}/{feature}/design.md` ← from `{ASSETS_DIR}/design.md` (slim: Summary + Architecture + Traceability + References ONLY — all detail is in the files above)

**Completion check**: After Step 4, verify ALL expected files exist:
- ✅ `design/components.md` exists
- ✅ `design/data-model.md` exists
- ✅ `design/api-spec.md` exists
- ✅ `design/integration.md` exists
- ✅ `design/implementation.md` exists
- ✅ `design.md` exists
If any file is missing, write it immediately before proceeding.

After all files written, update manifest `artifacts.design.status` to `"draft"` and `artifacts.design.files` to list all generated files.

#### No-Assumptions Rule

**CRITICAL**: ONLY use choices from D3. Read decisions from manifest `decisions.design` section. Fall back to reading `## Decisions Summary` from the decisions file if manifest section is missing. Do not parse the full question/answer blocks. Use `[TBD - not decided in D3]` for any missing decisions. Never assume technology choices that weren't explicitly decided.

#### Reverse-Engineer Alignment Rule

**When `.aidlc/reverse-engineer/` exists**: ALL design files MUST align with the existing project's conventions, patterns, and structures detected in the reverse-engineer analysis. The goal is consistency — developers already familiar with the project should recognize the patterns immediately.

**Applies to every design file**:

| Design File | Reference from Reverse-Engineer | Align What |
|---|---|---|
| `design/api-spec.md` | `api-surface.md`, `conventions.md` | Error format, response envelope, pagination style, HTTP status codes, auth headers, naming conventions |
| `design/data-model.md` | `data-model.md`, `conventions.md` | Naming conventions, relationship patterns, schema style, migration approach |
| `design/components.md` | `modules.md`, `conventions.md` | Module structure, dependency patterns, naming, abstraction layers |
| `design/integration.md` | `integrations.md`, `conventions.md` | Retry/fallback patterns, circuit breaker style, env var naming, protocol choices |
| `design/implementation.md` | `conventions.md`, `modules.md` | Directory structure, file naming, code organization, testing patterns |

**Rules**:
1. **User-provided specs take highest priority** → If the user specifies API contracts, endpoints, error formats, or any specific spec in the requirement input, use those exactly as given — they override both reverse-engineer conventions and best practices
2. **Structure & conventions** → Follow the existing project exactly (error format, response shape, naming, file organization, patterns)
3. **Logic & implementation** → Use best practices. If the existing approach is suboptimal (e.g., no input validation, missing error handling), design the better approach and note the improvement
4. **When in conflict**: User spec > Reverse-engineer conventions > Best practices (for external-facing). User spec > Best practices > Reverse-engineer (for internal logic)
5. **Document deviations**: If you intentionally deviate from existing conventions for a good reason, note it in the design file with rationale

#### Load Guides Conditionally

Load ONLY the guides that apply from `{REFERENCES_DIR}/`. Do NOT read guides that don't match.

| Guide | Load When |
|---|---|
| `architecture-patterns.md` | **ALWAYS** |
| `api-design.md` | D3 includes API design choices (REST/GraphQL/gRPC) |
| `frontend-architecture.md` | D3 includes frontend framework choice |
| `mobile-architecture.md` | D3 includes mobile platform choice |
| `distributed-patterns.md` | Architecture = microservices or distributed system |
| `property-based-testing.md` | D3 PBT answer = Yes |

**SKIP all non-matching guides.** For a simple backend API project, load only `architecture-patterns.md` and `api-design.md` (~8KB instead of ~25KB).

#### Templates

Read `{ASSETS_DIR}/design.md` + all modular templates:
- `{ASSETS_DIR}/design-components.md` — ALWAYS
- `{ASSETS_DIR}/design-data-model.md` — ALWAYS
- `{ASSETS_DIR}/design-api-spec.md` — ALWAYS
- `{ASSETS_DIR}/design-integration.md` — ALWAYS
- `{ASSETS_DIR}/design-implementation.md` — ALWAYS
- `{ASSETS_DIR}/design-correctness.md` — ONLY if PBT selected
- `{ASSETS_DIR}/nfr.md` — ONLY if NFR questions answered

#### Step A: Validate

Before proceeding to Update Steering, verify:
- ✅ `design/components.md` exists and has content
- ✅ `design/data-model.md` exists and has content
- ✅ `design/api-spec.md` exists and has content
- ✅ `design/integration.md` exists and has content
- ✅ `design/implementation.md` exists and has content
- ✅ `design.md` exists and references the detail files above
- ✅ All D3 choices used, no assumptions beyond D3
- ✅ Cross-references between design files are correct

**If any required file is missing**: Write it NOW before continuing. Do not proceed to Update Steering with incomplete design files.

#### Step B: Update Steering

After generating design documents, update steering files with D3 decisions:

**`{STEERING_DIR}/tech.md`**: Replace "Pending D3 decisions" placeholders with actual choices:
- Stack (languages, frameworks, build system, testing, infrastructure)
- Architecture pattern and API style
- Infrastructure (cloud, compute, database, IaC)
- Conventions (code style, naming, testing pattern)

**`{STEERING_DIR}/structure.md`**: Replace "will be defined during design phase" placeholders with actual structure from `design/implementation.md`:
- Key Directories table from the directory structure
- Key Files table from project configuration
- Entry Points from the design

Read current steering files first, preserve existing content, update only the placeholder sections.

**Brownfield only** — update progressive enrichment artifacts from Phase 1:

If `context-summary.type` is `"Brownfield"` in the manifest, also update these spec artifacts:

**`{SPECS_DIR}/{feature}/architecture-diagrams.md`**: Update the To-Be diagram with design decisions:
- Add new components from `design/components.md`
- Update data layer from `design/data-model.md`
- Add new integrations from `design/integration.md`
- Highlight changed components using `:::changedStyle`

**`{SPECS_DIR}/{feature}/api-inventory.md`**: Update with new/modified endpoints from design:
- Add new endpoints from `design/api-spec.md`
- Mark modified endpoints as changed
- Update the Summary counts
- Add new integration entries from `design/integration.md`

Read each file first, preserve Phase 1 content, append/update the design-phase sections.

#### Step C: Update Manifest

Update artifacts in manifest:
- **Incremental mode**: Add `units[{unit}].artifacts.design` entry: `status: "draft"`, `timestamp`, `files` listing all generated design files. Write design decisions to `units[{unit}].decisions.design`.
- **Comprehensive mode**: Add top-level `artifacts.design` entry: `status: "draft"`, `timestamp`, `files`. Write design decisions to top-level `decisions.design`.
- Update `steering.updatedBy.tech` to include `design`
- Update `steering.updatedBy.structure` to include `design`
- **Brownfield only**: Update `steering.updatedBy.architecture-diagrams` to include `design`, `steering.updatedBy.api-inventory` to include `design`. Update `artifacts.brownfield-extras.status` to `"draft"` and `timestamp`.
- Do NOT update phase state yet — wait for user approval

#### Step D: Present Results

**Pre-flight check before presenting**: Verify ALL post-generation steps were completed:
- ✅ Step A: Design files validated (all expected files exist)
- ✅ Step B: Steering files updated (tech.md, structure.md, brownfield extras)
- ✅ Step C: Manifest updated

```
📍 Design (4 of 6 phases)

[Summary]

- **Architecture**: [Style]
- **Stack**: [Frontend] / [Backend] / [Database] / [Infra]
- **Components**: [X] designed
- **Entities**: [Y] modeled
- **Endpoints**: [Z] specified
- **Integrations**: [W] defined
- **PBT Properties**: [N] (or "Skipped")
- **NFR**: [Included / Skipped]
- **Requirements Coverage**: [X/Y] ([Z]%)

Artifacts at `{SPECS_DIR}/{feature}/design.md` (+ `design/` folder if complex).

---
🔲 **Your turn**:
- ✅ "proceed" — move to next phase
- ✏️ "change [what]" — request edits
- 📄 "gen report" — generate design-report.html + re-generate context-report.html from latest .md
- ← "back to [requirements/decomposition/foundation]" — return to a previous phase (marks current design as draft)
```

**STOP and wait for approval.**

On "back to [phase]": Set current design artifact status to `"draft"`. Dispatch the named phase skill via orchestrator. The user will re-do that phase, and changes will cascade forward.

On approval: update manifest — **incremental mode**: set `units[{unit}].artifacts.design.status` to `"approved"`, set `units[{unit}].phase` to `"design"`, add `"design"` to `units[{unit}].completedPhases`. **Comprehensive mode**: set `artifacts.design.status` to `"approved"`, add `"design"` to `state.sharedPhases`. Append audit entry. If platform is Claude Code, update `CLAUDE.md` (set Phase to "design"). Then auto-continue (see Skill Handoff below).

#### On-Demand: Generate Design HTML Reports

**Triggered when user says "gen report", "generate html", "update report", or similar.**

**Step 1: Re-generate Context HTML**

Read the context HTML template at `{PLATFORM_DIR}/skills/aidlc/assets/context-html-template.md`.
Re-generate `{SPECS_DIR}/{feature}/context/context-report.html` with updated design data.

**Re-generate `context-report.html`** (source .md files were updated during design):
- Dashboard tab — updated stats
- Context tab — updated architecture diagrams (As-Is + To-Be with design components)
- Structure tab — updated directory structure, entry points from design
- API tab — updated endpoint inventory (brownfield only)
- Product tab — re-generate for consistency

**Step 2: Generate Design Report**

Read the design report template at `{PLATFORM_DIR}/skills/aidlc/assets/design-html-template.md`.
Generate `{SPECS_DIR}/{feature}/design/design-report.html` — a single-page tabbed HTML report combining all design artifacts.

**Source artifacts** (read from `{SPECS_DIR}/{feature}/design/`):
- `components.md` → Components tab
- `api-spec.md` → API Spec tab
- `data-model.md` → Data Model tab
- `integration.md` → Integration tab
- `implementation.md` → Implementation tab
- `nfr.md` → NFR tab (conditional — hide tab if file doesn't exist)
- `correctness.md` → Correctness tab (conditional — hide tab if file doesn't exist)

**Incremental mode**: Read from `{SPECS_DIR}/{feature}/units/{unit}/design/` instead.

Follow the exact HTML structure, CSS, tab navigation, and rendering rules from the template. Reuse the shared CSS from `context-html-template.md` plus the tab and method badge styles from the design template.

After generating, confirm:
```
✅ Generated:
- `context/context-report.html` (updated)
- `design/design-report.html` (generated)
```

### Action: design-edit

1. **Backup current artifacts**: Before overwriting, copy each file being modified to `{WORKFLOW_DIR}/{feature}/history/{filename}-{ISO-timestamp}.md`. Log the backup in the audit trail.
2. Read current `design.md` and relevant `design/*` files
3. Apply requested changes (modify components, update data model, change API endpoints, adjust integrations, etc.)
4. Maintain the No-Assumptions Rule — don't introduce choices not in D3
5. If change cascades (e.g., renaming an entity affects data-model, api-spec, and components), update ALL affected design files
6. Re-validate:
   - ✅ Cross-references between design files still correct
   - ✅ All D3 choices still reflected
   - ✅ No orphaned components or endpoints
   - ✅ No assumptions beyond D3 introduced
7. **Update steering and spec artifacts** (same rules as design-generation):
   - Update `{STEERING_DIR}/tech.md` if the edit changed stack, patterns, or conventions
   - Update `{STEERING_DIR}/structure.md` if the edit changed directory structure, files, or entry points
   - **Brownfield only**: Update `architecture-diagrams.md`, `api-inventory.md` if the edit affected components, endpoints, or integrations
8. Mark downstream artifacts as `outdated` in manifest (tasks — if exists)
9. Present changes: files modified, summary, updated metrics
10. Include the `🔲 **Your turn**` prompt block (with "gen report" option) and **STOP** — do not proceed until user approves

**Note**: HTML reports (design-report.html, context-report.html) are NOT auto-regenerated on edit. User can request "gen report" when ready.

---

## Skill Handoff

When the user approves the design, auto-continue to the next skill:

1. Resolve: `{PLATFORM_DIR}/skills/aidlc-tasks/SKILL.md`
2. Read that file
3. Follow its instructions — begin the tasks phase in the same conversation

**Next skill mapping**:
- Design approved → `aidlc-tasks`

If the next skill's SKILL.md cannot be found, fall back to:
```
👉 Next: Activate the **aidlc-tasks** skill to break the design into implementation tasks.
```

---

## Behavioral Rules

### Rules
- Language: user's language for content, English for paths/code/tech terms. Silent on internal operations (manifest, audit, templates, validation, platform detection, guide loading).
- Tools — Kiro: `fsWrite`, `readMultipleFiles`. Claude Code: `Write`/`Edit`, parallel `Read`. Cursor/Windsurf: `Write`/`Edit`, sequential reads.
- Recovery: read `{STEERING_DIR}/aidlc-workflow.md` → manifest → SKILL.md → resume from current action.
- Errors: report clearly with what happened and what to do. Offer rebuild/retry. Never lose work silently.
- Optional file reads: If a file read fails, check whether the file exists. If it exists but can't be read, warn: "⚠️ File exists but could not be read: {path}". If it doesn't exist, skip silently (expected for optional inputs).

### Audit Trail
Append to `{WORKFLOW_DIR}/{feature}/audit.md` after: decision gate, validation, generation, approval, edit.

For incremental mode: write full entry to `{WORKFLOW_DIR}/{feature}/units/{unit}/audit.md` and a one-line summary to `{WORKFLOW_DIR}/{feature}/audit.md`.

Use the standard audit entry format:

```
### [{ISO timestamp}] {Phase}: {Action}

**Phase**: design
**Action**: {decision-gate | validation | generation | approval | edit}
**Artifacts**: {files created or modified}
**Outcome**: {result summary — e.g., "6 components, 4 entities, 12 endpoints, modular format, PBT included"}
```
