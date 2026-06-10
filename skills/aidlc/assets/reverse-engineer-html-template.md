# Reverse Engineer HTML Template

**Path**: `.aidlc/reverse-engineer/`
**Output file**: `.aidlc/reverse-engineer/reverse-engineer.html`
**Language**: Generate all content in English only. Keep technical terms unchanged.

**When to generate**:
- After reverse-engineer phase completes (all artifacts created)
- On-demand: When user requests `generate reverse-engineer presentation`

**Source files** (in `.aidlc/reverse-engineer/`):
- `overview.md` — System overview, stack, architecture, entry points
- `modules.md` — Module inventory, dependency graph, module details
- `data-model.md` — Redux/DB entities, API response shapes, state diagrams
- `api-surface.md` — Endpoints, auth patterns, HTTP client architecture
- `business-rules.md` — Business rules by domain, state machines
- `conventions.md` — Naming, error handling, auth, logging, testing patterns
- `features.md` — Feature inventory with status and implementation paths
- `integrations.md` — External service integrations, environment variables
- `debt.md` — Technical debt, complexity hotspots, coverage gaps, dependency issues

**Output**: A single self-contained HTML file:
- `.aidlc/reverse-engineer/reverse-engineer.html`

All sections are rendered inside this single file. Navigation uses anchor links (`#section-id`) to jump between sections. Each section is conditionally included only if its corresponding source `.md` file exists.

**CRITICAL**: Use the EXACT HTML structure below. Do NOT modify the layout, CSS, or navigation. Only replace `[CONTENT]` placeholders with actual data from the corresponding .md artifacts.

**`[PROJECT_NAME]` Resolution Rule**:
- Extract the project name from the **Summary** section in `overview.md` — use the human-readable product/system name described there (e.g., "Order Portal", "Payment Gateway", "Admin Dashboard").
- Do **NOT** use the `name` field from `package.json` (e.g., "myapp", "my-project") — these are often generic technical slugs, not meaningful display names.
- Do **NOT** concatenate or combine multiple names (e.g., "myapp — Order Portal"). Use a single, clean project name.
- If `overview.md` does not contain a clear product name, fall back to `package.json` `description` field. Use `package.json` `name` only as a last resort.

---

## Conditional Section Rules

Before generating each section, check if the corresponding source `.md` file exists in `.aidlc/reverse-engineer/`:

```
IF overview.md EXISTS       → include #overview section
IF modules.md EXISTS        → include #modules section
IF data-model.md EXISTS     → include #data-model section
IF api-surface.md EXISTS    → include #api-surface section
IF business-rules.md EXISTS → include #business-rules section
IF conventions.md EXISTS    → include #conventions section
IF features.md EXISTS       → include #features section
IF integrations.md EXISTS   → include #integrations section
IF debt.md EXISTS           → include #debt section

#dashboard section          → ALWAYS include (but only show stat cards for sections that exist)
```

Navigation links must only include anchors for sections whose source .md file exists. Remove nav links for missing sections.

---

## HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Reverse Engineer — [PROJECT_NAME]</title>
  <style>
    /* === Shared CSS (see below) === */
  </style>
