# Lemon Squeezy Listing Copy — DevPack Pro

Ready-to-paste product copy. LS is Merchant of Record (handles VAT/sales tax). Enable **License keys** on the bundle product; warn buyers' receipts show "DevPack Pro". ⚠️ **Never test checkout with a real card — use LS test mode only** (real-card self-tests trigger account bans).

---

## Product 1 — Bundle (main listing)

**Name**: DevPack Pro — 10 Workflow Plugins for Claude Code

**Tagline**: The ten highest-demand Claude Code workflows — rewritten with the guardrails the free ones lack.

**Body**:

Your AI writes code fast. It also writes nested-if pyramids, review noise, band-aid fixes, and commit messages like "update stuff". DevPack Pro is ten focused plugins that fix the ten workflows every Claude Code session touches — each one rebuilt from the highest-demand open-source plugins (300k–1M installs each) with the safety nets they ship without.

**What's inside**:

- **Simplify Pro** — behavior-preserving cleanup that runs your typecheck/lint/tests before and after every batch, auto-reverts on failure, and reports LOC/nesting deltas. (v1.1, battle-tested on a real codebase: 8/8 tests green through every pass, one bad simplification caught and rolled back.)
- **Review Pro** — code review with severity × confidence scoring. Findings under 80% confidence don't pollute the report; every issue ships with a concrete failure scenario, plus a "checked and cleared" list so you know what was verified fine.
- **Commit Pro** — conventional commits with automatic breaking-change detection (`!` + BREAKING CHANGE footer), diff-driven PR bodies with real test plans, and bilingual messages matched to your repo's history.
- **Test Writer Pro** — characterization tests that pin current behavior (suspected bugs flagged, never silently "fixed"), TDD mode, framework autodetect, mutation-minded assertions on error strings and serialized keys.
- **Debug Pro** — root-cause contract: every fix comes with a mechanism explanation, a failing-test-first pin, and an explicit ban on band-aids (empty catches, sleep masks, disabled checks).
- **Security Review Pro** — OWASP-mapped review where every finding needs an exploitable scenario, secrets in git history flagged Critical, dependency red flags read from your lockfiles.
- **Feature Dev Pro** — explorer → architect → implementer pipeline with a hard approval gate: no implementation until you sign off on the tradeoff doc.
- **Context Pro** — audits CLAUDE.md/AGENTS.md against the actual codebase, kills contradictions and bloat, enforces a 150-line token budget, asks before writing.
- **Design Pro** — anti-AI-slop frontend rules (no default purple-gradient card grids), dark mode designed not inverted, full CJK/Chinese typography rules, component state completeness.
- **Session Notes Pro** — zero-setup session recaps and self-contained handoff prompts, every claim traceable to a command that actually ran.

**Who it's for**: developers shipping with AI daily who are tired of re-explaining quality standards every session.

**How it works**: buy → get a license key by email → add our marketplace (`/plugin marketplace add …`) → paste the key. Free updates for 12 months.

**Pricing**: ~~$98~~ **$49** launch price (10 plugins, less than $5 each). Single plugins available at $19 — the bundle pays for itself at three.

**FAQ**:
- *Is this allowed?* Yes — all prompt content is original, MIT-licensed, and works with Claude Code and compatible agents.
- *Refunds?* 14 days, no questions asked — it's markdown; we'd rather have goodwill than $49.
- *Updates?* Ship log is public on GitHub; your key keeps working.

---

## Product 2 — Single exemplar: Simplify Pro ($19)

**Name**: Simplify Pro — verified code cleanup for Claude Code

**Tagline**: Your AI cleans up code. This one proves it didn't break anything.

**Body**:

The most-installed cleanup plugin on the official marketplace (340k+ installs) simplifies code blind — no tests, no verification, no report. Simplify Pro is the same idea rebuilt as an evidence-based pass:

- **Baseline first**: detects your typecheck/lint/test commands and records green before touching anything
- **One file per batch**: every batch re-verified; failures roll back by inverse edit — your uncommitted work is never touched by git commands
- **Behavior contract**: public APIs, error strings, and output formats are off-limits; the behavioral-surface inventory flags anything your tests don't pin
- **Honest report**: LOC and nesting deltas per file, reverted batches, suspected bugs noticed but not fixed, and a "deliberately skipped" list

Dogfooded v1.1 on a real AI-written codebase: 3 files, LOC 111→78, nesting 7→2, 8/8 tests green after every batch — and one plausible-looking bad simplification caught and rolled back by the suite.

*Install*: marketplace add + license key. Works with Claude Code and compatible agents.

---

## Products 3–10 — single-plugin short blurbs ($19 each)

- **Commit Pro** — commits and PRs from the real diff, with breaking-change detection and reviewer-ready test plans.
- **Review Pro** — reviews that verify before reporting: severity × confidence, no noise, "cleared" list included.
- **Test Writer Pro** — tests that pin behavior and survive refactors; TDD mode built in.
- **Debug Pro** — reproduce, hypothesize, explain the mechanism, pin with a test. No band-aids.
- **Security Review Pro** — OWASP-mapped, exploit-scenario-or-it-doesn't-count, secrets-in-history detection.
- **Feature Dev Pro** — explore → architect (approval gate) → implement, with tradeoff docs per feature.
- **Context Pro** — keeps CLAUDE.md/AGENTS.md true, small, and contradiction-free.
- **Design Pro** — professional frontend defaults with full Chinese typography; kills the AI-slop look.
- *(Session Notes Pro can stay free as the funnel top — it showcase's the series' quality.)*

---

## Setup checklist (LS dashboard)

1. Create products (bundle + 9 singles); enable **License keys** (bundle = 1 key unlocking all via marketplace install script)
2. Store branding: logo + "DevPack Pro"; receipt shows your store name
3. Test with **test mode** cards only — never a real card
4. Optional webhook: key-issuance → email automation
5. Payouts: PayPal or Payoneer (US receiving account) → domestic bank, ~1–2 business days
6. Link `store/` URLs from GitHub READMEs — free tier on GitHub, paid on LS
