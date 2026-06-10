# Context HTML Template

**Path**: `{SPECS_DIR}/{feature}/context/context-report.html`
**Language**: Generate all content in English only. Keep technical terms unchanged.

**When to generate**:
- Phase 1: After all artifacts are created (context.md, product.md, structure.md, api-inventory.md)
- Phase 4: Re-generate with updated design artifacts
- On-demand: When user requests `generate presentation`

**Output file**:
- `{SPECS_DIR}/{feature}/context/context-report.html` — single-page tabbed report combining all context sections

**CRITICAL**: Use the EXACT HTML structure below. Do NOT modify the layout, CSS, or tab navigation. Only replace `[CONTENT]` placeholders with actual data from the corresponding .md artifacts.

---

## CSS (embed in `<style>`)

```css
:root {
  --primary: #1a73e8;
  --primary-dark: #1557b0;
  --bg: #f8f9fa;
  --card-bg: #ffffff;
  --text: #202124;
  --text-secondary: #5f6368;
  --border: #dadce0;
  --success: #34a853;
  --warning: #fbbc04;
  --danger: #ea4335;
  --info: #4285f4;
  --critical: #d93025;
  --high: #e8710a;
  --medium: #f9ab00;
  --low: #1e8e3e;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.6;
}
.nav {
  background: var(--primary);
  padding: 0 2rem;
  display: flex;
  align-items: center;
  height: 56px;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
.nav-brand {
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
  text-decoration: none;
}
.container { max-width: 1200px; margin: 0 auto; padding: 2rem; }
.page-header {
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid var(--primary);
}
.page-header h1 { font-size: 1.75rem; color: var(--text); }
.page-header .subtitle { color: var(--text-secondary); margin-top: 0.25rem; }

/* Tab Navigation */
.tab-nav {
  display: flex;
  border-bottom: 2px solid var(--border);
  margin-bottom: 2rem;
  gap: 0;
  overflow-x: auto;
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.tab-nav::-webkit-scrollbar { display: none; }
.tab-nav button {
  padding: 0.75rem 1.25rem;
  border: none;
  background: none;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-secondary);
  border-bottom: 3px solid transparent;
  margin-bottom: -2px;
  transition: all 0.2s;
  white-space: nowrap;
}
.tab-nav button:hover {
  color: var(--primary);
  background: rgba(26,115,232,0.04);
}
.tab-nav button.active {
  color: var(--primary);
  border-bottom-color: var(--primary);
  font-weight: 600;
}
.tab-content { display: none; }
.tab-content.active { display: block; }

.card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
.card h2 {
  font-size: 1.15rem;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--border);
  color: var(--primary-dark);
}
.card h3 { font-size: 1rem; margin: 1rem 0 0.5rem; color: var(--text); }
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
  margin: 0.5rem 0;
}
th {
  background: var(--bg);
  padding: 0.6rem 0.75rem;
  text-align: left;
  font-weight: 600;
  border-bottom: 2px solid var(--border);
  color: var(--text-secondary);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.03em;
}
td {
  padding: 0.6rem 0.75rem;
  border-bottom: 1px solid var(--border);
  vertical-align: top;
}
tr:hover td { background: #f1f3f4; }
.badge {
  display: inline-block;
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}
.badge-critical { background: #fce8e6; color: var(--critical); }
.badge-high { background: #fef7e0; color: var(--high); }
.badge-medium { background: #fef7e0; color: var(--medium); }
.badge-low { background: #e6f4ea; color: var(--low); }
.badge-active { background: #e6f4ea; color: var(--success); }
.badge-deprecated { background: #fce8e6; color: var(--danger); }
.badge-planned { background: #e8f0fe; color: var(--info); }
.stat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}
.stat-card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.25rem;
  text-align: center;
}
.stat-card .value {
  font-size: 2rem;
  font-weight: 700;
  color: var(--primary);
}
.stat-card .label {
  font-size: 0.8rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}
.kv-list { list-style: none; }
.kv-list li {
  display: flex;
  padding: 0.4rem 0;
  border-bottom: 1px solid #f1f3f4;
}
.kv-list .key {
  font-weight: 600;
  min-width: 160px;
  color: var(--text-secondary);
  font-size: 0.875rem;
}
.kv-list .val { font-size: 0.875rem; }

/* PlantUML diagram styling */
.plantuml-container {
  background: #fdfdfe;
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 1.5rem;
  margin: 0.75rem 0;
  overflow-x: auto;
  text-align: center;
}
.plantuml-container img { max-width: 100%; height: auto; }
.plantuml-code {
  background: #f6f8fa;
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 1rem;
  margin: 0.75rem 0;
  overflow-x: auto;
  font-family: 'Cascadia Code', 'Fira Code', 'Consolas', monospace;
  font-size: 0.8rem;
  line-height: 1.5;
  color: #24292f;
  white-space: pre;
}
.diagram-label {
  font-size: 0.75rem;
  color: var(--text-secondary);
  margin-top: 0.5rem;
  text-align: center;
  font-style: italic;
}

.footer {
  text-align: center;
  padding: 2rem;
  color: var(--text-secondary);
  font-size: 0.8rem;
  border-top: 1px solid var(--border);
  margin-top: 2rem;
}
@media print {
  .nav { position: static; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  .tab-nav { display: none; }
  .tab-content { display: block !important; page-break-before: always; }
  .tab-content:first-of-type { page-break-before: avoid; }
  .container { max-width: 100%; padding: 1rem; }
  .card { break-inside: avoid; box-shadow: none; }
}
@media (max-width: 768px) {
  .nav { padding: 0 1rem; }
  .container { padding: 1rem; }
  .stat-grid { grid-template-columns: repeat(2, 1fr); }
  .tab-nav button { padding: 0.5rem 0.75rem; font-size: 0.75rem; }
}
```

