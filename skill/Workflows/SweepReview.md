# SweepReview

The `--fix` mode. Every finding ends fixed or justified, the fixes are pushed to the PR branch, and the PR is handed back **ready for re-review**. The autonomous-work loop calls it per slice; compass `sops/pr-review.md` points here.

**A sweep never approves its own work.** No `gh pr review`, no verdict block. The next review decides.

- The findings are the unresolved review comments and requested changes. Add a fresh review when there are none, or when the head has commits that no review has covered:
  ```bash
  gh pr view {N} --repo {owner/repo} --json reviews,comments
  gh api repos/{owner}/{repo}/pulls/{N}/comments
  ```
- One reply per finding, with its outcome: what changed and where, or the technical reason it stands.
- Confidentiality applies as in any review: a fix can introduce a leak, and a reply or commit message can repeat one. Cite category and `file:line` only.
- One summary comment closes the sweep: counts fixed and justified, one line per finding, "ready for re-review".

## The Bar

The fix-or-justify contract is **A-or-B only** — there is no third outcome.

- **Outcome A — Fix.** The default. Make the change. **Every nit defaults to A**:
  if a finding is a `suggestion`/`nit`, fix it rather than argue it — justifying a
  nit costs more than fixing it and stalls the loop.
- **Outcome B — Justify.** Permitted only with a **specific technical
  justification** — a concrete claim about why the code is correct as written
  (an invariant the finding missed, a measured trade-off, a false-positive with
  the reason it is false). "Working as intended", "style preference", "later", or
  "I disagree" are **not** justifications. A vague or hand-waved Outcome B is not
  a valid outcome — resolve it as A.
- **No hedge, no defer, no third option.** There is no "acknowledged", no
  "will follow up", no "non-blocking so leaving it". A finding is not resolved
  until it is A or B.

### Confidentiality is not Outcome-B justifiable

A confidentiality **critical** (C1–C6) is **NOT** Outcome-B justifiable. It closes
**only** by:

- **Outcome-A removal** of the offending content from the diff, **or**
- a **linked principal-comment URL** authorising the exception in the private
  control plane.

It **never** closes by a justification reply, and **never** by quoting the value
to argue it is safe. Rule 0 (never-quote) applies to every reply about it. This
mirrors the non-waivable carve-out in `Confidentiality.md` → "Verdict impact" and
compass `sops/pr-review.md` → "Severity → Verdict": a confidentiality critical is
never waivable in report mode, and it is not "justify"-able in sweep mode either.
