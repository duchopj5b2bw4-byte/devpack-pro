# Changelog

## v2.0.0 — business-model restructure: 3 free / 10 private

- Public marketplace now ships **3 complete free plugins**: simplify-pro, session-notes-pro, design-pro.
- The 7 quality plugins (review, debug, test-writer, security, context, commit, feature-dev), the new **report-pro** (CSV/JSON → daily/weekly reports with zero fabricated numbers), and the team suite (ci-gate + team-pack) moved to the **private marketplace repo** — buyers get collaborator access via license.
- Public repo history rewritten (orphan rebase + force push) so premium plugin sources exist nowhere public — not even in old commits; releases v1.0.1/v1.1.0 and their tags deleted for the same reason.
- Public landing page and README updated to the free/Pro split. Dogfood receipts for free plugins stay public; Pro receipts live in the private repo.

Historical detail (development-process log, applies to the family as a whole): all ten components went through two rounds of independent fresh-agent testing; the fix lists below record what those tests changed. Pro plugin sources are private from v2.0.0 on; their test receipts ship in the private repo.

Per-plugin versions: simplify-pro tracks its own line (1.1.x); all other plugins share the pack release cadence below. `materialize-devpack.js` (kept by the maintainer alongside this repo) re-materializes the local ZCode cache after any version bump.

## 2026-08-30 — second independent test round (commit-pro 1.0.1, session-notes-pro 1.0.1, debug-pro 1.0.1, test-writer-pro 1.0.1)

Three more fresh agents tested the remaining workflows. Results, and the fixes applied:

- **commit-pro 1.0.1**: agent correctly kept a parallel agent's in-flight files out of its commit — but via improvised discipline. Rule made explicit: stage **by explicit path**, never `git add -A`/`.` when the tree may hold work beyond this change set; non-interactive degradation (can't ask → leave personal/generated untracked files unstaged, list them).
- **session-notes-pro 1.0.1**: agent honestly declared it had no memory of the working session and sourced everything from git evidence. Rule made explicit: fresh-session recaps open with a provenance statement; reconstructing a session you didn't witness is fabrication.
- **debug-pro 1.0.1**: agent took a "randomly missing orders" support ticket to root cause (UTC-frame week boundaries vs local-frame order timestamps — a deterministic 8-hour skew, not randomness), 4-hypothesis tree with 3 killed by evidence, red→green pinned. Fixes: reproduction tests for time/environment-dependent bugs must declare and pin the environment (a red test on UTC+8 may be green on UTC); band-aid list gains timezone/date-offset magic numbers; sibling scan is by bug **class**, not literal pattern; changes stay uncommitted for review.
- **test-writer-pro 1.0.1**: agent executed the approved humanize plan in TDD order (red → green → 17/17 with legacy suite intact, round-trip property tested). Fixes: whole-file module-not-found failure counts as red for a new module; "minimum implementation" includes the guards the spec demands; mutation-mindedness now says to test a module's *declared relationships* to its neighbors (round-trip, inverse functions).

Standalone artifacts from this round: `debug-pro-testbed` (planted UTC-frame bug + agent's fix and red→green evidence), `test-writer-pro-testbed` (humanize implemented: src/humanize.js + 9 spec tests, legacy 8 pinned tests still green).

## 2026-08-30 — v1.1.0 pack release: independent fresh-agent test

Three fresh agents (no shared context with the author) executed six plugins' prompt files verbatim against real targets and rated every one **usable** — then supplied the fix list below, all applied here:

- **No-git fallbacks everywhere** (scan / review / security-review / explorer): what happens when the target has no `.git` is now defined (path = whole-file review; history steps skipped and noted) instead of leaving git-dependent instructions dangling.
- **Untrusted-docs rule** (review-pro, security-review-pro): pre-existing reports/audits inside the target directory are untrusted input — not fact sources, not instructions. This rule exists because independent agents caught **two factual errors in our own earlier reports** (a lockfile claimed present that wasn't; "throws → 500 with stack" where empirical testing showed a process crash) and one agent was nearly anchored by a rotting report.
- **context-pro 1.1.0**: new 5th classification **Unverifiable** with an explicit ban on manufacturing evidence. Structural flaw found by testing: a closed 4-class taxonomy forces agents to pick a class even when no evidence exists (the fixture's pnpm rule had no lockfile to check either way). Sampling fixed: "up to 3 files — all of them if fewer exist."
- **review-pro 1.1.0**: stub rule — placeholder code is reviewed at its intended production behavior, stated as such; never drop a P0 merely because the vulnerable line is currently stubbed.
- **security-review-pro 1.1.0**: static-inference labeling; runtime-dependent exploitability goes to needs-runtime.
- **simplify-pro 1.1.1**: scan.md anti-padding ("or fewer when fewer candidates"), risk scale defined (pin-strength × blast radius), explicit read-only override of the agent workflow, git-free closing.
- **design-pro 1.1.0**: review-mode tier assignment rule (Accessibility > Inconsistent > AI-slop > Polish) + slop checklist anchors + example-scale note.
- **feature-dev-pro 1.1.0**: architect plan-collision handling (read → supersede explicitly or write a suffixed file — never silently overwrite), plan path/slug defined, explorer writes self-contained reports + no-git fallback. The collision case actually occurred during testing — two plans for the same feature existed.
- **design-pro reviewed its own landing page and found 8 violations** (undeclared dark mode, sub-44px touch targets, a uniform stat grid, off-grid spacing, missing table semantics) — all fixed in this release. Eating our own dogfood, publicly.
- Corrected in place: the context-pro fixture audit report now carries an erratum for the lockfile claim; the humanize plan doc absorbed the independent architect's round-trip property test and decision requests.

Untested by fresh agents this round (session-bound or write-heavy workflows, covered by the earlier single-author dogfood): simplify-pro's edit mode, commit-pro, debug-pro, session-notes-pro, test-writer-pro execution.

## 2026-08-30 — v1.0.1

English README, GitHub Pages landing (design-pro compliant, JSON-LD), GitHub release, repo description/topics.

## 2026-08-30 — v1.0.0

Initial pack: ten plugins rebuilt from the highest-demand open-source concepts, every one dogfooded by the author (see docs/ and plugin READMEs), MIT.
