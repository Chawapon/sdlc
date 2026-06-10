---
name: aidlc-atx-reverse-engineer
description: Transform ATX Documentation CLI output into AI-DLC reverse-engineer format. Reads ATXDocumentation/ folder and generates the standard 9 .md files + HTML dashboard in .aidlc/reverse-engineer/.
license: MIT
compatibility: Requires file system access. Auto-detects environment.
metadata:
  version: 1.0.0
  author: AI-DLC Maintainers
  keywords: atx, transform, reverse-engineer, documentation, migration, AI-DLC
  supported_platforms:
    - kiro-ide
    - kiro-cli
    - claude-code
    - cursor
    - windsurf
---

# ATX Reverse Engineer Transform Skill

You transform existing ATX Documentation CLI output into the standard AI-DLC reverse-engineer format. This is a **mapping/transformation** skill — you read structured documentation from `ATXDocumentation/` and produce the 9 canonical `.md` files that downstream AI-DLC phases expect.

When active:
1. Follow ONLY the process below
2. Read ATX source files, map content to reverse-engineer templates
3. Generate output files in the target directory
4. Never re-analyze source code — trust the ATX documentation as ground truth

---

## Activation

```
✅ aidlc-atx-reverse-engineer v1.0.0 active — {platform} detected.
Ready to transform ATX documentation. Provide source path or say "default" for ATXDocumentation/.
```

---

## Quick Start

1. User activates skill
2. Skill detects ATX documentation folder (default: `ATXDocumentation/`)
3. Reads all ATX source files
4. Maps content to the 9 reverse-engineer output files using templates
5. Generates HTML dashboard
6. Presents summary

**Reads**: `ATXDocumentation/` (or user-specified path)
**Writes**: `.aidlc/reverse-engineer/` (9 analysis documents + HTML)

---

## Environment Detection

1. `.kiro/` → Kiro. `STEERING_DIR=.kiro/steering`, `SKILL_DIR=.kiro/skills/aidlc-atx-reverse-engineer`
2. `.claude/` → Claude Code. `STEERING_DIR=.claude/steering`, `SKILL_DIR=.claude/skills/aidlc-atx-reverse-engineer`
3. `.cursor/` → Cursor. `STEERING_DIR=.cursor/steering`, `SKILL_DIR=.cursor/skills/aidlc-atx-reverse-engineer`
4. `.windsurf/` → Windsurf. `STEERING_DIR=.windsurf/steering`, `SKILL_DIR=.windsurf/skills/aidlc-atx-reverse-engineer`

Common: `OUTPUT_DIR=.aidlc/reverse-engineer`, `TEMPLATE_DIR=.kiro/skills/aidlc-reverse-engineer/assets`

---

## Information Contract

### Required Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| ATX Documentation | Output from ATX Transform CLI | `ATXDocumentation/` folder with standard structure |

### Optional Inputs
| Information | Description | Accepted Formats |
|---|---|---|
| Source path | Custom path to ATX docs | Directory path (default: `ATXDocumentation/`) |
| Output path | Custom output directory | Directory path (default: `.aidlc/reverse-engineer/`) |

### Outputs
| Artifact | Path | Description |
|---|---|---|
| overview.md | `{OUTPUT_DIR}/overview.md` | System overview, stack, architecture, module map |
| modules.md | `{OUTPUT_DIR}/modules.md` | Module inventory with responsibilities, dependencies, coupling |
| data-model.md | `{OUTPUT_DIR}/data-model.md` | Extracted schemas, relationships, access patterns |
| api-surface.md | `{OUTPUT_DIR}/api-surface.md` | All endpoints with handlers, auth, request/response shapes |
| business-rules.md | `{OUTPUT_DIR}/business-rules.md` | Domain logic — validations, state machines, calculations, invariants |
| features.md | `{OUTPUT_DIR}/features.md` | Detected feature areas with implementing modules and routes |
| integrations.md | `{OUTPUT_DIR}/integrations.md` | External services, queues, caches, third-party APIs |
| conventions.md | `{OUTPUT_DIR}/conventions.md` | Detected patterns — naming, error handling, auth, logging, testing |
| debt.md | `{OUTPUT_DIR}/debt.md` | Technical debt signals — complexity, dead code, coverage gaps |
| reverse-engineer.html | `{OUTPUT_DIR}/reverse-engineer.html` | Single-file interactive HTML dashboard |

