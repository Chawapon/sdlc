# Design HTML Template

**Path**: `{SPECS_DIR}/{feature}/design/design-report.html`
**Language**: Generate in English only.
**When to generate**: After Phase 4 design-generation is complete and approved.

**Output files**:
- `{SPECS_DIR}/{feature}/design/design-report.html` — English only

**CRITICAL**: Use the EXACT same CSS from `context-html-template.md`. This is a single-page tabbed report — all sections in one HTML file with tab navigation. Tabs: Components, API Spec, Data Model, Integration, Implementation + conditional: NFR, Correctness.

---

## HTML Structure

Single HTML file with tabs. Each tab renders content from one design artifact. 5 tabs always present + 2 conditional tabs (NFR, Correctness).

```html
<!DOCTYPE html>
<html lang="[th|en]">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[FEATURE] — Design Report</title>
  <script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
  <script>mermaid.initialize({startOnLoad:true, theme:'default', flowchart:{useMaxWidth:true}});</script>
  <style>
    /* === REUSE EXACT CSS from context-html-template.md === */

    /* === ADDITIONAL: Tab styles === */
    .tabs {
      display: flex;
      border-bottom: 2px solid var(--border);
      margin-bottom: 1.5rem;
      overflow-x: auto;
    }
    .tab-btn {
      padding: 0.75rem 1.25rem;
      border: none;
      background: none;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--text-secondary);
      border-bottom: 3px solid transparent;
      transition: all 0.2s;
      white-space: nowrap;
    }
    .tab-btn:hover { color: var(--primary); background: #f1f3f4; }
    .tab-btn.active {
      color: var(--primary);
      border-bottom-color: var(--primary);
      font-weight: 600;
    }
    .tab-content { display: none; }
    .tab-content.active { display: block; }
  </style>
</head>
<body>

  <!-- Nav bar -->
  <nav class="nav">
    <a href="../context/index.html" class="nav-brand">[FEATURE] — Design Report</a>
    <div class="nav-links">
      <a href="../context/index.html">← Back to Dashboard</a>
    </div>
  </nav>

  <div class="container">

    <!-- Page header -->
    <div class="page-header">
      <h1>[FEATURE] — Technical Design</h1>
      <div class="subtitle">[Phase 4 design summary — one line]</div>
      <div class="meta">
        <span>Generated: [DATE]</span>
        <span>Architecture: [pattern from D3]</span>
        <span>API Style: [from D3]</span>
      </div>
    </div>

    <!-- Tab navigation -->
    <div class="tabs">
      <button class="tab-btn active" onclick="showTab('components')">Components</button>
      <button class="tab-btn" onclick="showTab('api')">API Spec</button>
      <button class="tab-btn" onclick="showTab('data')">Data Model</button>
      <button class="tab-btn" onclick="showTab('integration')">Integration</button>
      <button class="tab-btn" onclick="showTab('implementation')">Implementation</button>
      <!-- NFR tab: show only if design/nfr.md exists -->
      <button class="tab-btn" onclick="showTab('nfr')">NFR</button>
      <!-- Correctness tab: show only if design/correctness.md exists -->
      <button class="tab-btn" onclick="showTab('correctness')">Correctness</button>
    </div>

    <!-- Tab: Components -->
    <div id="tab-components" class="tab-content active">
      <!-- Render design/components.md content here -->
      <!-- Component list as cards, each with responsibilities, interfaces, dependencies -->
    </div>

    <!-- Tab: API Spec -->
    <div id="tab-api" class="tab-content">
      <!-- Render design/api-spec.md content here -->
      <!-- Endpoints grouped by resource, with method badges, request/response tables -->
    </div>

    <!-- Tab: Data Model -->
    <div id="tab-data" class="tab-content">
      <!-- Render design/data-model.md content here -->
      <!-- Entity tables with fields, types, constraints -->
      <!-- Mermaid ER diagram if present -->
    </div>

    <!-- Tab: Integration -->
    <div id="tab-integration" class="tab-content">
      <!-- Render design/integration.md content here -->
      <!-- External service cards, event schemas, sequence diagrams (Mermaid) -->
    </div>

    <!-- Tab: Implementation -->
    <div id="tab-implementation" class="tab-content">
      <!-- Render design/implementation.md content here -->
      <!-- Directory structure, file conventions, naming patterns -->
    </div>

    <!-- Tab: NFR (only if design/nfr.md exists) -->
    <div id="tab-nfr" class="tab-content">
      <!-- Render design/nfr.md content here -->
      <!-- Performance targets, Security, Availability, Scalability, Infrastructure, Observability, CI/CD -->
      <!-- Each section as a card with key-value lists or tables -->
    </div>

    <!-- Tab: Correctness (only if design/correctness.md exists) -->
    <div id="tab-correctness" class="tab-content">
      <!-- Render design/correctness.md content here -->
      <!-- Property-based testing properties, invariants, state machine models -->
      <!-- Each property as a card with: name, description, generator strategy, expected behavior -->
    </div>

  </div>

  <footer class="footer">
    Generated by AI-DLC Workflow — [DATE] | Feature: [FEATURE] | Phase 4: Design
  </footer>

  <script>
    function showTab(name) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
      document.getElementById('tab-' + name).classList.add('active');
      event.target.classList.add('active');
    }
  </script>

</body>
</html>
```