---

## HTML Structure

Single-page tabbed layout. Replace `[FEATURE]` with feature name, `[DATE]` with generation date.

```html
<nav class="nav">
  <span class="nav-brand">[FEATURE] — Context Report</span>
</nav>
```

### Tab Navigation

```html
<div class="tab-nav">
  <button class="active" onclick="showTab('dashboard')">Dashboard</button>
  <button onclick="showTab('context')">Context</button>
  <button onclick="showTab('impact')">Impact</button>  <!-- only if impact-analysis.md exists -->
  <button onclick="showTab('product')">Product</button>
  <button onclick="showTab('structure')">Structure</button>
  <button onclick="showTab('api')">API</button>  <!-- brownfield only, omit for greenfield -->
</div>
```

### Tab Switching Script

```html
<script>
function showTab(id) {
  document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-nav button').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-' + id).classList.add('active');
  event.target.classList.add('active');
}
</script>
```

---

## Shared Footer HTML

```html
<footer class="footer">
  Generated by AI-DLC Workflow — [DATE] | Feature: [FEATURE]
</footer>
```

---

## Diagram Rendering

### Mermaid Diagrams (Architecture Diagrams)

Include Mermaid JS:

```html
<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:false, theme:'default', flowchart:{useMaxWidth:true}});</script>
```

Use `startOnLoad:false` since tabs hide content initially. Re-render when tab becomes visible:

```html
<script>
function showTab(id) {
  document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-nav button').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-' + id).classList.add('active');
  event.target.classList.add('active');
  // Re-render mermaid diagrams in newly visible tab
  mermaid.run({ querySelector: '#tab-' + id + ' .mermaid' });
  // Re-render PlantUML diagrams in newly visible tab
  renderPlantUMLInTab(id);
}
// Initial render for dashboard tab
document.addEventListener('DOMContentLoaded', function() {
  mermaid.run({ querySelector: '#tab-dashboard .mermaid' });
  renderPlantUMLInTab('dashboard');
});
</script>
```