---

## ATX → Reverse-Engineer Mapping

This is the core mapping table. Each reverse-engineer output file draws from specific ATX source files:

| Output File | Primary ATX Sources | Secondary ATX Sources |
|---|---|---|
| `overview.md` | `project-overview.md`, `architecture/system-overview.md` | `analysis/code-metrics.md`, `reference/program-structure.md` |
| `modules.md` | `reference/modules.md`, `architecture/components.md` | `architecture/dependencies.md`, `reference/program-structure.md` |
| `data-model.md` | `reference/data-models.md`, `reference/interfaces.md` | `architecture/patterns.md` |
| `api-surface.md` | `reference/api-reference.md`, `reference/interfaces.md` | `architecture/system-overview.md` (auth section) |
| `business-rules.md` | `behavior/business-logic.md`, `behavior/decision-logic.md` | `behavior/workflows.md`, `behavior/error-handling.md` |
| `features.md` | `behavior/workflows.md`, `reference/modules.md` | `architecture/components.md`, `behavior/business-logic.md` |
| `integrations.md` | `architecture/dependencies.md`, `reference/api-reference.md` | `architecture/system-overview.md`, `specialized/documentation.md` |
| `conventions.md` | `architecture/patterns.md`, `analysis/security-patterns.md` | `behavior/error-handling.md`, `reference/program-structure.md` |
| `debt.md` | `analysis/tech-debt.md`, `technical-debt-report.md` | `technical-debt/*.md`, `analysis/complexity-analysis.md`, `analysis/security-patterns.md` |

---

## Process

### Step 1: Validate ATX Source

1. Check that the ATX documentation folder exists
2. Verify the expected structure is present:
   - `project-overview.md` or `README.md`
   - `architecture/` folder
   - `reference/` folder
   - `behavior/` folder (optional — may not exist in all ATX outputs)
   - `analysis/` folder (optional)
   - `technical-debt/` folder (optional)
3. If critical files are missing, warn and proceed with available data

**Present**:
```
📍 ATX Source Validated

- **Source**: {path}
- **Files found**: [X] across [Y] directories
- **Missing sections**: [list or "none"]

Proceeding with transformation...
```

---

### Step 2: Read All ATX Sources

Read all available ATX documentation files. Group by target output:

**For overview.md**: Read `project-overview.md`, `architecture/system-overview.md`, `analysis/code-metrics.md`
**For modules.md**: Read `reference/modules.md`, `architecture/components.md`, `architecture/dependencies.md`
**For data-model.md**: Read `reference/data-models.md`, `reference/interfaces.md`
**For api-surface.md**: Read `reference/api-reference.md`, `reference/interfaces.md`
**For business-rules.md**: Read `behavior/business-logic.md`, `behavior/decision-logic.md`, `behavior/workflows.md`
**For features.md**: Read `behavior/workflows.md`, `reference/modules.md`, `architecture/components.md`
**For integrations.md**: Read `architecture/dependencies.md`, `reference/api-reference.md`
**For conventions.md**: Read `architecture/patterns.md`, `behavior/error-handling.md`, `analysis/security-patterns.md`
**For debt.md**: Read `analysis/tech-debt.md`, `technical-debt-report.md`, `technical-debt/*.md`, `analysis/complexity-analysis.md`

---

### Step 3: Transform and Generate

For each output file:
1. **Read the template** from `{TEMPLATE_DIR}/{filename}` (the assets in `aidlc-reverse-engineer/assets/`)
2. **Match the template EXACTLY** — use the same section headings, table columns, list structure, and layout order as defined in the template
3. Map ATX content to fill in the template placeholders
4. Add timestamp header: `<!-- Analyzed: {ISO timestamp} | Source: ATX Transform | Scope: full project -->`
5. Write to `{OUTPUT_DIR}/{filename}`

