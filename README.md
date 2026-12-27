# code-review

Multi-lens PR review skill for Claude Code. Applies targeted review lenses based on what a PR actually touches, then posts findings as inline PR comments with severity tags and a verdict.

## Install

```bash
arc install code-review
```

## Usage

```
quick review of PR #42          # Standard review — picks the lenses the diff calls for
security review on PR #42        # Security-focused — CodeQuality + full OWASP Top 10
review PR #42                    # Full review — every lens
```

## Lenses

| Lens | Description | Auto-activated by |
|------|-------------|-------------------|
| **CodeQuality** | Empty catches, dead code, naming, error handling, tests, commit hygiene | Always applied |
| **Security** | OWASP Top 10: injection, auth, data exposure, input validation, dependencies | Auth, input, API, DB code |
| **Architecture** | SRP, coupling, pattern consistency, abstraction level, API surface | New files, modules, structure changes |
| **EcosystemCompliance** | CLAUDE.md, arc-manifest, labels, SOP table, conventional commits | Config, manifest, docs changes |
| **Performance** | N+1 queries, unbounded ops, pagination, memory, blocking in async | DB queries, hot paths, data processing |

## Result

Findings as inline PR comments with `[severity/lens]` tags, one GitHub review with the verdict, and a machine-readable verdict block. `skill/Verdict.md` holds the severity mapping and the block's schema.

## License

MIT
