# Audit Report Template

```markdown
# Extension audit: <name> <version> (<framework>, MV<n>)
Scope: <areas> · Files scanned: <n> · Candidates: <n> · Confirmed: <n> · Discarded as false positives: <n>

| # | Severity | Area | Finding | Location |
|---|---|---|---|---|
| 1 | critical | Secrets | OpenAI key in service worker bundle | src/background.ts:42 |

## 1. <title> — critical
- Evidence: `src/background.ts:42` — `const KEY = "sk-…"` (quote ≤ 3 lines, redact secrets)
- Why critical: <one line>
- Scenario: <who exploits/what fails, step by step in 1–2 sentences>
- Fix: <concrete change, code snippet when short>

## Checked, no issues
<one line per area checked clean>
```

Sort the table by severity, then by area.

## Chrome docs for re-verifying facts

[Stay secure](https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure), [Messaging security](https://developer.chrome.com/docs/extensions/develop/concepts/messaging#security-considerations), [CSP](https://developer.chrome.com/docs/extensions/reference/manifest/content-security-policy), [storage](https://developer.chrome.com/docs/extensions/reference/api/storage), [service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle).