---

## Tab Content Rendering Rules

### Components Tab
- **MUST render ALL components** from `design/components.md` — do NOT summarize or skip any component.
- Each component as a `.card` with:
  - Component name as `<h3>`
  - Responsibilities as bullet list
  - Interfaces/methods as table (name, params, return type) — render ALL methods
  - Dependencies as badge list

### API Spec Tab
- **MUST render ALL endpoints** from `design/api-spec.md` — do NOT summarize, truncate, or skip any endpoint. Every endpoint in the source file must appear in the HTML.
- Group endpoints by resource/domain (use the section headers from api-spec.md)
- Each group as a `.card` with the group name as `<h2>`
- Each endpoint rendered with:
  - Method badge: `<span class="badge badge-[method]">GET</span>` (add CSS: `.badge-get{background:#e8f5e9;color:#2e7d32}`, `.badge-post{background:#e3f2fd;color:#1565c0}`, `.badge-put{background:#fff3e0;color:#e65100}`, `.badge-delete{background:#fce8e6;color:#c62828}`)
  - Path as `<code>`
  - Description
  - Auth required (Yes/No)
  - Request body: render ALL fields from the request table in api-spec.md (field name, type, required, description)
  - Response body: render ALL fields from the response table in api-spec.md (field name, type, description)
  - Error responses: render ALL error codes and descriptions if listed
- **Completeness check**: After generating, count the endpoints in the HTML and compare with the source api-spec.md. They MUST match. If any endpoint is missing, add it before proceeding.

### Data Model Tab
- **MUST render ALL entities** from `design/data-model.md` — do NOT summarize or skip any entity.
- Each entity as a `.card` with field table (name, type, constraints, description) — render ALL fields
- If Mermaid ER diagram exists in data-model.md, render in `<div class="mermaid">` block

### Integration Tab
- **MUST render ALL external services** from `design/integration.md` — do NOT summarize or skip any service.
- Each external service as a `.card` with:
  - Service name, base URL, auth method
  - Endpoints used (as table) — render ALL endpoints
  - Event schemas (if async) — render ALL schemas
- Sequence diagrams rendered as Mermaid if present

### Implementation Tab
- **MUST render ALL content** from `design/implementation.md` — do NOT summarize or skip any section.
- Directory structure as indented code block or tree — render the FULL tree
- File naming conventions as key-value list
- Key patterns and conventions as bullet list

### NFR Tab (only if design/nfr.md exists)
- Performance card: response time, throughput, concurrent users as key-value list
- Security card: auth, encryption, compliance as key-value list + roles/permissions table
- Availability card: SLA, RPO, RTO, backup as key-value list
- Infrastructure card: compute, storage, networking as tables
- Observability card: logging, metrics, tracing, alerting as table
- CI/CD card: pipeline stages, environments, deploy strategy as table