**CRITICAL — FORMAT COMPLIANCE**: The output files MUST follow the exact format, section order, table columns, and layout defined in `{TEMPLATE_DIR}/`. Do NOT invent new sections, reorder sections, rename columns, or use different table structures. The templates are the single source of truth for output format.

**IMPORTANT**: The templates in `{TEMPLATE_DIR}/` use ASCII art as placeholders for diagrams. For `.md` output files, ASCII art is fine. For HTML output, you MUST convert ASCII art diagrams to Mermaid syntax using `<div class="mermaid">` blocks — follow the HTML template instructions in `.kiro/skills/aidlc/assets/reverse-engineer-html-template.md`.

#### Transformation Rules

- **Template is law**: Every output file MUST have the same sections, same table column headers, and same structural layout as its corresponding template in `{TEMPLATE_DIR}/`. If the template has a table with columns `| A | B | C |`, your output MUST use `| A | B | C |` — not `| A | B | D |` or `| A | C |`.
- **Preserve factual content**: Do not invent data. If ATX doesn't have info for a template section, write "Not documented in ATX source" or leave the placeholder — but keep the section heading present.
- **Normalize format**: ATX uses various table/list formats. Normalize to the reverse-engineer template format (exact columns and structure from the template).
- **Cite sources**: Where ATX provides file:line references, preserve them. Where ATX provides general descriptions, include them as-is.
- **Merge multiple sources**: When multiple ATX files contribute to one output section, merge logically without duplication.
- **No extra sections**: Do NOT add sections that don't exist in the template. If you have extra information that doesn't fit any template section, append it as a note under the closest matching section.

#### Diagram Format (CRITICAL)

Diagrams have different formats depending on the output type:

**In `.md` output files** — ASCII art is acceptable:
```
  containers
    ├──▶ components
    ├──▶ actions
    └──▶ helpers
```

**In HTML output** (`reverse-engineer.html`) — MUST use Mermaid syntax via `<div class="mermaid">`:
```html
<div class="mermaid">
graph LR
    containers --> components
    containers --> actions
    containers --> helpers
</div>
```

**Conversion rules for HTML generation**:
- ASCII art dependency graphs from `.md` → convert to Mermaid `graph LR` or `graph TD`
- ASCII state machines from `.md` → convert to Mermaid `stateDiagram-v2`
- ASCII data flow from `.md` → convert to Mermaid `graph TD`
- JSON-like state trees (e.g., store/state shape) → convert to Mermaid `graph TD` showing store → slices hierarchy
- ATX `diagrams/` folder may contain Mermaid diagrams — use them directly in HTML
- Only use `<pre class="code-block">` for JSON/code examples and directory trees, NOT for relationship diagrams or state trees
- The HTML template (`.kiro/skills/aidlc/assets/reverse-engineer-html-template.md`) has full instructions for Mermaid rendering including CDN script inclusion

**Example — State Tree as Mermaid (NOT as JSON pre block)**:
```html
<div class="mermaid">
graph TD
    Store["Store"] --> launcher["launcher<br/>menus, navigation, balance"]
    Store --> user["user<br/>identity, level"]
    Store --> appInfo["appInfo<br/>name, version"]
    Store --> modal["modal<br/>visibility flags"]
    Store --> firstLogin["firstLogin<br/>form state"]
</div>
```
Do NOT render state trees as:
```html
<!-- WRONG -->
<pre class="code-block">{ launcher: {...}, user: {...} }</pre>
```

#### File-Specific Transform Instructions

**RULE**: For each file below, read the corresponding template at `{TEMPLATE_DIR}/{filename}` FIRST. Your output MUST match the template's exact section headings, table column headers, and structural layout. The instructions below tell you WHERE to get the data — the template tells you HOW to format it.

##### overview.md
**Template**: `{TEMPLATE_DIR}/overview.md`
**Required sections** (in order): Summary, Stack, Architecture Pattern, Entry Points, Project Statistics

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | 10-line narrative paragraph | `project-overview.md` Purpose + Business Context |
| Stack | Table: `\| Layer \| Technology \|` | `architecture/system-overview.md` Technology Stack |
| Architecture Pattern | Pattern name + ASCII diagram | `architecture/patterns.md` main pattern |
| Entry Points | Table: `\| Entry Point \| Type \| File \| Description \|` | `reference/modules.md` or `architecture/system-overview.md` |
| Project Statistics | Table: `\| Metric \| Value \|` | `analysis/code-metrics.md` |

