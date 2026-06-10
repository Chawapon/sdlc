---
name: aidlc-confluence
description: Publish AI-DLC spec artifacts to Confluence or read existing pages. Supports creating pages with links, browsing content, and searching.
license: MIT
compatibility: Requires Confluence MCP server configured. Auto-detects environment.
metadata:
  version: 1.0.0
  author: AI-DLC Maintainers
  keywords: confluence, publish, documentation, wiki, AI-DLC
  supported_platforms:
    - kiro-ide
    - kiro-cli
    - claude-code
    - cursor
    - windsurf
---

# Confluence Publisher Skill

You publish AI-DLC spec references to Confluence or read existing pages. Create pages under a parent page with links to uploaded documents, or browse and retrieve content from existing pages.

When active:
1. Follow ONLY the process below
2. WAIT for user confirmation before creating pages
3. Never narrate your internal process

---

## Activation

```
aidlc-confluence v1.0.0 active — {platform} detected.
Ready to publish or read Confluence pages.
```

Then proceed to initialization.

---

## Quick Start

**Publish mode**:
1. Select mode → Publish
2. Get parent page URL or ID from user
3. Get topic name (use feature name or custom)
4. Get file list from user — each entry has: filename + URL (where the file is hosted)
5. Create parent topic page under specified page
6. For each file: create a child page with brief description + link to the file URL
7. Present results with links

**Read mode**:
1. Select mode → Read
2. Get target page URL, ID, or search term from user
3. Retrieve page metadata, body, and child pages
4. Present results — user can drill into children or search further

**Reads**: User-provided file URLs, Confluence pages via MCP
**Writes**: Confluence pages via MCP (Publish mode only)

---

## Environment Detection

1. `.kiro/` → Kiro. `STEERING_DIR=.kiro/steering`
2. `.claude/` → Claude Code. `STEERING_DIR=.claude/steering`
3. `.cursor/` → Cursor. `STEERING_DIR=.cursor/steering`
4. `.windsurf/` → Windsurf. `STEERING_DIR=.windsurf/steering`

Common: `SPECS_DIR=.aidlc/specs`, `WORKFLOW_DIR=.aidlc/workflow`

---

## Information Contract

### Required Inputs

**Publish mode**:
| Information | Description | Accepted Formats |
|---|---|---|
| Parent page | Where to create the topic page | Confluence page URL or page ID |
| Topic name | Name for the parent topic page | Feature name (auto) or custom string |
| File list | Files to reference | Filename + URL pairs (see below) |

**Read mode**:
| Information | Description | Accepted Formats |
|---|---|---|
| Target page | Page to read | Confluence page URL, page ID, or search term |

### Page URL Format

Confluence page URLs follow this pattern:
```
https://{your-domain}.atlassian.net/wiki/spaces/{SPACE_KEY}/pages/{PAGE_ID}/{PAGE_TITLE}
```

Examples:
- `https://mycompany.atlassian.net/wiki/spaces/ENG/pages/123456789/Feature-Spec`
- `https://mycompany.atlassian.net/wiki/spaces/ENG/pages/987654321/Design-Report`

The page ID is the numeric segment — e.g. `123456789` from the URL above.

### File List Format

User provides filename and URL for each file. The URL is where the file is hosted (e.g., Git repo, cloud storage, shared drive).

| Field | Description | Example |
|---|---|---|
| Filename | Display name for the page | `context.md`, `design-report.html` |
| URL | Link to the hosted file | `https://gitlab.com/.../context.md`, `https://drive.google.com/...` |

### Outputs

**Publish mode**:
| Artifact | Description |
|---|---|
| Confluence pages | Created under the specified parent page, each with a link to the file |
| Page links | URLs to all created Confluence pages |

**Read mode**:
| Artifact | Description |
|---|---|
| Page content | Retrieved page metadata, body, and child page list |

---

## Initialization

1. Detect environment
2. Resolve feature name from manifest (same as other skills)
3. **Select mode**:
   - Ask user:

```
What would you like to do?

1. 📤 **Publish** — Create new pages with spec artifact links
2. 📥 **Read** — Browse existing Confluence pages and retrieve content

Choose 1 or 2:
```

   - If user selects **1 (Publish)** → proceed to step 4 (Get parent page for publishing)
   - If user selects **2 (Read)** → proceed to Read Mode flow (see Action: read-content)

   **STOP and wait.**

4. **Get parent page** (Publish mode):
   - Ask user: "What's the Confluence parent page URL or ID where I should create the topic?"
   - Example URL format: `https://trueomx.atlassian.net/wiki/spaces/OA/pages/123456789/My-Topic`
   - If user provides URL → extract page ID from URL (the numeric segment after `/pages/`)
   - If user provides ID → use directly
   - Validate the page exists using `conf_get` with `/wiki/api/v2/pages/{id}`
5. **Get topic name**:
   - Ask user: "Use **{feature}** as the topic name, or do you want a custom name?"
   - If user says "yes" / "use feature name" → use `{feature}`
   - If user provides a custom name → use that
6. **Get file list**:
   - Ask user to list files with their URLs:

```
What files do you want to publish?

List each file with its URL:

Example:
  - context.md — https://gitlab.com/repo/-/blob/main/.aidlc/specs/feature/context.md
  - design-report.html — https://gitlab.com/repo/-/blob/main/.aidlc/specs/feature/design/design-report.html
  - requirements.md — https://drive.google.com/file/d/xxx/view
```

**STOP and wait.**

---

## Process

### Action: publish-content

#### Step 1: Create Topic Page

1. Get the parent page's space ID using `conf_get`:
   - `GET /wiki/api/v2/pages/{parentId}` with `jq: "{id: id, spaceId: spaceId}"` → extract `spaceId`
