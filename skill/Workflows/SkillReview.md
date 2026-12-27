# SkillReview

Reviews a skill **by path**, not a pull request, against `../SkillQuality.md` (SK-01 to SK-08), plus `../Confidentiality.md` when its repository is exposed. No `gh pr review`, no verdict block.

- The skill comes as a path, as a name (`~/.claude/skills/` or `.claude/skills/`), or as "this skill" for the current directory. The review covers `SKILL.md`, every file it references, files nothing references, and `arc-manifest.yaml`.
- Exposure is that of the repository that contains the skill. No git repository, no remote or any error counts as exposed; so does an `arc-manifest*.yaml`, even in a private repository.
- Evidence is concrete: the description as written, the line count, the file name. The never-quote rule still holds for confidential values.
- The result lists each category as pass, partial or fail, the activation tier with what would raise it, the findings, and the verdict.

## Activation tier

| Tier | Expected Rate | Characteristics |
|------|--------------|-----------------|
| **Unoptimized** | ~20% | Vague description, no USE WHEN, no examples |
| **Basic** | ~50% | Specific description with USE WHEN patterns |
| **Good** | ~72% | USE WHEN + concrete examples |
| **Excellent** | ~84%+ | USE WHEN + examples + mandatory gates/hooks |

## Verdict

- **Well-built** if all categories pass or partially pass, activation tier is Good or Excellent, and no critical/warning findings
- **Needs-work** if 1-2 categories fail OR activation tier is Basic OR 2+ warning findings
- **Major-gaps** if 3+ categories fail OR activation tier is Unoptimized OR any critical findings
- **Confidentiality criticals are never waivable.** Any confidentiality critical (C1–C6) forces **major-gaps** regardless of quality-category scores, and cannot be reclassified up; it clears only by removal of the offending content or a linked principal-comment URL authorising the exception — never by quoting the value to argue it is safe.