### Correctness Tab (only if design/correctness.md exists)
- Each property as a `.card` with:
  - Property name as `<h3>`
  - Description as paragraph
  - Type badge: `<span class="badge badge-invariant">Invariant</span>`, `<span class="badge badge-stateful">Stateful</span>`, `<span class="badge badge-roundtrip">Round-trip</span>`
  - Generator strategy as key-value list (input types, ranges, edge cases)
  - Expected behavior / oracle as bullet list
  - Related components as badge list
- State machine models rendered as Mermaid `stateDiagram-v2` if present

---

## Additional CSS for Method Badges

Add these to the `<style>` block:
```css
.badge-get { background: #e8f5e9; color: #2e7d32; }
.badge-post { background: #e3f2fd; color: #1565c0; }
.badge-put { background: #fff3e0; color: #e65100; }
.badge-delete { background: #fce8e6; color: #c62828; }
.badge-patch { background: #f3e5f5; color: #6a1b9a; }
.badge-invariant { background: #e8eaf6; color: #283593; }
.badge-stateful { background: #fce4ec; color: #880e4f; }
.badge-roundtrip { background: #e0f2f1; color: #00695c; }
```

---

## Generation Rules

1. **Reuse EXACT CSS** from `context-html-template.md` + tab styles + method badge styles above
2. **Generate English only**: `design/design-report.html`
3. **Back link** to context dashboard (English) in nav
4. **Self-contained** — embedded CSS, Mermaid JS CDN only
5. **If a design/*.md file doesn't exist** — hide that tab (remove the tab button)
6. **Mermaid diagrams** from design files rendered inline in `<div class="mermaid">` blocks
7. **Translate all content to English** — even if source .md files are in another language
8. **COMPLETENESS IS MANDATORY** — every tab MUST render ALL content from its source .md file. Do NOT summarize, truncate, abbreviate, or skip any section, endpoint, component, entity, or field. The HTML report is a full rendering of the design, not a summary. If the source file has 10 endpoints, the HTML must show 10 endpoints. If it has 8 components, the HTML must show 8 components.

---

## Incremental Write Strategy (MANDATORY)

**CRITICAL**: HTML report files are large. Writing the entire file in a single tool call may cause truncation or generation failure. You MUST write HTML reports incrementally using `fs_write` + `fs_append`.

**Write sequence**:

| Step | Tool | Content |
|------|------|---------|
| 1 | `fs_write` | `<!DOCTYPE html>` through end of `</head>`, opening `<body>`, `<nav>`, `<div class="container">`, `<div class="page-header">`, tab navigation buttons |
| 2 | `fs_append` | `<div id="tab-overview">` — full overview tab content + closing `</div>` |
| 3 | `fs_append` | `<div id="tab-components">` — full components tab content + closing `</div>` |
| 4 | `fs_append` | `<div id="tab-api">` — full API spec tab content + closing `</div>` |
| 5 | `fs_append` | `<div id="tab-data">` — full data model tab content + closing `</div>` |
| 6 | `fs_append` | `<div id="tab-integration">` — full integration tab content + closing `</div>` |
| 7 | `fs_append` | `<div id="tab-implementation">` — full implementation tab content + closing `</div>` |
| 8 | `fs_append` | Additional tabs (correctness, nfr) if they exist + closing container, `<footer>`, `</body>`, `</html>` |

**Rules**:
1. Each `fs_append` call writes ONE complete tab (opening `<div>` to closing `</div>`)
2. Never write partial/unclosed HTML tags across calls — each call must produce valid HTML fragments
3. If a single tab is still too large (e.g., API tab with many endpoints), split it into sub-sections
4. The JS scripts (Mermaid init, tab switching) go in Step 1 inside `<head>`
5. This strategy applies to BOTH `design-report.html` and `context-report.html`
