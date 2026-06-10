# Architecture Diagram Template

**Path**: `{SPECS_DIR}/{feature}/architecture-diagrams.md`
**Format**: Mermaid flowchart (renders in GitHub, GitLab, Kiro, VS Code, and presentation HTML)
**Language**: Generate labels in user's language. Keep technical terms and service names unchanged.

**Progressive enrichment**:
- Phase 1 (Context): As-Is diagram always generated. To-Be diagram generated only if a new feature is described.
- Phase 4 (Design): To-Be diagram created or updated from design decisions (new components, data layer, integrations)

---

## Generation Rules

1. **Use Mermaid `flowchart LR`** (left-to-right) — user/client on left, backend on right
2. **Use `subgraph`** to group related components
3. **Brownfield + New Feature**: Generate BOTH As-Is and To-Be diagrams
4. **Brownfield + Analysis Only** (no new feature described yet): Generate As-Is ONLY — To-Be will be added in Phase 4 (Design) when the feature is designed
5. **Greenfield**: Generate only High-Level Architecture Diagram
6. **Keep it high-level** — show major components and data flow, not every file
7. **Highlight new/changed components** in To-Be:
   - `:::newStyle` (green) — component that did NOT exist in As-Is
   - `:::changedStyle` (orange) — component that EXISTS in As-Is but has modified behavior/logic
8. **Cross-reference with Data Flow**: Every participant in the "Target Feature Flow" (PlantUML) that has changed behavior compared to the "Current Feature Flow" MUST be tagged `:::changedStyle` in the To-Be Architecture diagram. Every NEW participant MUST be tagged `:::newStyle`. Do NOT leave modified components unstyled.
9. **Max depth**: 3 levels of subgraph nesting

---

## Brownfield — New Feature

Generate two diagrams in a single file:

```markdown
# Architecture Diagrams

## As-Is Architecture

Current system architecture before the new feature.

```mermaid
flowchart LR
    subgraph Client["Client Layer"]
        USER[("👤 User")]
        WEB["Web App<br/>(detected framework)"]
        MOBILE["Mobile App"]
    end

    subgraph Gateway["API Gateway / Proxy"]
        GW["(detected gateway/proxy)"]
    end

    subgraph Backend["Backend Services"]
        SVC_A["Service A"]
        SVC_B["Service B"]
    end

    subgraph Data["Data Layer"]
        DB[("Database<br/>(detected DB)")]
        CACHE["Cache<br/>(detected cache)"]
    end

    subgraph External["External Services"]
        EXT_A["External API A"]
        EXT_B["External API B"]
    end

    USER --> WEB & MOBILE
    WEB & MOBILE --> GW
    GW --> SVC_A & SVC_B
    SVC_A --> DB
    SVC_B --> CACHE
    SVC_A --> EXT_A
    SVC_B --> EXT_B
`` `

## To-Be Architecture

Target architecture after implementing [{feature}]. New/changed components highlighted.

```mermaid
flowchart LR
    classDef newStyle fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef changedStyle fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#bf360c

    subgraph Client["Client Layer"]
        USER[("👤 User")]
        WEB["Web App"]
        MOBILE["Mobile App"]
    end

    subgraph Gateway["API Gateway / Proxy"]
        GW["Gateway"]
    end

    subgraph Backend["Backend Services"]
        SVC_A["Service A"]:::changedStyle
        SVC_B["Service B"]
        SVC_NEW["New Service<br/>(for new feature)"]:::newStyle
    end

    subgraph Data["Data Layer"]
        DB[("Database")]:::changedStyle
        CACHE["Cache"]
        DB_NEW[("New Table/Collection")]:::newStyle
    end

    subgraph External["External Services"]
        EXT_A["External API A"]
        EXT_NEW["New External API"]:::newStyle
    end

    USER --> WEB & MOBILE
    WEB & MOBILE --> GW
    GW --> SVC_A & SVC_B & SVC_NEW
    SVC_A --> DB
    SVC_B --> CACHE
    SVC_A --> SVC_NEW
    SVC_NEW --> DB_NEW
    SVC_NEW --> EXT_NEW
`` `

### Legend

| Style | Meaning |
|-------|---------|
| 🟩 Green border | New component (added by this feature) |
| 🟧 Orange border | Changed component (modified by this feature) |
| Default | Existing component (unchanged) |
```

---

## Greenfield — High-Level Architecture

Generate a single diagram showing the planned architecture:

```markdown
# Architecture Diagram

## High-Level Architecture

Planned architecture for [{feature}].

```mermaid
flowchart LR
    subgraph Client["Client Layer"]
        USER[("👤 User")]
        APP["Application<br/>(planned)"]
    end

    subgraph API["API Layer"]
        GW["API Gateway"]
        AUTH["Auth Service"]
    end

    subgraph Core["Core Services"]
        SVC_A["Service A"]
        SVC_B["Service B"]
    end

    subgraph Data["Data Layer"]
        DB[("Primary DB")]
        CACHE["Cache"]
    end

    subgraph Infra["Infrastructure"]
        MQ["Message Queue"]
        STORE["Object Storage"]
    end

    USER --> APP --> GW
    GW --> AUTH
    GW --> SVC_A & SVC_B
    SVC_A --> DB
    SVC_B --> CACHE
    SVC_A --> MQ
    SVC_B --> STORE
`` `
```

---

## Presentation Integration

In `context/context.html`, render the Mermaid diagrams using the Mermaid JS CDN:

```html
<!-- Add before </head> -->
<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true, theme:'default', flowchart:{useMaxWidth:true}});</script>

<!-- In the Architecture card -->
<div class="card">
  <h2>As-Is Architecture</h2>
  <div class="mermaid">
    [PASTE MERMAID CODE HERE — without the ```mermaid fences]
  </div>
</div>

<div class="card">
  <h2>To-Be Architecture</h2>
  <div class="mermaid">
    [PASTE MERMAID CODE HERE — without the ```mermaid fences]
  </div>
</div>
```

For `context/index.html` dashboard, show a small preview of the To-Be (or High-Level) diagram.
