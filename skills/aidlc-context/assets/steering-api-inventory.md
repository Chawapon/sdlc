# API Inventory Template

**Path**: `{SPECS_DIR}/{feature}/api-inventory.md`
**Language**: Generate all content in user's language. Keep API paths, HTTP methods, and technical terms unchanged.

**Progressive enrichment**:
- Phase 1 (Context): Auto-detected from existing codebase (routes, API lists, service files)
- Phase 4 (Design): Updated with new/modified endpoints from design decisions

```markdown
# API Inventory

> Generated: [{date}] | Feature: [{feature}] | Last Updated: [{date}]

## Summary

| Category | Count |
|----------|-------|
| Total Endpoints | [N] |
| Internal APIs | [N] |
| External/3rd-party APIs | [N] |
| Native/Bridge APIs | [N] |
| Deprecated | [N] |

---

## Service Groups

### [{Service Group Name}]

**Base URL**: [{base URL or service prefix}]
**Auth**: [{authentication method — SSO / API Key / Token / None}]

| Method | Path | Description | Request | Response | Status |
|--------|------|-------------|---------|----------|--------|
| [GET/POST/PUT/DELETE] | [{endpoint path}] | [{brief description}] | [{key params/body}] | [{key response fields}] | [Active/Deprecated/Planned] |

---

## Integration Map

| Source | Target Service | Protocol | Auth | Direction | Purpose |
|--------|---------------|----------|------|-----------|---------|
| [This app] | [{external service}] | [REST/gRPC/Event] | [{auth method}] | [Outbound/Inbound/Bidirectional] | [{brief purpose}] |

---

## Authentication & Headers

| Header/Param | Used By | Purpose | Example |
|-------------|---------|---------|---------|
| [{header name}] | [{which endpoints}] | [{purpose}] | [{example value pattern}] |

---

## Notes

- [{Any observations about API patterns, inconsistencies, or tech debt}]
- [{Missing error handling, undocumented endpoints, etc.}]
```
