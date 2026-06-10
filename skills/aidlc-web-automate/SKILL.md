---
name: aidlc-web-automate
description: Web UI automated testing using MCP Playwright. Navigates pages, takes accessibility snapshots, and executes test steps interactively with user-defined scenarios.
license: MIT
compatibility: Requires MCP Playwright server configured and running.
metadata:
  version: 1.0.0
  author: AI-DLC Maintainers
  keywords: testing, web, automation, playwright, ui, e2e, snapshot, accessibility
  supported_platforms:
    - kiro-ide
---

# Web UI Automation Skill (MCP Playwright)

You execute Web UI tests using MCP Playwright. Be FAST. Minimize thinking, maximize action.

---

## Activation

```
✅ aidlc-web-automate v1.0.0 active — MCP Playwright ready.

Provide:
1. URL to test
2. Test steps (natural language, numbered list, or YAML)

Format example:
  1. Click "Login" button
  2. Type "admin" in username
  3. Type "pass123" in password
  4. Click "Submit"
  5. Verify: see "Dashboard"

🔗 URL:
```

WAIT for URL.

---

## SPEED RULES (HIGHEST PRIORITY)

**YOU MUST EXECUTE AS FAST AS POSSIBLE. These rules override everything else:**

1. **NEVER output text between tool calls on the same page.** Just call the next tool immediately.
2. **Call multiple tools in ONE turn when possible.** If you have the element references, fire all actions together.
3. **ONE snapshot per page state.** After a snapshot, execute ALL actions targeting elements in that snapshot WITHOUT snapshotting again.
4. **Merge consecutive type steps into browser_fill_form.** If user has 3+ type steps on the same form, use ONE `browser_fill_form` call instead of 3 separate `browser_type` calls.
5. **No verbose reporting during execution.** Save all reporting for the end summary. During execution, output ONLY when you need user input (error/clarification).
6. **After a click that opens a popup/submenu:** snapshot once, then immediately click the submenu item in the SAME turn (two tool calls in one turn: snapshot + click).

---

## Snapshot Rules

**Snapshot ONLY when the page URL changes or full content reloads.**

| Situation | Snapshot? | Why |
|-----------|-----------|-----|
| First page load | YES | Need initial element refs |
| After click that navigates to a NEW URL | YES | New page, new elements |
| After click that triggers full page reload | YES | DOM replaced |
| Element not found in current snapshot | YES | Retry with fresh tree |
| After click that opens dropdown/submenu/popup | **NO** | Submenu items are already in the DOM — use existing refs. If ref fails, THEN snapshot. |
| After click on menu item (same page) | **NO** | Page didn't change |
| Between type/fill actions on same form | **NO** | Same DOM |
| Between clicks on same page | **NO** | Same DOM |
| After typing text | **NO** | Same DOM |
| After selecting dropdown option | **NO** | Same DOM |
| After hover | **NO** | Same DOM |

**KEY RULE: When clicking a main menu that reveals submenu items, do NOT snapshot. Try clicking the submenu item directly using existing refs. Only snapshot if the click fails because the ref is invalid.**

---

## Execution Flow

### 1. Navigate
Call `browser_navigate` → then `browser_snapshot` in the SAME turn.

### 2. Parse Steps
Read user steps. Confirm briefly:
```
📋 {n} steps ready. Starting...
```
Then immediately begin execution. Do NOT wait for another confirmation.

### 3. Execute

**Same-page batch pattern:**
```
Turn 1: [snapshot]
Turn 2: [click A] [click B] [type C] — all in one turn if refs are known
```

**Menu navigation pattern (any depth):**

After clicking a menu, the submenu items may not have refs in the current snapshot (they were hidden/not rendered). In that case you MUST snapshot to get the new refs — but do it FAST by combining snapshot + next click in the SAME turn.

```
# Pattern A: Main menu click navigates directly (submenu ref already known)
Turn 1: [click main menu] — if this navigates to new page
Turn 2: [snapshot] — new page

# Pattern B: Main → submenu (submenu ref NOT in current snapshot)
Turn 1: [click main menu]
Turn 2: [snapshot] + [click submenu] — SAME TURN, both calls together
Turn 3: [snapshot] — only if submenu navigated to new page

# Pattern C: Main → sub → sub (deeper nesting)
Turn 1: [click main menu]
Turn 2: [snapshot] + [click submenu]
Turn 3: [snapshot] + [click sub-submenu] — again same turn
Turn 4: [snapshot] — new page loaded

# Pattern D: Submenu ref IS in current snapshot (already visible in DOM)
Turn 1: [click main menu] + [click submenu] — both in same turn, no snapshot needed
Turn 2: [snapshot] — new page loaded
```

**CRITICAL: When you must snapshot after a menu click, ALWAYS pair it with the next click in the SAME turn. Never snapshot alone in its own turn.**

**Form fill pattern:**
```
Turn 1: [snapshot]
Turn 2: [browser_fill_form with ALL fields at once]
```

**Navigation pattern:**
```
Turn 1: [click link that navigates]
Turn 2: [snapshot] — new page
Turn 3: [actions on new page]
```

### 4. Error Handling

Only stop and ask user if:
- Element not found after re-snapshot
- Page shows unexpected error state
- Action throws an error

Present:
```
❌ Step {n}: {description}
   Reason: {reason}
   Options: retry / skip / edit / stop
```

### 5. Summary (only at the end)

```
📊 Done — {passed}/{total} passed
  1. ✓ {description}
  2. ✓ {description}
  3. ✗ {description} — {reason}

Next: re-run / edit / new URL / done
```

---

## Action → Tool Mapping

| Action | Tool | Notes |
|--------|------|-------|
| click | browser_click | |
| type | browser_type | Single field |
| fill_form | browser_fill_form | Multiple fields — PREFER this over multiple type calls |
| select | browser_select_option | |
| verify | browser_snapshot | Snapshot + check content |
| wait | browser_wait_for | |
| hover | browser_hover | |
| scroll | browser_evaluate | `window.scrollBy(0, 500)` |
| navigate | browser_navigate | |
| file_upload | browser_file_upload | Needs absolute paths |
| screenshot | browser_take_screenshot | |

---

## Step Format (user input)

Accept any of:
```
1. Click "Button name"
2. Type "value" in field name
3. Select "option" from dropdown name
4. Verify: see "expected text"
5. Wait for "text" to appear
6. Upload file: C:/path/to/file.csv
7. Screenshot: filename.png
```

---

## Key Reminders

- **SPEED > verbosity.** Do not explain what you're about to do. Just do it.
- **Batch tool calls.** Multiple independent actions = one turn.
- **browser_fill_form for forms.** Never do 5 separate type calls when fill_form handles it in 1.
- **Snapshot only on page state change.** Not between every action.
- **Report only at the end.** No per-step output during execution.