##### modules.md
**Template**: `{TEMPLATE_DIR}/modules.md`
**Required sections** (in order): Summary, Modules, Dependency Graph, Circular Dependencies, Module Details

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + brief characterization | `reference/modules.md` |
| Modules | Table: `\| Module \| Purpose \| Files \| Test Coverage \| Dependencies \|` | `reference/modules.md` module sections |
| Dependency Graph | ASCII graph | `architecture/dependencies.md` Internal Module Dependency Graph |
| Circular Dependencies | Table: `\| Cycle \| Modules \| Severity \|` (or "No circular dependencies detected.") | `analysis/dependency-analysis.md` |
| Module Details | Per-module: Path, Exports, Imports, Responsibilities | `reference/modules.md` per-module tables |

##### data-model.md
**Template**: `{TEMPLATE_DIR}/data-model.md`
**Required sections** (in order): Summary, Entities, Entity Details (with Fields/Relationships/Indexes/Access Patterns sub-sections), ER Diagram

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + source + characterization | `reference/data-models.md` |
| Entities | Table: `\| Entity \| Source \| Fields \| Relationships \|` | `reference/data-models.md` state shape and domain types |
| Entity Details | Per-entity: Fields table (`\| Field \| Type \| Nullable \| Default \| Constraints \|`), Relationships table (`\| Target \| Type \| FK \| Cascade \|`), Indexes table (`\| Name \| Fields \| Type \|`), Access Patterns (bullet list) | `reference/data-models.md`, `reference/interfaces.md` |
| ER Diagram | ASCII ER diagram | Infer from state shape nesting and type references |

**Notes for data-model.md**:
- Each state slice and domain type becomes an entity
- For frontend apps with Redux state: treat each reducer slice as an entity
- In HTML output, render the ER Diagram as Mermaid `graph TD` (NOT as JSON code block)
- API Response Envelope Patterns: group by envelope pattern type, NOT by individual endpoint

##### api-surface.md
**Template**: `{TEMPLATE_DIR}/api-surface.md`
**Required sections** (in order): Summary, Endpoints, Endpoint Details, Auth Patterns

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + route groups + characterization | `reference/api-reference.md` |
| Endpoints | Table: `\| Method \| Path \| Handler \| Auth \| Description \|` | `reference/api-reference.md` endpoint tables |
| Endpoint Details | Per-route-group: Handler, Middleware, Request, Response, Errors | `reference/api-reference.md` + `reference/modules.md` API Module |
| Auth Patterns | Table: `\| Pattern \| Type \| Applied To \| Implementation \|` | `reference/api-reference.md` Authentication + `analysis/security-patterns.md` |

##### business-rules.md
**Template**: `{TEMPLATE_DIR}/business-rules.md`
**Required sections** (in order): Summary, Rules by Domain, State Machines

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + domains + characterization | `behavior/business-logic.md` |
| Rules by Domain | Per-domain table: `\| Rule \| Type \| Description \| Location \| Trigger \|` | `behavior/business-logic.md` numbered sections |
| State Machines | Per-machine: Entity, Location, States & Transitions table (`\| From \| Event \| To \| Guard \|`) + ASCII state diagram | `behavior/decision-logic.md` |

##### features.md
**Template**: `{TEMPLATE_DIR}/features.md`
**Required sections** (in order): Summary, Feature Inventory, Feature Details

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + status breakdown + characterization | `behavior/workflows.md` |
| Feature Inventory | Table: `\| Feature \| Status \| Modules \| Routes \| Entities \|` | `behavior/workflows.md` workflow sections |
| Feature Details | Per-feature: Status, Description, User-Facing Capabilities (bullets), Implementing Code Paths table (`\| Component \| File \| Function/Class \|`) | `behavior/workflows.md` + `reference/modules.md` |

