# FullReview

Every lens, whatever the diff contains: confidentiality (when exposed), code quality, security, hardening, architecture, ecosystem compliance, performance. Then the Code Duplication Analysis from `../SKILL.md`. The verdict is in `../Verdict.md`.

The summary comment shows, per lens, the count at each severity, so a lens that found nothing is distinguishable from one that did not run.

## Grounding

`CONTEXT.md`, `docs/architecture.md` and `compass/ecosystem/CONTEXT-MAP.md` of the target repository inform every review, whichever lenses apply: a change to existing files can break the glossary without touching the architecture. A missing file is expected and not an error. `ArchitectureDocs.md` has the fetch commands, the parsing rules and the severities. A renamed or added symbol that matches an `_Avoid_:` alias, or an import across layers in the wrong direction, is an `architecture` finding.

The posted review carries one line in this exact shape, which other tools grep for:

```
architecture-docs: CONTEXT.md (loaded), docs/architecture.md (loaded), CONTEXT-MAP.md (not-found)
```

**F17-skill — cortex ratchet escalation.** If the target repo's short name is `cortex` (any owner — forks and worktree-scoped clones carry the same manifest path), ALSO fetch the machine-readable vocab-ratchet manifest with the same pipe-free form:

```bash
gh api repos/{owner}/cortex/contents/scripts/vocab-ratchet.json -H "Accept: application/vnd.github.raw"
```

Best-effort — an absent or malformed manifest is non-fatal; proceed with the `CONTEXT.md`-only glossary check above. When loaded, parse the `terms[]` array (`{canonical, avoid[], ratchetEnforced[], severity, pattern, caseInsensitive, context}`, `carveouts.paths[]`). **The `pattern` field is authoritative over `avoid`/`ratchetEnforced`/`caseInsensitive`** — a manifest entry can double-specify case-sensitivity (e.g. `caseInsensitive: true` alongside an already-case-sensitive `pattern`); when they disagree, apply the `pattern` regex as written and do not widen it by re-applying `caseInsensitive` on top — over-broadening a deliberately case-sensitive pattern reintroduces false positives the manifest was built to avoid. A `ratchetEnforced` term match against `pattern` on an **added** line (not context or removed lines) in a path not covered by `carveouts.paths` is a **critical** finding — distinct from, and in addition to, the advisory/nit/warning `_Avoid_` findings above:

```
[critical/architecture] Ratchet term `{ratchetEnforced-term}` (pattern: `{pattern}`) on an added line — canonical: `{canonical}`. cortex/scripts/vocab-ratchet.json — {context}
```
