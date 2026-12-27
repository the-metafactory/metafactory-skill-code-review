# HardeningReview

`../Hardening.md` in full, plus code quality, `../Security.md` with weight on injection, authentication, authorization, input validation and logging, and confidentiality when the repository is exposed. The verdict is in `../Verdict.md`.

- Hardening asks whether a defence **exists**, not whether a flaw is exploitable. A missing rate limiter is a missing defence, not a bug; say which it is.
- The posture often sits outside the diff. Read the middleware, auth helpers and types the changed files import before calling something missing.
- A defence that other endpoints have and this one lacks is an inconsistency worth a finding.
- A missing defence carries a severity like any other finding.

**Code Duplication Analysis** (`../SKILL.md`) looks first for auth middleware, audit logging and validation written again inline.

The summary comment carries the coverage table:

| Category | Status | Findings |
|----------|--------|----------|
| H-01 Authentication Layer | {present/partial/missing} | {count} |
| H-02 CORS Configuration | {present/partial/missing/n-a} | {count} |
| H-03 Rate Limiting | {present/partial/missing/n-a} | {count} |
| H-04 Input Validation | {present/partial/missing} | {count} |
| H-05 Audit Logging | {present/partial/missing} | {count} |
| H-06 PII Handling | {present/partial/missing} | {count} |
| H-07 API Key Lifecycle | {present/partial/missing/n-a} | {count} |
| H-08 Webhook Verification | {present/partial/missing/n-a} | {count} |
| Confidentiality (C1–C6) | {active/n-a-private/findings} | {count} |
