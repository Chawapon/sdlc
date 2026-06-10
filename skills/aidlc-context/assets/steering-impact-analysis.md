# Impact Analysis Template

**Path**: `{SPECS_DIR}/{feature}/impact-analysis.md`
**Trigger**: Generate AFTER requirement input is confirmed (new or edited) and BEFORE generating `requirement.md` in the requirements phase.
**Language**: Generate in user's language. Keep technical terms unchanged.

---

## Trigger Rules

1. **New requirement input** → After Step 3 (Confirm and Proceed) of Requirement Gathering, generate this file BEFORE proceeding to context-assessment output or handing off to requirements phase.
2. **Edited requirement input** → When user edits/changes requirement input (via `context-edit` or re-submitting requirement), regenerate this file with updated analysis.
3. **Do NOT generate** if user is only analyzing codebase without a feature requirement (e.g., `resume`, re-run context only).

---

## Generation Rules

1. **Cross-reference sources**: Use requirement input + codebase analysis (or reverse-engineer data if available) to identify all impacted areas.
2. **Be specific**: List actual file paths, module names, API endpoints — not generic descriptions.
3. **Severity classification**: Use Critical / High / Medium / Low for both impact and security findings.
4. **Actionable output**: Each finding should suggest what needs to happen (new code, modification, migration, etc.).
5. **Security-first mindset**: Analyze security implications even for seemingly simple features.

---

## Output Template

Generate `{SPECS_DIR}/{feature}/impact-analysis.md` with this structure:

```markdown
# Impact Analysis — {feature}

## Summary

| Dimension | Assessment |
|-----------|-----------|
| **Overall Risk** | [Critical/High/Medium/Low] |
| **Affected Modules** | [count] modules |
| **Affected Endpoints** | [count] endpoints |
| **Data Model Changes** | [Yes/No — brief description] |
| **Breaking Changes** | [Yes/No — brief description] |
| **Security Concerns** | [count] findings |
| **Estimated Blast Radius** | [Isolated / Moderate / Wide / System-wide] |

## Requirement Reference

- **Source**: [Text / File / Confluence — same as requirement-input.md]
- **Core Intent**: [1-2 sentence summary of what the requirement asks for]

---

## Module Impact Analysis

### Directly Affected Modules

| Module / Component | Impact Type | Severity | Description |
|-------------------|-------------|----------|-------------|
| [src/modules/xxx] | Modify | High | [Need to add new logic for...] |
| [src/services/yyy] | New | Medium | [New service required for...] |
| [src/models/zzz] | Modify | Medium | [Schema change: add field X] |

### Indirectly Affected Modules (Downstream)

| Module / Component | Dependency Path | Impact | Description |
|-------------------|----------------|--------|-------------|
| [src/modules/aaa] | xxx → aaa | Low | [May need to handle new event type] |

---

## API Impact Analysis

### Existing Endpoints Affected

| Endpoint | Method | Change Type | Description |
|----------|--------|-------------|-------------|
| [/api/v1/resource] | GET | Modify response | [Add new field to response] |
| [/api/v1/resource/action] | POST | Modify logic | [Add new validation step] |

### New Endpoints Required

| Endpoint | Method | Purpose |
|----------|--------|---------|
| [/api/v1/new-resource] | POST | [Create new resource] |
| [/api/v1/new-resource/verify] | POST | [Verify resource state] |

---

## Data Model Impact

### Schema Changes

| Entity / Table | Change Type | Details | Migration Required |
|---------------|-------------|---------|-------------------|
| [existing_table] | Alter | [Add column: new_field TYPE] | Yes |
| [new_table] | New table | [Store new domain data with relationships] | Yes |

### Data Migration Considerations

- [Existing records need default value for new field]
- [Backfill strategy: set new_field = default for all existing records]
- [Estimated records affected: X]

---

## Integration Impact

### Existing Integrations Affected

| Integration | Impact | Description |
|-------------|--------|-------------|
| [External Service A] | New usage | [Need to call service for new feature flow] |
| [Cache Layer] | New usage | [Store temporary data with TTL] |

### New Integrations Required

| Integration | Purpose | Complexity |
|-------------|---------|-----------|
| [New external service] | [Purpose] | [Low/Medium/High] |

---

## Security Vulnerability Analysis

### Threat Assessment

| ID | Threat | Category | Severity | Affected Component | Description |
|----|--------|----------|----------|-------------------|-------------|
| SEC-001 | [Brute force attack] | Authentication | High | [/api/v1/resource/verify] | [Attacker may attempt to guess value by rapid requests] |
| SEC-002 | [Replay attack] | Authentication | Medium | [Data storage] | [Used token could be replayed if not invalidated] |
| SEC-003 | [Information disclosure] | Data Exposure | Low | [/api/v1/resource] | [New field may expose internal state] |

### OWASP Relevance

<!-- Show ONLY categories that are applicable to this feature. Omit categories that are not relevant. -->

| OWASP Category | Risk | Mitigation Needed |
|---------------|------|-------------------|
| [Broken Access Control] | [Level] | [Brief mitigation] |
| [Auth Failures] | [Level] | [Brief mitigation] |

### Recommended Security Controls

| Control | Priority | Description |
|---------|----------|-------------|
| [Rate limiting] | Critical | [Limit verify attempts to N/min per user] |
| [Token expiry] | High | [Token expires after X minutes] |
| [One-time use] | High | [Invalidate token after successful verification] |
| [Input validation] | Medium | [Validate input format before processing] |
| [Audit logging] | Medium | [Log all attempts for security monitoring] |

---

## Breaking Changes & Backward Compatibility

### Breaking Changes

| Change | Affected Consumers | Mitigation Strategy |
|--------|-------------------|-------------------|
| [API response shape change] | [Mobile app, Web frontend] | [Version API: /v2/resource, deprecate /v1/resource] |

### Backward Compatibility Plan

- [Strategy for existing clients during transition]
- [Deprecation timeline if applicable]
- [Feature flag approach if needed]

---

## Risk Matrix

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| [Data migration failure] | Medium | High | [Run migration in staging first, prepare rollback script] |
| [Third-party service downtime] | Low | High | [Implement circuit breaker, fallback mechanism] |
| [Performance degradation] | Medium | Medium | [Add caching layer, load test before deploy] |

---

## Recommendations for Requirements Phase

Based on this impact analysis, the following should be addressed in the requirements phase:

1. **Must address**: [List critical items that requirements MUST cover]
2. **Should consider**: [List important items for consideration]
3. **Nice to have**: [List items that would improve the feature but aren't blocking]

### Suggested Acceptance Criteria Additions

- [AC that addresses security concern SEC-001]
- [AC that addresses breaking change mitigation]
- [AC that addresses data migration validation]
```

---

## Presentation

After generating, present a brief summary to the user:

```
🔍 Impact Analysis Complete

**Overall Risk**: [Level]
**Modules Affected**: [X] direct, [Y] indirect
**Security Findings**: [Z] ([breakdown by severity])
**Breaking Changes**: [Yes/No]

Key concerns:
- [Top 1-2 critical findings]

Full analysis at `{SPECS_DIR}/{feature}/impact-analysis.md`

👉 Proceeding with Context Assessment...
```

---

## Manifest Registration

Register this file in the manifest under `artifacts.context.files`:

```yaml
artifacts:
  context:
    status: "draft"
    timestamp: "{ISO timestamp}"
    files: [requirement-input.md, impact-analysis.md, context.md]
```

---

## Update Scenarios

| Scenario | Action |
|----------|--------|
| New requirement input | Generate fresh impact-analysis.md |
| Edited requirement input | Regenerate with updated analysis, mark as "updated" |
| Context re-assessment (no requirement change) | Keep existing impact-analysis.md unchanged |
| Design phase changes scope | Impact analysis is NOT updated (it captures pre-design state) |