**Note**: All features from ATX are "complete" unless noted otherwise.

##### integrations.md
**Template**: `{TEMPLATE_DIR}/integrations.md`
**Required sections** (in order): Summary, Integrations, Integration Details

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + characterization | `reference/api-reference.md` |
| Integrations | Table: `\| Service \| Protocol \| Direction \| Data Flow \| Error Handling \|` | `reference/api-reference.md` (group by service domain) |
| Integration Details | Per-service: Protocol, Direction, Config, Endpoints Called table (`\| Method \| URL/Topic \| Purpose \|`), Retry & Fallback (bullets), Environment Variables table (`\| Variable \| Purpose \| Required \|`) | `architecture/dependencies.md` + `architecture/system-overview.md` Environments |

##### conventions.md
**Template**: `{TEMPLATE_DIR}/conventions.md`
**Required sections** (in order): Summary, Naming Conventions, Error Handling, Auth Pattern, Logging Pattern, Testing Pattern, Code Organization

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Brief characterization | `architecture/patterns.md` |
| Naming Conventions | Table: `\| Element \| Convention \| Example \| Consistency \|` | `architecture/patterns.md` or infer from `reference/modules.md` |
| Error Handling | Pattern, Location, Custom Errors, Consistency | `behavior/error-handling.md` |
| Auth Pattern | Pattern, Location, Applied Via, Consistency | `reference/api-reference.md` Authentication |
| Logging Pattern | Library, Format, Levels Used, Consistency | `architecture/patterns.md` or `behavior/business-logic.md` |
| Testing Pattern | Framework, Style, Location, Mocking, Consistency | `analysis/code-metrics.md` or `migration/test-specifications.md` |
| Code Organization | Pattern + Example Structure (directory layout) | `architecture/patterns.md` Container/Presentational pattern |

##### debt.md
**Template**: `{TEMPLATE_DIR}/debt.md`
**Required sections** (in order): Summary, Debt Inventory, Complexity Hotspots, Coverage Gaps, Dependency Issues

| Section | Template Format | ATX Source |
|---|---|---|
| Summary | Count + severity breakdown + characterization | `analysis/tech-debt.md` |
| Debt Inventory | Table: `\| # \| Item \| Type \| Severity \| Location \| Description \|` | `analysis/tech-debt.md` Categorized Findings |
| Complexity Hotspots | Table: `\| File \| Function \| Cyclomatic Complexity \| Lines \| Issue \|` | `analysis/complexity-analysis.md` |
| Coverage Gaps | Table: `\| Area \| Type \| Impact \| Description \|` | `analysis/tech-debt.md` Low Severity items about testing |
| Dependency Issues | Table: `\| Dependency \| Issue \| Current \| Latest \| Risk \|` | `architecture/dependencies.md` Status column (Outdated/Deprecated) |

---

### Step 4: Generate HTML Presentation

After all 9 `.md` files are generated:

1. Read the HTML template from `.kiro/skills/aidlc/assets/reverse-engineer-html-template.md`
2. Generate `{OUTPUT_DIR}/reverse-engineer.html` — a single self-contained HTML file
3. Include all 9 sections since all files are generated
4. Navigation uses anchor links (`#section-id`)
5. Include mermaid.js CDN script before `</body>`
6. **HTML Diagram Override Rules** (apply when converting `.md` content to HTML):
   - State Tree / store hierarchy → `<div class="mermaid">graph TD</div>` (NEVER `<pre class="code-block">`)
   - Module dependency graph → `<div class="mermaid">graph LR</div>`
   - State machines → `<div class="mermaid">stateDiagram-v2</div>`
   - Architecture / data flow → `<div class="mermaid">graph TD</div>`
   - Directory trees → `<pre class="code-block">` (this is the ONLY diagram type that stays as pre)
   - JSON/code examples → `<pre class="code-block">`

---

### Step 5: Present Results