Render Mermaid diagrams using `<div class="mermaid">` blocks (without ` ```mermaid ` fences).

### PlantUML Diagrams (Data Flow)

Use the **PlantUML online server** to render diagrams as SVG images client-side. PlantUML requires a specific encoding: UTF-8 → Deflate compress → custom base64.

**Required CDN**: Include pako (lightweight Deflate library) for compression:

```html
<script src="https://cdn.jsdelivr.net/npm/pako@2.1.0/dist/pako.min.js"></script>
```

Include this encoding + rendering script in `<head>` or before `</body>`:

```html
<script>
function encode6bit(b) {
  if (b < 10) return String.fromCharCode(48 + b);
  b -= 10;
  if (b < 26) return String.fromCharCode(65 + b);
  b -= 26;
  if (b < 26) return String.fromCharCode(97 + b);
  b -= 26;
  if (b === 0) return '-';
  if (b === 1) return '_';
  return '?';
}

function append3bytes(b1, b2, b3) {
  var c1 = b1 >> 2;
  var c2 = ((b1 & 0x3) << 4) | (b2 >> 4);
  var c3 = ((b2 & 0xF) << 2) | (b3 >> 6);
  var c4 = b3 & 0x3F;
  return encode6bit(c1 & 0x3F) + encode6bit(c2 & 0x3F) + encode6bit(c3 & 0x3F) + encode6bit(c4 & 0x3F);
}

function encode64(data) {
  var r = '';
  for (var i = 0; i < data.length; i += 3) {
    if (i + 2 === data.length) {
      r += append3bytes(data[i], data[i + 1], 0);
    } else if (i + 1 === data.length) {
      r += append3bytes(data[i], 0, 0);
    } else {
      r += append3bytes(data[i], data[i + 1], data[i + 2]);
    }
  }
  return r;
}

function compressPlantUML(text) {
  var utf8 = new TextEncoder().encode(text);
  var deflated = pako.deflateRaw(utf8, { level: 9 });
  return encode64(deflated);
}

function renderPlantUMLInTab(tabId) {
  var tab = document.getElementById('tab-' + tabId);
  if (!tab) return;
  var sources = tab.querySelectorAll('.plantuml-source');
  sources.forEach(function(sourceEl) {
    var containerId = sourceEl.getAttribute('data-target');
    var container = document.getElementById(containerId);
    if (!container || container.getAttribute('data-rendered')) return;
    var src = sourceEl.textContent.trim();
    var encoded = compressPlantUML(src);
    var img = document.createElement('img');
    img.src = 'https://www.plantuml.com/plantuml/svg/' + encoded;
    img.alt = 'PlantUML Diagram';
    img.style.maxWidth = '100%';
    img.onerror = function() {
      container.innerHTML = '<p>Could not load diagram. See source code below.</p>';
    };
    container.innerHTML = '';
    container.appendChild(img);
    container.setAttribute('data-rendered', 'true');
  });
}
</script>
```

Integrate `renderPlantUMLInTab()` into the tab switching and DOMContentLoaded:

```html
<script>
function showTab(id) {
  document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-nav button').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-' + id).classList.add('active');
  event.target.classList.add('active');
  mermaid.run({ querySelector: '#tab-' + id + ' .mermaid' });
  renderPlantUMLInTab(id);
}
document.addEventListener('DOMContentLoaded', function() {
  mermaid.run({ querySelector: '#tab-dashboard .mermaid' });
  renderPlantUMLInTab('dashboard');
  renderPlantUMLInTab('context');
});
</script>
```

**For each PlantUML diagram in context.md**, generate this HTML pattern:

```html
<div class="card">
  <h3>Data Flow — Current</h3>
  <div class="plantuml-container" id="plantuml-current">
    <p>Loading diagram...</p>
  </div>
  <details>
    <summary>View PlantUML Source</summary>
    <pre class="plantuml-code plantuml-source" data-target="plantuml-current">{raw PlantUML source including @startuml and @enduml}</pre>
  </details>
