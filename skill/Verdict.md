# Verdict

Shared by FullReview, StandardReview, SecurityReview and HardeningReview.

## Severity → verdict

Every review resolves to exactly one of three verdicts. The **single normative
source** of this mapping is compass `sops/pr-review.md` → "Severity → Verdict";
this skill, the sage engine, and the autonomous-work merge gate all resolve a
review the same way. The buckets below are exactly the `findings` shape the
verdict block carries (`{ blockers, majors, nits }`).

**Severity → bucket:**

| Severity | Bucket |
|----------|--------|
| `critical` | **blockers** |
| `warning` | **majors** |
| `suggestion` | **nits** |
| `nit` | **nits** |

**Bucket → verdict:**

| Condition | Verdict | recommend: |
|-----------|---------|-----------|
| `blockers > 0` **OR** `majors > 0` | `changes-requested` | `request-changes` |
| only nits (`blockers == 0` AND `majors == 0` AND `nits > 0`) | `commented` | `comment` |
| zero findings | `approved` | `merge` |

**Nit-only reviews do NOT block** — they resolve to `commented`, keeping the PR
mergeable. A zero-tolerance "any finding blocks" rule makes the autonomous loop
fight itself over cosmetic nits and never converge. The contract is exactly these
three outcomes — `changes-requested` / `commented` / `approved` — and those are
the canonical verdict tokens (they map to `gh pr review --request-changes` /
`--comment` / `--approve`).

**Confidentiality carve-out (non-waivable).** A confidentiality `critical`
(C1–C6) is a `critical` → a **blocker** → forces `changes-requested`, and is
**never** waivable, downgradable, or approved-over. It closes only by **removal**
of the offending content or a **linked principal-comment URL** authorising the
exception in the private control plane — never by a justification, never by
quoting the value (Rule 0). See `Confidentiality.md` → "Verdict impact".

## Posting

Findings with a line go inline, tagged with severity and lens; observations about the whole change go in the review body.

```bash
gh api repos/{owner}/{repo}/pulls/{N}/comments --method POST \
  --raw-field body='**[{severity}/{lens}]** {finding}

{fix}' \
  --raw-field path='{file_path}' \
  --raw-field commit_id='{head SHA}' \
  --field line={line_number}
```

Keep the single quotes: a finding quotes code, and backticks or `$(…)` in double quotes run as commands. Write a single quote inside the text as `'\''`.

The head SHA is `gh pr view {N} --repo {owner/repo} --json headRefOid -q .headRefOid`.

Exactly one `gh pr review` closes the review, with `--request-changes`, `--comment` or `--approve`. Its body carries, whatever the verdict:

- one line that says which review this was and what it found;
- `exposure={public|arc-shipped|unknown-treated-as-exposed|private}` and `confidentiality={active|n/a-private}`;
- the `architecture-docs:` line, for FullReview and StandardReview;
- `verdict: blockers={N} majors={N} nits={N} — recommend: {merge|comment|request-changes}`, which pilot parses.

**GitHub blocks a bot from approving or requesting changes on a pull request it opened itself.** The error reads "Can not approve your own pull request" or "Can not request changes on your own pull request". On that error only, post the same body with `--comment` and add that GitHub blocked the formal verdict. Any other error is a failed review: report it, do not swallow it.

If a person asks for a review without posting, post nothing and emit no verdict block: the block describes a review GitHub accepted. Give the findings and the verdict in the response. A review that cortex dispatched always posts.

## Structured verdict block (cortex#237)

The LAST thing the response emits MUST be a fenced ```json block matching the schema below. cortex's `src/runner/review-pipeline.ts` parser reads the final fenced block in the CC output and builds a `review.verdict.<kind>` envelope from it. The parser is the only machine-readable handshake between this skill and cortex — any drift in the shape (renamed field, typo'd enum, missing key) collapses the dispatch to a `cant_do` failure and stalls pilot's review loop.

The contract is pinned by the round-trip test at `the-metafactory/cortex` →
`src/runner/__tests__/skill-verdict-block.contract.test.ts`. When that test is intentionally updated, the fixtures here must move with it.

### When to emit

- Emit the block at the **very end** of the response — it must be the last fenced block in the output (the parser uses last-block-wins, so earlier prose, inline JSON, and lens-internal scratch are tolerated).
- Emit it AFTER the `gh pr review` submission so that `github_review_id`, `github_review_url`, `submitted_at`, and `commit_id` reflect the review GitHub actually accepted (capture them from the `gh api` response or `gh pr view --json reviews`).
- Use a ```json fence (lowercase `json` is canonical; the parser regex is case-insensitive, but stick to lowercase).
- Emit exactly one block per review run. Do not emit empty/placeholder blocks while a workflow is still in progress — earlier blocks are tolerated by the parser but pollute operator-facing transcripts.

### Required fields

| Field | Type | Notes |
|-------|------|-------|
| `verdict` | enum | One of `"approved"`, `"changes-requested"`, `"commented"`. **EXACTLY** these strings — case sensitive. Typos (`"approve"`, `"request_changes"`, `"comment"`) cause `cant_do`. |
| `summary` | string | Short prose mirroring the verdict-body `recommend:` line. Include `blockers=N majors=N nits=N — recommend: …` so the dashboard tile reads cleanly. |
| `github_review_id` | integer | The numeric ID from the `gh pr review` response (e.g. `2459200001`). Capture via `gh api .../pulls/{N}/reviews` or `gh pr view --json reviews`. |
| `github_review_url` | string | Full HTTPS URL to the review (`https://github.com/{owner}/{repo}/pull/{N}#pullrequestreview-{id}`). |
| `submitted_at` | string | ISO-8601 timestamp the review was submitted (`2026-05-17T08:15:42Z`). |
| `commit_id` | string | Full 40-char SHA of the head commit reviewed. |
| `findings` | object | `{ blockers: int, majors: int, nits: int }` — aggregated counts, all three keys required even if zero. Per-finding records live in the inline GH comments, not here. |
| `inline_comments` | integer | Count of inline review comments posted as part of this review. |

### Worked example — `changes-requested` (real review with findings)

````
I've completed the full review. Two maintainability issues (majors) and three
nit-level style suggestions surfaced — see inline comments on GitHub. The two
majors block (majors > 0 ⇒ changes-requested), so I'm requesting changes via
`gh pr review --request-changes`.

```json
{
  "verdict": "changes-requested",
  "summary": "verdict: blockers=0 majors=2 nits=3 — recommend: request-changes. Two maintainability concerns (silent catch in pipeline; nullable propagation in adapter) and three style nits (naming, doc-comment alignment, redundant guard).",
  "github_review_id": 2459200002,
  "github_review_url": "https://github.com/the-metafactory/cortex/pull/229#pullrequestreview-2459200002",
  "submitted_at": "2026-05-17T08:22:11Z",
  "commit_id": "d4e5f6a7b8c9012345678901234567890abcdef1",
  "findings": { "blockers": 0, "majors": 2, "nits": 3 },
  "inline_comments": 5
}
```
````

A missing or malformed block becomes `dispatch.task.failed` with `cant_do`, and pilot's review loop stops. Outside cortex the block is harmless; emit it after every posted review.
