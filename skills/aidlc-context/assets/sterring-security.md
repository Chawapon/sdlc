# Security Issues Template

**Path**: `{SPECS_DIR}/{feature}/security.md`
**Language**: Generate all content in user's language. Keep CVE IDs, CWE IDs, technical terms, and tool names unchanged.

**Progressive enrichment**:
- Phase 1 (Context): Initial scan — dependency vulnerabilities, config issues, known patterns
- Phase 4 (Design): Updated with architecture & design security concerns from D3 decisions and NFR

```markdown
# Security Issues

> Generated: [{date}] | Feature: [{feature}] | Last Updated: [{date}]

## Summary

| Severity | Count | Resolved | Open |
|----------|-------|----------|------|
| Critical | [N] | [N] | [N] |
| High | [N] | [N] | [N] |
| Medium | [N] | [N] | [N] |
| Low | [N] | [N] | [N] |
| **Total** | **[N]** | **[N]** | **[N]** |

---

## Dependency Vulnerabilities

Issues detected from dependency scanning (package.json, pom.xml, requirements.txt, etc.)

| ID | Package | Version | CVE | CWE | Severity | CVSS | Description | Fix Version | Status |
|----|---------|---------|-----|-----|----------|------|-------------|-------------|--------|
| DEP-001 | [package] | [current] | [CVE-YYYY-NNNNN] | [CWE-NNN] | Critical | [9.8] | [Brief description] | [fixed version] | [Open/Resolved/Accepted] |
| DEP-002 | [package] | [current] | [CVE-YYYY-NNNNN] | [CWE-NNN] | High | [7.5] | [Brief description] | [fixed version] | [Open/Resolved/Accepted] |
| DEP-003 | [package] | [current] | [N/A] | [CWE-NNN] | Medium | [5.0] | [Brief description] | [fixed version] | [Open/Resolved/Accepted] |

---

## Configuration & Secret Issues

Issues found in config files, environment setup, and secret management.

| ID | File/Area | Issue Type | CWE | Severity | Description | Recommendation | Status |
|----|-----------|-----------|-----|----------|-------------|----------------|--------|
| CFG-001 | [file path] | [Hardcoded Secret / Weak Config / Missing Header] | [CWE-NNN] | [Severity] | [Description] | [Fix recommendation] | [Open/Resolved] |
| CFG-002 | [file path] | [Issue type] | [CWE-NNN] | [Severity] | [Description] | [Recommendation] | [Status] |

---

## Code-Level Security Patterns

Issues detected from code pattern analysis (SQL injection, XSS, insecure deserialization, etc.)

| ID | File | Line | CWE | Severity | Pattern | Description | Recommendation | Status |
|----|------|------|-----|----------|---------|-------------|----------------|--------|
| CODE-001 | [file:line] | [N] | [CWE-089] | High | SQL Injection | [Description] | [Use parameterized queries] | [Open/Resolved] |
| CODE-002 | [file:line] | [N] | [CWE-079] | Medium | XSS | [Description] | [Sanitize output] | [Open/Resolved] |

---

## Architecture & Design Security Concerns

Issues identified during design phase (Phase 4) from NFR and architecture decisions.

| ID | Area | CWE | Severity | Concern | Impact | Mitigation | Status |
|----|------|-----|----------|---------|--------|------------|--------|
| ARCH-001 | [AuthN/AuthZ/Data/API/Infra] | [CWE-NNN] | [Severity] | [Description] | [Impact if exploited] | [Mitigation strategy] | [Open/Mitigated] |
| ARCH-002 | [Area] | [CWE-NNN] | [Severity] | [Concern] | [Impact] | [Mitigation] | [Status] |

---

## Compliance Gaps

Gaps against applicable compliance standards (GDPR, HIPAA, PCI-DSS, SOC 2, etc.)

| ID | Standard | Requirement | Current State | Gap | Priority | Remediation | Status |
|----|----------|-------------|---------------|-----|----------|-------------|--------|
| COMP-001 | [GDPR/PCI-DSS/etc.] | [Requirement ref] | [Current state] | [Gap description] | [P1-P4] | [Remediation plan] | [Open/Resolved] |

---

## Remediation Priority

Ordered by severity and business impact.

| Priority | ID | Summary | Effort | Target Date | Owner |
|----------|-----|---------|--------|-------------|-------|
| P1 | [ID] | [Brief summary] | [S/M/L] | [Date] | [Team/Person] |
| P2 | [ID] | [Brief summary] | [S/M/L] | [Date] | [Team/Person] |
| P3 | [ID] | [Brief summary] | [S/M/L] | [Date] | [Team/Person] |
| P4 | [ID] | [Brief summary] | [S/M/L] | [Date] | [Team/Person] |

---

## References

- [NVD - National Vulnerability Database](https://nvd.nist.gov/)
- [CWE - Common Weakness Enumeration](https://cwe.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CVE Details](https://www.cvedetails.com/)
```