</div>
```

**Rules for PlantUML rendering**:
1. Each PlantUML block gets a unique `id` on the container (e.g., `plantuml-current`, `plantuml-target`, `plantuml-dataflow`)
2. The `<pre>` element has class `plantuml-source` and `data-target` pointing to the container `id`
3. The `renderPlantUMLInTab()` function is called on tab switch and on DOMContentLoaded for the dashboard tab
4. Always include the raw source in a `<details>` block as fallback
5. **NEVER skip PlantUML sections** — they MUST always appear in the generated HTML for brownfield projects
6. If context.md contains multiple PlantUML blocks (e.g., Current flow + Target flow), render ALL of them with unique IDs

---

## Tab Content Templates

Each tab is a `<div id="tab-{name}" class="tab-content">` containing cards.

### Tab: Dashboard (`tab-dashboard`)

Set `class="tab-content active"` (visible by default). Show:

- Stat cards grid (Project type, Tech stack, Total endpoints, New endpoints, Complexity)
- Architecture diagram preview — render from `architecture-diagrams.md`:
  - Brownfield: Show the **To-Be Architecture** Mermaid diagram. If To-Be does not exist yet, show As-Is.
  - Greenfield: Show the High-Level Architecture Mermaid diagram.
  - **CRITICAL**: The diagram content MUST be identical to what the Context tab renders. Both tabs read from the same `architecture-diagrams.md` file.
- Key features list (from product)

### Tab: Context (`tab-context`)

Render context.md content into cards:

- Architecture Diagram cards (render Mermaid from `architecture-diagrams.md`)
  - Brownfield: As-Is Architecture card + To-Be Architecture card
  - Greenfield: High-Level Architecture card
- Summary card (key-value list: Type, Stack, Architecture, Feature, Impact, Complexity, Recommendations)
- Technology Stack card (key-value list: Languages, Frameworks, Build System, Testing, Infrastructure)
- Patterns & Conventions card (brownfield only)
- Codebase Analysis card (brownfield only — sub-sections):
  - Entry Points (table)
  - Module Dependencies (`<pre>` code block)
  - **Data Flow / Feature Flow** — **MANDATORY for brownfield**. Scan context.md for ALL `@startuml ... @enduml` PlantUML blocks and render EACH one as a separate card using the `plantuml-container` + `plantuml-source` pattern from the Diagram Rendering section above. This includes:
    - System-level data flow diagrams (e.g., "Data Flow")
    - Feature-specific flows (e.g., "Current Flow", "Target Flow", "Current Mobile Lookup", "Target Mobile Lookup")
    - Any other PlantUML sequence/activity diagrams in context.md
    - Each PlantUML block gets its own card with a unique `id` on the container (e.g., `plantuml-dataflow`, `plantuml-current`, `plantuml-target`)
    - **Do NOT skip any PlantUML block. Do NOT render them as plain `<pre>` text only — use the server-rendered image approach with source fallback.**
- Feature Impact card (table: Area, Impact, Reason)
- Recommendations card (key-value list)

### Tab: Impact (`tab-impact`)

**Conditional**: Include this tab ONLY if `{SPECS_DIR}/{feature}/impact-analysis.md` exists. If the file does not exist, omit the Impact tab button from tab navigation entirely.

**⚠️ MANDATORY — READ FILE IN FULL BEFORE RENDERING**:
1. You MUST read `impact-analysis.md` with `skipPruning=true` (or equivalent full-read mode) — do NOT read only a summary or partial content
2. The Impact tab is a COMPLETE 1:1 mirror of `impact-analysis.md` rendered as HTML cards
3. Every table row in the .md → becomes a `<tr>` in the HTML. No rows skipped.
4. Every list item in the .md → becomes a `<li>` in the HTML. No items skipped.
5. Every section in the .md → becomes a card in the HTML. No sections skipped.
6. Do NOT summarize, paraphrase, abbreviate, or show "overview" — render the RAW DATA as-is
7. If `impact-analysis.md` has 15 threat rows, the HTML must have 15 `<tr>` rows
8. If you find yourself writing "key findings" or "highlights" instead of full tables — STOP and re-read the file

Render impact-analysis.md content into cards (ALL content, every row, every item):

- Summary stat cards grid (Overall Risk, Affected Modules, Affected Endpoints, Security Findings, Breaking Changes, Blast Radius)
  - Use badge classes for risk levels: `.badge-critical`, `.badge-high`, `.badge-medium`, `.badge-low`
- Module Impact card:
  - Sub-section: Directly Affected Modules (table: Module, Impact Type, Severity, Description)
  - Sub-section: Indirectly Affected Modules (table: Module, Dependency Path, Impact, Description)
  - Use severity badges in the Severity column
- API Impact card:
  - Sub-section: Existing Endpoints Affected (table: Endpoint, Method, Change Type, Description)
  - Sub-section: New Endpoints Required (table: Endpoint, Method, Purpose)
- Data Model Impact card:
  - Sub-section: Schema Changes (table: Entity/Table, Change Type, Details, Migration Required)
  - Sub-section: Data Migration Considerations (bullet list)
- Integration Impact card:
  - Sub-section: Existing Integrations Affected (table: Integration, Impact, Description)
  - Sub-section: New Integrations Required (table: Integration, Purpose, Complexity)
- Security Vulnerability Analysis card:
  - Sub-section: Threat Assessment (table: ID, Threat, Category, Severity, Affected Component, Description)
    - Use severity badges for the Severity column
  - Sub-section: OWASP Relevance (table: Category, Risk, Mitigation Needed)
    - Show only categories relevant to the feature (not all 10)
  - Sub-section: Recommended Security Controls (table: Control, Priority, Description)
    - Use badge classes for Priority column
- Breaking Changes & Backward Compatibility card:
  - Sub-section: Breaking Changes (table: Change, Affected Consumers, Mitigation Strategy)
  - Sub-section: Backward Compatibility Plan (bullet list)
- Risk Matrix card (table: Risk, Probability, Impact, Mitigation)
  - Use badge classes for Probability and Impact columns
- Recommendations for Requirements Phase card:
  - Sub-section: Must Address (numbered list)
  - Sub-section: Should Consider (numbered list)
  - Sub-section: Nice to Have (numbered list)
  - Sub-section: Suggested Acceptance Criteria Additions (bullet list)

### Tab: Product (`tab-product`)

Render product.md content:

- Summary card (key-value list: Product, Users, Type)
- Overview card (prose paragraph)
- Problem Statement card (prose paragraph)
- Target Users card (bullet list)
- Key Features card (bullet list)
- Domain Language card (table: Term, Definition, Example)
- Success Criteria card (bullet list)
- Constraints & Assumptions card (two sub-sections)
- Existing User Journeys card (brownfield only)
- Project Type card (key-value list)

### Tab: Structure (`tab-structure`)

Render structure.md content:

- Summary card (key-value list: Repo, Source, Entry)
- Key Directories card (table)
- Entry Points card (table)
- Module Dependencies card (brownfield only — `<pre>` code block)
- Data Flow card (brownfield only — render as `<pre>` code block)
- Test Organization card (brownfield only — key-value list)
- Build & Deploy Artifacts card (brownfield only — key-value list)

### Tab: API (`tab-api`)

Brownfield only — omit this tab entirely for greenfield projects.

Render api-inventory.md content:

- Summary stat cards (Total / Internal / External / Planned counts)
- Service Group cards (each group as a card with endpoint table)
- Integration Map card (table)
- Authentication & Headers card (table)

---

## Generation Rules

1. **ALWAYS use the exact CSS above** — do not modify colors, spacing, or layout
2. **Single file output** — generate ONE `context-report.html` file, not multiple files
3. **Embed CSS in the HTML file** — no external CSS files (for portability)
4. **Use semantic HTML** — tables for tabular data, lists for key-value pairs
5. **Use badge classes** for severity/status: `.badge-critical`, `.badge-high`, `.badge-medium`, `.badge-low`, `.badge-active`, `.badge-deprecated`, `.badge-planned`
6. **The HTML file must be self-contained** — openable directly in browser without server (except PlantUML server for diagram rendering)
7. **Include Mermaid JS** with `startOnLoad:false` and manual `mermaid.run()` in tab switching
8. **Render Mermaid diagrams** using `<div class="mermaid">` blocks (without ` ```mermaid ` fences)
9. **Include print styles** — all tabs visible when printing
10. **If a source .md file doesn't exist** — skip that tab, remove its button from tab navigation. This applies to:
    - **API tab**: omit if `api-inventory.md` does not exist (greenfield)
    - **Impact tab**: omit if `impact-analysis.md` does not exist (no requirement input / analysis-only mode)