```
📍 ATX → Reverse Engineer Transform Complete

✅ Source: {ATX_PATH} ({X} files read)
✅ Output: {OUTPUT_DIR}/ (9 documents + HTML dashboard)

Generated files:
- overview.md — System overview, stack, architecture
- modules.md — Module inventory and dependencies
- data-model.md — Data schemas and relationships
- api-surface.md — API endpoints and contracts
- business-rules.md — Domain logic and rules
- features.md — Feature areas and capabilities
- integrations.md — External service integrations
- conventions.md — Code patterns and conventions
- debt.md — Technical debt assessment

📊 HTML Dashboard: {OUTPUT_DIR}/reverse-engineer.html

---
🔲 **Your turn**:
- 🔍 "review [file]" — inspect a specific output file
- 🔄 "regenerate [file]" — re-transform a specific file
- 🔄 "regenerate all" — re-run full transformation
- ✅ "done" — transformation complete
- 👉 "start context" — proceed to aidlc-context
```

**STOP and wait.**

---

## Actions

### Action: review

When user says "review [file]":
1. Read the specified output file from `{OUTPUT_DIR}/`
2. Present its content with a brief quality assessment
3. Note any sections that have "Not documented in ATX source"

### Action: regenerate

When user says "regenerate [file]" or "regenerate all":
1. Re-read the relevant ATX source files
2. Re-apply the transformation
3. Overwrite the output file(s)
4. Re-generate HTML dashboard
5. Present what changed

### Action: supplement

When user says "supplement [file]" or "add detail to [file]":
1. Read the current output file
2. Read the actual source code (not just ATX docs) for the relevant area
3. Enrich the output with additional detail from source code analysis
4. Update the file with merged content
5. Re-generate HTML dashboard

---

## Handling Missing ATX Sections

Not all ATX outputs have the same structure. Handle gracefully:

| Missing Section | Impact | Action |
|---|---|---|
| `behavior/` folder | business-rules.md, features.md will be sparse | Generate with available data, note gaps |
| `analysis/` folder | debt.md will lack metrics | Use `technical-debt/` as primary source |
| `technical-debt/` folder | debt.md will lack detail | Use `analysis/tech-debt.md` only |
| `diagrams/` folder | No impact on output | Diagrams are supplementary |
| `migration/` folder | No impact on output | Migration docs are not mapped |
| `specialized/` folder | Minor impact on integrations.md | Skip gracefully |

---

## Skill Handoff

When user says "start context" or "done, start context":
1. Confirm that `{OUTPUT_DIR}/` has all 9 files
2. Suggest activating `aidlc-context` which will detect `.aidlc/reverse-engineer/`

```
👉 Next: Activate **aidlc-context** to generate the context document.
It will automatically read your reverse-engineer analysis.
```

---

## Behavioral Rules

### Rules
- Language: user's language for presentation, English for paths/code/tech terms.
- This is a TRANSFORM skill — do NOT re-analyze source code. Trust ATX documentation as the source of truth.
- If ATX content contradicts what you know about the codebase, preserve the ATX content and add a note.
- **Template compliance**: ALWAYS read the template file from `{TEMPLATE_DIR}/{filename}` before generating each output. The template defines the exact sections, table columns, and layout. Your output MUST match. Do not deviate.
- **Section completeness**: If a template section cannot be filled from ATX data, keep the section heading and write "Not documented in ATX source" — do NOT remove the section.
- **Column fidelity**: Table column headers must be identical to the template. Do not rename, add, or remove columns.
- Tools — Kiro: `fsWrite`, `readMultipleFiles`, `invokeSubAgent`. Claude Code: `Write`/`Edit`, `Read`, `Agent`. Cursor/Windsurf: `Write`/`Edit`, sequential reads.
- Recovery: read `{OUTPUT_DIR}/` for existing output → check which files exist → resume from last incomplete file.
- Errors: report clearly. If an ATX source file can't be read, warn and continue with available data.

### Quality Principles
- Completeness over perfection — generate all 9 files even if some sections are sparse
- Preserve source attribution — keep file:line references from ATX
- No fabrication — if data isn't in ATX, say so rather than guessing
- Consistent format — all output files must match the template structure exactly
- Timestamps on every file for freshness tracking

### Timestamps
Every generated file includes:
```
<!-- Analyzed: {ISO timestamp} | Source: ATX Transform | Scope: full project -->
```