</head>
<body>

  <!-- Navigation -->
  <!-- Dashboard Section (#dashboard) — ALWAYS -->
  <!-- Overview Section (#overview) — if overview.md exists -->
  <!-- Modules Section (#modules) — if modules.md exists -->
  <!-- Data Model Section (#data-model) — if data-model.md exists -->
  <!-- API Surface Section (#api-surface) — if api-surface.md exists -->
  <!-- Business Rules Section (#business-rules) — if business-rules.md exists -->
  <!-- Conventions Section (#conventions) — if conventions.md exists -->
  <!-- Features Section (#features) — if features.md exists -->
  <!-- Integrations Section (#integrations) — if integrations.md exists -->
  <!-- Debt Section (#debt) — if debt.md exists -->
  <!-- Footer -->

  <!-- Mermaid JS -->
  <script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
  <script>mermaid.initialize({startOnLoad:true, theme:'default', flowchart:{useMaxWidth:true}});</script>

</body>
</html>
```

---

## Shared CSS (embed inside `<style>` in the `<head>`)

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
  margin-right: 2rem;
  text-decoration: none;
}
.nav-links { display: flex; gap: 0; height: 100%; }
.nav-links a {
  color: rgba(255,255,255,0.85);
  text-decoration: none;
  padding: 0 1rem;
  display: flex;
  align-items: center;
  height: 100%;
  font-size: 0.875rem;
  border-bottom: 3px solid transparent;
  transition: all 0.2s;
}
.nav-links a:hover { background: rgba(255,255,255,0.1); color: white; }
.nav-links a.active {
  color: white;
  border-bottom-color: white;
  background: rgba(255,255,255,0.1);
}
.container { max-width: 1200px; margin: 0 auto; padding: 2rem; }
.section { padding-top: 1rem; margin-bottom: 3rem; }
.section-divider {
  border: none;
  border-top: 2px solid var(--primary);
  margin: 3rem 0 1rem;
}
.page-header {
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid var(--primary);
}
.page-header h1 { font-size: 1.75rem; color: var(--text); }
.page-header .subtitle { color: var(--text-secondary); margin-top: 0.25rem; }
.page-header .meta {
  display: flex;
  gap: 1.5rem;
  margin-top: 0.5rem;
  font-size: 0.8rem;
  color: var(--text-secondary);
}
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
.badge-complete { background: #e6f4ea; color: var(--success); }
.badge-partial { background: #fef7e0; color: var(--warning); }
.badge-stubbed { background: #fce8e6; color: var(--danger); }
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
pre.code-block {
  background: #263238;
  color: #eeffff;
  padding: 1rem;
  border-radius: 6px;
  overflow-x: auto;
  font-size: 0.8rem;
  line-height: 1.5;
  margin: 0.5rem 0;
}
.rule-domain {
  background: var(--primary);
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 600;
  display: inline-block;
  margin-bottom: 0.5rem;
}
.footer {
  text-align: center;
  padding: 2rem;
  color: var(--text-secondary);
  font-size: 0.8rem;
  border-top: 1px solid var(--border);
  margin-top: 2rem;
}

/* Active nav highlight on scroll */
.nav-links a.active {
  color: white;
  border-bottom-color: white;
  background: rgba(255,255,255,0.1);
}
@media print {
  .nav { position: static; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  .container { max-width: 100%; padding: 1rem; }
  .card { break-inside: avoid; box-shadow: none; }
  .section { page-break-before: always; }
  .section:first-of-type { page-break-before: avoid; }
}
@media (max-width: 768px) {
  .nav { padding: 0 1rem; flex-wrap: wrap; height: auto; }
  .nav-brand { padding: 0.5rem 0; }
  .nav-links { overflow-x: auto; }
  .nav-links a { padding: 0 0.5rem; font-size: 0.75rem; white-space: nowrap; }
  .container { padding: 1rem; }
  .stat-grid { grid-template-columns: repeat(2, 1fr); }
}
```

---

## Navigation HTML

Build navigation dynamically based on which source .md files exist. Only include anchor links for sections that have a corresponding source file. All links are `#anchor` links within the same page.

```html
<nav class="nav">
  <a href="#dashboard" class="nav-brand">Reverse Engineer — [PROJECT_NAME]</a>
  <div class="nav-links">
    <a href="#dashboard">Dashboard</a>
    <!-- ONLY include if overview.md exists -->
    <a href="#overview">Overview</a>
    <!-- ONLY include if modules.md exists -->
    <a href="#modules">Modules</a>
    <!-- ONLY include if data-model.md exists -->
    <a href="#data-model">Data Model</a>
    <!-- ONLY include if api-surface.md exists -->
    <a href="#api-surface">API</a>
    <!-- ONLY include if business-rules.md exists -->
    <a href="#business-rules">Rules</a>
    <!-- ONLY include if conventions.md exists -->
    <a href="#conventions">Conventions</a>
    <!-- ONLY include if features.md exists -->
    <a href="#features">Features</a>
    <!-- ONLY include if integrations.md exists -->
    <a href="#integrations">Integrations</a>
    <!-- ONLY include if debt.md exists -->
    <a href="#debt">Debt</a>
  </div>
</nav>
```

---

## Active Nav Highlight Script

Include this script before `</body>` to highlight the active nav link on scroll:

```html
<script>
(function() {
  const sections = document.querySelectorAll('.section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  function onScroll() {
    let current = '';
    sections.forEach(function(section) {
      const top = section.offsetTop - 80;
      if (window.scrollY >= top) current = section.getAttribute('id');
    });
    navLinks.forEach(function(link) {
      link.classList.remove('active');
      if (link.getAttribute('href') === '#' + current) link.classList.add('active');
    });
  }
  window.addEventListener('scroll', onScroll);
  onScroll();
})();
</script>
```

---

## Footer HTML

```html
<footer class="footer">
  Generated by AI-DLC Reverse Engineer — [DATE] | Project: [PROJECT_NAME]
</footer>
```

---

## Mermaid JS Include

Include once before `</body>`:

```html
<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true, theme:'default', flowchart:{useMaxWidth:true}});</script>
```

Render Mermaid diagrams using `<div class="mermaid">` blocks. Convert ASCII art diagrams from source .md files into proper Mermaid syntax where possible. If the diagram is pure ASCII art that cannot be converted to Mermaid, render it inside `<pre class="code-block">` instead.

---

## Section Templates

Each section is wrapped in `<section id="..." class="section">` with a `<hr class="section-divider">` before it (except the first section).

### #dashboard (Dashboard)

**ALWAYS include.** Summary section with stat cards and quick overview.

```html
<section id="dashboard" class="section">
  <div class="container">
    <!-- page-header with project name and summary -->
    <!-- stat-grid with counts (only for existing source files) -->
    <!-- Technology Stack card -->
    <!-- Architecture Diagram -->
    <!-- Feature Status Summary card -->
    <!-- Debt Severity Summary card -->
  </div>
</section>
```

Show:
- Project name and summary (from overview.md Summary section)
- Architecture pattern (from overview.md)
- Stat cards grid:
  - Modules count (from modules.md) — only if modules.md exists
  - Features count (from features.md) — only if features.md exists
  - API Endpoints count (from api-surface.md) — only if api-surface.md exists
  - Business Rules count (from business-rules.md) — only if business-rules.md exists
  - Integrations count (from integrations.md) — only if integrations.md exists
  - Debt Items count (from debt.md) — only if debt.md exists
- Technology Stack card (from overview.md Stack table — as key-value list)
- Architecture Diagram (from overview.md — MUST convert ASCII art to Mermaid `<div class="mermaid">` diagram; do NOT render as `<pre class="code-block">`). Use simple node labels like `A["Layer Name"]` — do NOT put long descriptions, `<br/>`, or `<small>` tags inside node labels.
- Feature Status Summary card (from features.md — as table: Feature, Status with badge)
- Debt Severity Summary card (from debt.md — stat cards: High/Medium/Low counts)

---

### #overview

**Include only if `overview.md` exists.**

```html
<hr class="section-divider">
<section id="overview" class="section">
  <div class="container">
    <!-- page-header: System Overview -->
    <!-- cards -->
  </div>
</section>
```

Render overview.md content into cards:
- Summary card (prose paragraph from Summary section)
- Technology Stack card (as table: Layer, Technology)
- Architecture Pattern card (pattern name + diagram — MUST convert ASCII art to Mermaid `<div class="mermaid">` diagram; do NOT render as `<pre class="code-block">`). Use simple node labels like `A["Layer Name"]` — do NOT put long descriptions, `<br/>`, or `<small>` tags inside node labels.
- Entry Points card (as table: Entry Point, Type, File, Description)
- Project Statistics card (as table: Metric, Value)

---

### #modules

**Include only if `modules.md` exists.**

```html
<hr class="section-divider">
<section id="modules" class="section">
  <div class="container">
    <!-- page-header: Module Inventory -->
    <!-- cards -->
  </div>
</section>
```

Render modules.md content into cards:
- Summary card (prose paragraph)
- Module Inventory card (as table: Module, Purpose, Files, Test Coverage, Dependencies)
- Dependency Graph card (render as Mermaid or `<pre class="code-block">`)
- Circular Dependencies card (note if none detected)
- Module Detail cards (one card per module with):
  - Path
  - Exports (as bullet list)
  - Imports (as bullet list)
  - Responsibilities (as bullet list)

---

### #data-model

**Include only if `data-model.md` exists.**

```html
<hr class="section-divider">
<section id="data-model" class="section">
  <div class="container">
    <!-- page-header: Data Model -->
    <!-- cards -->
  </div>
</section>
```

Render data-model.md content into cards:
- Summary card (prose paragraph)
- State Tree card (MUST convert ASCII tree to Mermaid `<div class="mermaid">` diagram using graph TD syntax; do NOT render as `<pre class="code-block">`). Use simple node labels like `A["sliceName"]` — do NOT put long descriptions, `<br/>`, or `<small>` tags inside node labels.
- Entities Overview card (as table: Entity, Source, Fields, Relationships)
- Entity Detail cards (one card per entity with):
  - Fields table (Field, Type, Default, Description)
  - Action Types table (Action Type, Payload, Effect)
- Additional entities/reducers appended after the original analysis: Render these as separate Entity Detail cards (same format as above) BEFORE the API Response section.
- API Response Data Shapes cards (one card per response shape with):
  - Source and Used By info
  - Response structure as `<pre class="code-block">` or table
- API Response Envelope Patterns card (one sub-section per pattern with description and example as `<pre class="code-block">`)
- State Diagram card (MUST convert to Mermaid `<div class="mermaid">` using graph TD syntax showing Store → slices → fields; do NOT use stateDiagram-v2 or `<pre class="code-block">`). Use simple node labels — do NOT put `<br/>` or `<small>` tags inside node labels.

---

### #api-surface

**Include only if `api-surface.md` exists.**

```html
<hr class="section-divider">
<section id="api-surface" class="section">
  <div class="container">
    <!-- page-header: API Surface -->
    <!-- cards -->
  </div>
</section>
```

Render api-surface.md content into cards:
- Summary card (prose paragraph)
- Stat cards grid (Total Endpoints, Service Groups, Native Bridge Endpoints)
- HTTP Client Architecture card:
  - Request Flow (as `<pre class="code-block">` or Mermaid)
  - Mock Data Routing (prose)
  - Error Handling (prose)
  - 302 Detection (prose)
- Endpoint Group cards (one card per service group with endpoint table: Method, Path, Fetch Function, Auth, Description)
- HybridModule Native Bridge card (as table: Path, Fetch Function, Description + call pattern as `<pre class="code-block">`)
- Auth Patterns card (as table: Pattern, Type, Applied To, Implementation)
- Logout Flow card (prose with steps)
- Base URL Configuration card (as table: Type, Env Variable, Dev Value, Prod Value)
- Mock Data File Mapping card (as table: Fetch Function, Mock File, Category)

---

### #business-rules

**Include only if `business-rules.md` exists.**

```html
<hr class="section-divider">
<section id="business-rules" class="section">
  <div class="container">
    <!-- page-header: Business Rules -->
    <!-- cards -->
  </div>
</section>
```

Render business-rules.md content into cards:
- Summary card (prose paragraph with total rule count and domain count)
- Stat cards grid (rules count per domain)
- Rules by Domain cards (one card per domain with):
  - Domain name as `.rule-domain` badge
  - Rules table (Rule, Type, Description, Location, Trigger)
- State Machine cards (one card per state machine with):
  - Entity and Location info
  - States & Transitions table (From, Event, To, Guard)
  - State diagram rendered as Mermaid or `<pre class="code-block">`

---

### #conventions

**Include only if `conventions.md` exists.**

```html
<hr class="section-divider">
<section id="conventions" class="section">
  <div class="container">
    <!-- page-header: Conventions -->
    <!-- cards -->
  </div>
</section>
```

Render conventions.md content into cards:
- Summary card (prose paragraph)
- Naming Conventions card (as table: Element, Convention, Example, Consistency)
- Notable Naming Deviations card (as bullet list)
- Error Handling card (prose with code example as `<pre class="code-block">`)
- Auth Pattern card (prose with key-value list)
- Logging Pattern card (prose with interface description as bullet list)
- Testing Pattern card (prose with code example as `<pre class="code-block">`)
- Code Organization card (directory tree as `<pre class="code-block">`)
- State Management Pattern card (prose with key-value list)
- Dependency Patterns card (as table: Category, Library, Version, Usage)
- Formatting Configuration card (JSON config as `<pre class="code-block">`)
- Import Patterns card (as bullet list)
- Platform Detection card (prose)
- Known Issues card (as numbered list)

---

### #features

**Include only if `features.md` exists.**

```html
<hr class="section-divider">
<section id="features" class="section">
  <div class="container">
    <!-- page-header: Features -->
    <!-- cards -->
  </div>
</section>
```

Render features.md content into cards:
- Summary card (prose paragraph)
- Stat cards grid (Complete/Partial/Stubbed counts)
- Feature Inventory card (as table: Feature, Status with badge, Modules, Routes, Entities)
- Feature Detail cards (one card per feature with):
  - Status badge (`.badge-complete`, `.badge-partial`, `.badge-stubbed`)
  - Description (prose)
  - User-Facing Capabilities (as bullet list)
  - Implementing Code Paths (as table: Component, File, Function/Class)
  - Gaps (as bullet list, if any — only for partial/stubbed features)

---

### #integrations

**Include only if `integrations.md` exists.**

```html
<hr class="section-divider">
<section id="integrations" class="section">
  <div class="container">
    <!-- page-header: Integrations -->
    <!-- cards -->
  </div>
</section>
```

Render integrations.md content into cards:
- Summary card (prose paragraph)
- Stat cards grid (Total Integrations, Outbound, Bidirectional)
- Integrations Overview card (as table: Service, Protocol, Direction, Data Flow, Error Handling)
- Integration Detail cards (one card per integration with):
  - Protocol, Direction, Config info (as key-value list)
  - Endpoints Called (as table: Method, URL/Topic, Purpose)
  - Retry & Fallback (as key-value list)
  - Environment Variables (as table: Variable, Purpose, Required)
- Additional integrations appended after the original analysis: Render these as separate Integration Detail cards (same format as above) BEFORE the Environment Variable Summary.
- Authentication Integration card:
  - SSO via Hidden Iframe (prose)
  - Cookie-Based Session (prose)
  - Correlation ID (prose)
- Environment Variable Summary card (as table: Variable, Development, Staging, Production)

---

### #debt

**Include only if `debt.md` exists.**

```html
<hr class="section-divider">
<section id="debt" class="section">
  <div class="container">
    <!-- page-header: Technical Debt -->
    <!-- cards -->
  </div>
</section>
```

Render debt.md content into cards:
- Summary card (prose paragraph)
- Severity stat cards grid (High/Medium/Low counts)
- Debt Inventory card (as table: #, Item, Type, Severity with badge, Location, Description)
- Complexity Hotspots card (as table: File, Function, Cyclomatic Complexity, Lines, Issue)
- Coverage Gaps card (as table: Area, Type, Impact with badge, Description)
- Dependency Issues card (as table: Dependency, Issue, Current, Latest, Risk with badge)

---

## Generation Rules

1. **Single file output** — generate everything into one file: `reverse-engineer.html`
2. **ALWAYS use the exact CSS above** — do not modify colors, spacing, or layout
3. **Conditional sections** — only include sections whose source .md file exists
4. **Conditional navigation** — only include nav anchor links for sections that exist
5. **Embed CSS in the file** — no external CSS files (for portability)
6. **Use semantic HTML** — tables for tabular data, lists for key-value pairs
7. **Use badge classes** for severity/status:
   - Severity: `.badge-critical`, `.badge-high`, `.badge-medium`, `.badge-low`
   - Feature status: `.badge-complete`, `.badge-partial`, `.badge-stubbed`
   - General: `.badge-active`, `.badge-deprecated`, `.badge-planned`
8. **The HTML file must be self-contained** — openable directly in browser without server
9. **Include Mermaid JS** once before `</body>`
10. Render Mermaid diagrams using `<div class="mermaid">` blocks (without ` ```mermaid ` fences)
11. Convert ASCII art from source .md to Mermaid syntax. For Architecture Pattern, State Tree, and State Diagram sections this is MANDATORY — always use `<div class="mermaid">`. For other diagrams, use `<pre class="code-block">` only if the ASCII art truly cannot be represented in Mermaid.
12. **Include print styles** — pages should print cleanly with page breaks between sections
13. **Include scroll-spy script** — highlight active nav link based on scroll position
14. **Use `<hr class="section-divider">`** between sections (except before the first section)
15. **Each section uses `<section id="..." class="section">`** for proper anchor navigation

---

## Incremental Write Strategy (MANDATORY)

**CRITICAL**: The reverse-engineer HTML report is very large (10 sections with full codebase analysis). Writing the entire file in a single tool call may cause truncation or generation failure. You MUST write the HTML report incrementally using `fs_write` + `fs_append`.

**Write sequence**:

| Step | Tool | Content |
|------|------|---------|
| 1 | `fs_write` | `<!DOCTYPE html>` through end of `</head>`, opening `<body>`, sidebar nav, `<main>` opening |
| 2 | `fs_append` | `<section id="dashboard">` — full dashboard section + closing `</section>` |
| 3 | `fs_append` | `<section id="overview">` — full overview section + closing `</section>` |
| 4 | `fs_append` | `<section id="modules">` — full modules section + closing `</section>` |
| 5 | `fs_append` | `<section id="data-model">` — full data model section + closing `</section>` |
| 6 | `fs_append` | `<section id="api-surface">` — full API surface section + closing `</section>` |
| 7 | `fs_append` | `<section id="business-rules">` — full business rules section + closing `</section>` |
| 8 | `fs_append` | `<section id="conventions">` — full conventions section + closing `</section>` |
| 9 | `fs_append` | `<section id="features">` — full features section + closing `</section>` |
| 10 | `fs_append` | `<section id="integrations">` — full integrations section + closing `</section>` |
| 11 | `fs_append` | `<section id="debt">` — full technical debt section + closing `</section>` |
| 12 | `fs_append` | Closing `</main>`, Mermaid JS script, scroll-spy script, `</body>`, `</html>` |

**Rules**:
1. Each `fs_append` call writes ONE complete section (`<hr>` + `<section>` to closing `</section>`)
2. Never write partial/unclosed HTML tags across calls — each call must produce valid HTML fragments
3. If a single section is very large (e.g., api-surface with many endpoints, or modules with many modules), split it into sub-parts: first half of tables in one append, second half in another
4. Only include sections whose source `.md` file exists (skip the step entirely if the file is missing)
5. The Mermaid JS CDN script and scroll-spy script go in the final step (Step 12)
6. This strategy prevents truncation and allows resuming if generation is interrupted