11. **PlantUML diagrams are MANDATORY** — when context.md contains PlantUML blocks (`@startuml ... @enduml`), they MUST be rendered in the HTML using the `plantuml-container` + `plantuml-source` + `renderPlantUMLInTab()` pattern described above. Do NOT skip them or replace with `<pre>` only.
12. **Architecture diagram consistency** — Dashboard tab and Context tab MUST render the same diagram content from the same `architecture-diagrams.md` source
13. **Include `encodePlantUML` and `renderPlantUMLInTab` scripts** — these are required for PlantUML rendering. Include them once in the HTML, before the tab switching script.

---

## Incremental Write Strategy (MANDATORY)

**CRITICAL**: HTML report files are large. Writing the entire file in a single tool call may cause truncation or generation failure. You MUST write HTML reports incrementally using `fs_write` + `fs_append`.

**Write sequence**:

| Step | Tool | Content |
|------|------|---------|
| 1 | `fs_write` | `<!DOCTYPE html>` through end of `</head>`, opening `<body>`, `<nav>`, `<div class="container">`, `<div class="page-header">`, tab navigation buttons |
| 2 | `fs_append` | `<div id="tab-dashboard">` — full dashboard tab content + closing `</div>` |
| 3 | `fs_append` | `<div id="tab-context">` — full context tab content + closing `</div>` |
| 4 | `fs_append` | `<div id="tab-impact">` — **FULL content** from impact-analysis.md, every row every item (skip if no impact-analysis.md) |
| 5 | `fs_append` | `<div id="tab-product">` — full product tab content + closing `</div>` |
| 6 | `fs_append` | `<div id="tab-structure">` — full structure tab content + closing `</div>` |
| 7 | `fs_append` | `<div id="tab-api">` — full API tab content + closing `</div>` (skip if greenfield) |
| 8 | `fs_append` | Closing `</div>` (container), `<footer>`, `</body>`, `</html>` |

**Rules**:
1. Each `fs_append` call writes ONE complete tab (opening `<div>` to closing `</div>`)
2. Never write partial/unclosed HTML tags across calls — each call must produce valid HTML fragments
3. If a single tab is still too large (e.g., context tab with many PlantUML diagrams), split it into sub-sections: cards 1-3 in one append, cards 4-6 in another
4. The JS scripts (Mermaid init, PlantUML encoder, tab switching) go in Step 1 inside `<head>` or at the end of Step 1 before tab content begins
5. This strategy applies to BOTH `context-report.html` and `design-report.html`