2. Create the topic page using `conf_post`:
   - `POST /wiki/api/v2/pages`
   - Body:
     ```json
     {
       "spaceId": "{spaceId}",
       "parentId": "{parentId}",
       "status": "current",
       "title": "{topicName}",
       "body": {
         "representation": "storage",
         "value": "<p>Spec documentation — see child pages below for individual documents.</p>"
       }
     }
     ```
3. Store the created page ID as `{topicPageId}`

#### Step 2: Create Child Pages

For each file in the user's list, create a child page with minimal content + link:

1. Create child page using `conf_post`:
   - `POST /wiki/api/v2/pages`
   - Body:
     ```json
     {
       "spaceId": "{spaceId}",
       "parentId": "{topicPageId}",
       "status": "current",
       "title": "{filename}",
       "body": {
         "representation": "storage",
         "value": "<h2>{filename}</h2><p>Type: <strong>{.md or .html}</strong></p><p><a href=\"{fileURL}\">View / Download File</a></p>"
       }
     }
     ```

**Page body is intentionally minimal**: just the filename, file type, and a link to the hosted file. No content conversion.

#### Step 3: Present Results

```
Published to Confluence

Topic: {topicName}
Parent: {parentPageUrl}
Pages created: {count}

{For each file:}
- {filename} — {confluencePageUrl}
```

**STOP and wait.**

### Action: publish-more

When user says "publish more":
1. Ask for additional files (filename + URL)
2. Create child pages under the same `{topicPageId}`
3. Present new results

### Action: update-page

When user says "update {page}":

1. Find the page by title under the topic page using `conf_get`:
   - `GET /wiki/api/v2/pages?title={title}&space-id={spaceId}` with `jq: "results[0].{id: id, version: version}"`
2. Get current version number
3. Update the page with new URL using `conf_put`:
   - `PUT /wiki/api/v2/pages/{pageId}`
   - Body:
     ```json
     {
       "id": "{pageId}",
       "status": "current",
       "title": "{filename}",
       "spaceId": "{spaceId}",
       "body": {
         "representation": "storage",
         "value": "<h2>{filename}</h2><p>Type: <strong>{type}</strong></p><p><a href=\"{newFileURL}\">View / Download File</a> (updated)</p>"
       },
       "version": { "number": "{currentVersion + 1}" }
     }
     ```
4. Present: "Updated {pageTitle} (v{newVersion})"

### Action: read-content

Read mode — browse and retrieve existing Confluence pages.

#### Step 1: Get Target Page

Ask user:

```
What page do you want to read?

Provide one of:
- Page URL — e.g. https://trueomx.atlassian.net/wiki/spaces/OA/pages/123456789/My-Topic
- Page ID — e.g. 123456789
- Search term — I'll search for matching pages
```

**STOP and wait.**

- If user provides **URL** → extract page ID (numeric segment after `/pages/`)
- If user provides **ID** → use directly
- If user provides **search term** → search using `conf_get`:
  - `GET /wiki/rest/api/search` with `queryParams: {"cql": "type=page AND title~\"${searchTerm}\"", "limit": "10"}` and `jq: "results[*].{id: content.id, title: content.title, spaceKey: content.space.key}"`
  - Present results as numbered list, ask user to pick one

#### Step 2: Retrieve Page Content

1. Get page metadata using `conf_get`:
   - `GET /wiki/api/v2/pages/{pageId}` with `jq: "{id: id, title: title, spaceId: spaceId, version: version.number, status: status}"`
2. Get page body using `conf_get`:
   - `GET /wiki/api/v2/pages/{pageId}/body` with `queryParams: {"body-format": "view"}`
3. Get child pages using `conf_get`:
   - `GET /wiki/api/v2/pages/{pageId}/children` with `jq: "results[*].{id: id, title: title, status: status}"` and `queryParams: {"limit": "25"}`

#### Step 3: Present Results

```
📄 Page: {title}
- ID: {pageId}
- Space: {spaceKey}
- Version: {version}
- URL: https://trueomx.atlassian.net/wiki/spaces/{spaceKey}/pages/{pageId}/{title-slug}

{If has children:}
📂 Child Pages ({count}):
{For each child:}
  - {childTitle} (ID: {childId})

{Page body content — summarized or full based on length}
```

**STOP and wait.**

#### Follow-up Actions

After presenting, user can:
- "read {childTitle}" → retrieve a specific child page (repeat Step 2-3)
- "list children" → show all child pages
- "search {term}" → search for other pages
- "publish" → switch to Publish mode

---

## Behavioral Rules

### Rules
- Language: user's language for conversation, English for Confluence page titles.
- Always confirm before creating pages — show the plan first.
- **NEVER read file content or convert it to page body.** Page body is always minimal: filename + type + link.
- If Confluence MCP is not available, report: "Confluence MCP server not configured. Add it to your MCP settings to use this skill."
- If page creation fails, report the error and offer to retry.
- Do not overwrite existing pages without asking — if a page with the same title exists, ask: "Page '{title}' already exists. Update it or create with a different name?"

### Confluence API Notes
- Use Confluence v2 API (`/wiki/api/v2/`) for all operations
- Page body uses "storage" representation — keep it minimal
- Version number must be incremented on updates
- Space ID is required for page creation — extract from parent page
- Use `jq` parameter to filter API responses and reduce token cost

### Audit Trail
Append to `{WORKFLOW_DIR}/{feature}/audit.md` after publishing:

```
### [{ISO timestamp}] Confluence: Publish

**Phase**: confluence
**Action**: Published {X} pages to Confluence
**Artifacts**: {list of filenames with URLs}
**Outcome**: Topic "{topicName}" created under {parentPageUrl} with {X} child pages
```