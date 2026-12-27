# SecurityReview

Code quality plus the complete `../Security.md` checklist, and confidentiality when the repository is exposed. The verdict is in `../Verdict.md`.

- All ten OWASP categories are covered, including those that look unlikely. The review body names any category that does not apply.
- A security finding traces the untrusted input to the operation it reaches. The path is the evidence.
- In code quality, silent catches in security code, errors shown to users and untested security paths matter most.
- New dependencies are checked against known vulnerabilities and for pinning.

**Code Duplication Analysis** (`../SKILL.md`) looks first for auth, validation and error handling that the repository already has a helper for.
