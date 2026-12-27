# StandardReview

Code quality always, confidentiality when the repository is exposed, and the lenses the diff calls for. Then the Code Duplication Analysis from `../SKILL.md`. The verdict is in `../Verdict.md`; its first line names the lenses that ran.

## Grounding

`CONTEXT.md`, `docs/architecture.md` and `compass/ecosystem/CONTEXT-MAP.md` of the target repository inform every review, whichever lenses apply: a change to existing files can break the glossary without touching the architecture. A missing file is expected and not an error. `ArchitectureDocs.md` has the fetch commands, the parsing rules and the severities. A renamed or added symbol that matches an `_Avoid_:` alias, or an import across layers in the wrong direction, is an `architecture` finding.

The posted review carries one line in this exact shape, which other tools grep for:

```
architecture-docs: CONTEXT.md (loaded), docs/architecture.md (loaded), CONTEXT-MAP.md (not-found)
```

For cortex, the ratchet rule in `FullReview.md` applies too.

## Which lenses the diff calls for

Any one signal is enough.

**Security**
- Files in auth/, login/, session/, or security-related paths
- Changes to API endpoint handlers or route definitions
- Database query construction (SQL strings, ORM queries)
- User input handling (request body parsing, query params)
- File operations with user-supplied paths
- External service calls (HTTP clients, SDK calls)
- Token/secret/key handling
- Changes to CORS, CSP, or other security headers

**Architecture**
- New files created (not just modifications)
- New directories added
- Changes to module exports or public API surface
- New dependency imports from other internal modules
- Changes to core abstractions (base classes, interfaces, shared types)
- Significant restructuring of existing files

**EcosystemCompliance**
- CLAUDE.md modified or created
- arc-manifest.yaml modified
- package.json modified (version, dependencies)
- GitHub labels, workflows, or CI configuration changed
- README.md modified

**Performance**
- Database queries added or modified
- Loops over collections (especially nested loops)
- Data processing or transformation pipelines
- API response handlers that process lists
- Cache implementations or modifications
- File I/O operations in request paths
- WebSocket or streaming handlers
