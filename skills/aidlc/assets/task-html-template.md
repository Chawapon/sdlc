# Task HTML Template

**Path**: `{SPECS_DIR}/{feature}/task/task-report.html`
**Language**: Generate in English only.
**When to generate**: After Phase 5 tasks-generation is complete and approved.

**Output files**:
- `{SPECS_DIR}/{feature}/task/task-report.html` — English only

**CRITICAL**: Use the EXACT same CSS from `context-html-template.md`. Single-page report with multiple sections.

---

## HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[FEATURE] — Task Report</title>
  <style>
    /* === REUSE EXACT CSS from context-html-template.md === */

    /* === ADDITIONAL: Task-specific styles === */
    .task-phase {
      margin-bottom: 2rem;
    }
    .task-phase h3 {
      font-size: 1.1rem;
      color: var(--primary-dark);
      margin-bottom: 0.75rem;
      padding: 0.5rem 0.75rem;
      background: var(--bg);
      border-left: 4px solid var(--primary);
      border-radius: 0 4px 4px 0;
    }
    .task-item {
      padding: 0.75rem 1rem;
      margin: 0.5rem 0;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: var(--card-bg);
    }
    .task-item:hover { box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
    .task-id {
      font-weight: 700;
      color: var(--primary);
      margin-right: 0.5rem;
      font-size: 0.85rem;
    }
    .task-title { font-weight: 600; font-size: 0.95rem; }
    .task-meta {
      display: flex;
      gap: 1rem;
      margin-top: 0.4rem;
      font-size: 0.8rem;
      color: var(--text-secondary);
    }
    .task-details {
      margin-top: 0.5rem;
      padding-left: 1rem;
      font-size: 0.85rem;
      color: var(--text-secondary);
      list-style: disc;
    }
    .task-details li { margin: 0.2rem 0; }
    .dep-tag {
      display: inline-block;
      padding: 0.1rem 0.4rem;
      background: #e8eaf6;
      color: #283593;
      border-radius: 3px;
      font-size: 0.75rem;
      font-weight: 500;
    }
    .ref-tag {
      display: inline-block;
      padding: 0.1rem 0.4rem;
      background: #e0f2f1;
      color: #00695c;
      border-radius: 3px;
      font-size: 0.75rem;
      font-weight: 500;
    }
    .wave-card {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1rem;
      margin-bottom: 1rem;
      background: var(--card-bg);
    }
    .wave-header {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 0.75rem;
    }
    .wave-number {
      background: var(--primary);
      color: white;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.9rem;
    }
    .wave-parallel {
      font-size: 0.75rem;
      padding: 0.15rem 0.5rem;
      border-radius: 4px;
    }
    .wave-parallel.yes { background: #e8f5e9; color: #2e7d32; }
    .wave-parallel.no { background: #f5f5f5; color: #757575; }
    .progress-bar {
      width: 100%;
      height: 8px;
      background: #e0e0e0;
      border-radius: 4px;
      overflow: hidden;
      margin-top: 0.5rem;
    }
    .progress-fill {
      height: 100%;
      background: var(--success);
      border-radius: 4px;
      transition: width 0.3s;
    }
    .coverage-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
    }
  </style>
</head>
<body>

  <!-- Nav bar -->
  <nav class="nav">
    <a href="../context/index.html" class="nav-brand">[FEATURE] — Task Report</a>
    <div class="nav-links">
      <a href="../context/index.html">← Dashboard</a>
      <a href="../design/design-report.html">Design Report</a>
    </div>
  </nav>

  <div class="container">

    <!-- Page header -->
    <div class="page-header">
      <h1>[FEATURE] — Implementation Plan</h1>
      <div class="subtitle">Strategy: [strategy from D4] | Total Tasks: [N]</div>
      <div class="meta">
        <span>Generated: [DATE]</span>
        <span>Stories covered: [X]/[Y]</span>
        <span>Components covered: [A]/[B]</span>
      </div>
    </div>

    <!-- Summary stats -->
    <div class="stat-grid">
      <div class="stat-card">
        <div class="value">[N]</div>
        <div class="label">Total Tasks</div>
      </div>
      <div class="stat-card">
        <div class="value">[N]</div>
        <div class="label">Phases</div>
      </div>
      <div class="stat-card">
        <div class="value">[N]</div>
        <div class="label">Execution Waves</div>
      </div>
      <div class="stat-card">
        <div class="value">[N]</div>
        <div class="label">Parallel Waves</div>
      </div>
    </div>

    <!-- Task Breakdown by Phase -->
    <div class="card">
      <h2>Task Breakdown</h2>

      <!-- Repeat for each phase -->
      <div class="task-phase">
        <h3>Phase 1: [Phase Name]</h3>

        <div class="task-item">
          <span class="task-id">1.1</span>
          <span class="task-title">[Task Title]</span>
          <div class="task-meta">
            <span>Deps: <span class="dep-tag">None</span></span>
            <span>Ref: <span class="ref-tag">design/implementation.md</span></span>
          </div>
          <ul class="task-details">
            <li>[Implementation detail]</li>
            <li>[Another detail]</li>
          </ul>
        </div>

        <!-- More task-items... -->
      </div>
      <!-- More task-phases... -->
    </div>

    <!-- Execution Waves -->
    <div class="card">
      <h2>Execution Waves</h2>

      <!-- Repeat for each wave -->
      <div class="wave-card">
        <div class="wave-header">
          <div class="wave-number">1</div>
          <div>
            <strong>Wave 1</strong>
            <span class="wave-parallel no">Sequential</span>
          </div>
        </div>
        <table>
          <thead>
            <tr><th>Task</th><th>Title</th><th>File Ownership</th></tr>
          </thead>
          <tbody>
            <tr><td>1.1</td><td>[Title]</td><td><code>[paths]</code></td></tr>
          </tbody>
        </table>
      </div>
      <!-- More wave-cards... -->
    </div>

    <!-- Requirements Coverage -->
    <div class="card">
      <h2>Requirements Coverage</h2>
      <table>
        <thead>
          <tr><th>Requirement</th><th>Implemented By</th><th>Status</th></tr>
        </thead>
        <tbody>
          <tr>
            <td>[US-1 title]</td>
            <td><span class="dep-tag">1.1</span> <span class="dep-tag">2.1</span></td>
            <td><span class="badge badge-planned">Planned</span></td>
          </tr>
          <!-- More rows... -->
        </tbody>
      </table>
    </div>

    <!-- Design Coverage -->
    <div class="card">
      <h2>Design Coverage</h2>
      <div class="coverage-grid">
        <div class="stat-card">
          <div class="value">[X]/[Y]</div>
          <div class="label">Components</div>
          <div class="progress-bar"><div class="progress-fill" style="width:[%]%"></div></div>
        </div>
        <div class="stat-card">
          <div class="value">[X]/[Y]</div>
          <div class="label">Entities</div>
          <div class="progress-bar"><div class="progress-fill" style="width:[%]%"></div></div>
        </div>
        <div class="stat-card">
          <div class="value">[X]/[Y]</div>
          <div class="label">Endpoints</div>
          <div class="progress-bar"><div class="progress-fill" style="width:[%]%"></div></div>
        </div>
        <div class="stat-card">
          <div class="value">[X]/[Y]</div>
          <div class="label">Integrations</div>
          <div class="progress-bar"><div class="progress-fill" style="width:[%]%"></div></div>
        </div>
      </div>
    </div>

    <!-- Definition of Done -->
    <div class="card">
      <h2>Definition of Done</h2>
      <!-- Generate DoD items dynamically based on D3/D4 decisions and project context.
           Include ALL applicable items from these categories:

           CORE (always include):
           - Code written and follows project coding standards
           - All acceptance criteria from requirements met
           - No new compiler/linter warnings introduced

           TESTING (based on D4 testing strategy):
           - Unit tests written and passing
           - [If D3 PBT = Yes] Property-based tests written and passing
           - [If D4 includes integration tests] Integration tests written and passing
           - [If D4 includes E2E] E2E tests written and passing
           - [If brownfield] Existing tests still passing (no regressions)

           CODE QUALITY (based on project context):
           - Code review completed
           - [If linter exists] Linter passes with no new violations
           - [If type checking exists] Type checks pass

           DOCUMENTATION (based on scope):
           - [If new API endpoints] API documentation updated
           - [If new components] Component usage documented
           - [If config changes] Environment/config changes documented

           INTEGRATION (based on D3 decisions):
           - [If mock-first] Mock data created and working in development mode
           - [If external integrations] Integration points tested with mocks/stubs
           - [If CI/CD exists] CI pipeline passes

           DEPLOYMENT (based on infrastructure):
           - [If DB changes] Database migrations created and tested
           - [If env vars added] Environment variables documented for all environments
           - [If K8s/Docker] Container builds successfully

           RULES:
           - Only include items where the condition is true (remove bracketed conditions)
           - Keep total between 5-12 items
           - Order: Core → Testing → Code Quality → Documentation → Integration → Deployment
      -->
      <ul class="kv-list">
        <li>☐ Code written and follows project coding standards</li>
        <li>☐ All acceptance criteria from requirements met</li>
        <li>☐ No new compiler/linter warnings introduced</li>
        <!-- Add testing items based on D4 -->
        <!-- Add code quality items based on project context -->
        <!-- Add documentation items based on scope -->
        <!-- Add integration items based on D3 -->
        <!-- Add deployment items based on infrastructure -->
      </ul>
    </div>

  </div>

  <footer class="footer">
    Generated by AI-DLC Workflow — [DATE] | Feature: [FEATURE] | Phase 5: Tasks
  </footer>

</body>
</html>
```

---

## Generation Rules

1. **Reuse EXACT CSS** from `context-html-template.md` + task-specific styles above
2. **Generate English only** — translate content if source tasks.md is in another language
3. **Back link** to context dashboard and design report in nav
4. **Self-contained** — embedded CSS, no external dependencies
5. **Parse tasks.md** structure: phases (top-level checkboxes), tasks (nested checkboxes), details (plain list items)
6. **Render Execution Waves** with wave number badges and parallel/sequential indicators
7. **Show coverage** with progress bars for requirements, components, entities, endpoints, integrations
8. **COMPLETENESS IS MANDATORY** — every task from `tasks.md` MUST appear in the HTML report. Do NOT summarize, truncate, abbreviate, or skip any task, phase, detail, or wave. Count the tasks in the generated HTML and compare with the source `tasks.md` — they MUST match exactly. If `tasks.md` has 30 tasks, the HTML must show 30 tasks. If it has 5 phases, the HTML must show 5 phases.
9. **ALL task details MUST be rendered** — for each task, render ALL implementation details (the nested bullet points under each task checkbox). Do NOT show only the task title — include every sub-item.
10. **ALL execution waves MUST be rendered** — if `tasks.md` defines 6 waves, the HTML must show 6 waves with all their tasks listed.
11. **ALL requirements coverage rows MUST be rendered** — every user story from requirements.md must appear in the coverage table with its implementing tasks.

---

## Incremental Write Strategy (MANDATORY)

**CRITICAL**: HTML report files are large. Writing the entire file in a single tool call may cause truncation or generation failure. You MUST write HTML reports incrementally using `fs_write` + `fs_append`.

**Write sequence**:

| Step | Tool | Content |
|------|------|---------|
| 1 | `fs_write` | `<!DOCTYPE html>` through end of `</head>`, opening `<body>`, `<nav>`, `<div class="container">`, page header, stat-grid |
| 2 | `fs_append` | Task Breakdown card — all phases and their tasks with details |
| 3 | `fs_append` | Execution Waves card — all wave-cards with task tables |
| 4 | `fs_append` | Requirements Coverage card — full coverage table |
| 5 | `fs_append` | Design Coverage card + Definition of Done card |
| 6 | `fs_append` | Closing `</div>` (container), `<footer>`, `</body>`, `</html>` |

**Rules**:
1. Each `fs_append` call writes ONE complete section/card (opening `<div class="card">` to closing `</div>`)
2. Never write partial/unclosed HTML tags across calls — each call must produce valid HTML fragments
3. If Task Breakdown is very large (many phases/tasks), split by phase: one `fs_append` per phase group
4. If Execution Waves is very large (many waves), split: waves 1-3 in one append, waves 4-6 in another
5. This strategy prevents truncation and allows resuming if generation is interrupted
