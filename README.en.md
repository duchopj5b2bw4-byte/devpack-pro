# DevPack Pro — 10 Workflow Plugins for Claude Code

**English** | [中文](README.md)

The ten highest-demand Claude Code workflows — rewritten with the guardrails the free plugins lack. Every single one was dogfooded on real code before release; the numbers below are from those runs.

## Why

AI-generated code ships fast and breaks quietly: "cleanup" passes that fail tests, code reviews full of false positives, band-aid bug fixes, a CLAUDE.md that lies to every session. Each plugin in this pack fixes one of those workflows — and proves its work.

## The pack

| # | Plugin | Rebuilt from (installs) | Killer improvement |
|---|---|---|---|
| 1 | [simplify-pro](plugins/simplify-pro/) | code-simplifier (340k) | Runs your tests before/after every batch, auto-reverts failures, reports LOC/nesting deltas — v1.1 dogfooded |
| 2 | [commit-pro](plugins/commit-pro/) | commit-commands (170k) | Breaking-change detection, diff-driven PR bodies, language matched to repo history |
| 3 | [review-pro](plugins/review-pro/) | code-review (430k) | Severity × confidence scoring; findings under 80% don't ship; "checked and cleared" list |
| 4 | [context-pro](plugins/context-pro/) | claude-md-management (280k) | Verifies every instruction against the code; 150-line token budget; asks before writing |
| 5 | [design-pro](plugins/design-pro/) | frontend-design (1.1M) | Anti-slop rules + full CJK/Chinese typography + component state completeness |
| 6 | [feature-dev-pro](plugins/feature-dev-pro/) | feature-dev (250k) | Explorer → architect (hard approval gate) → implementer; no code before plan sign-off |
| 7 | [security-review-pro](plugins/security-review-pro/) | security-guidance (240k) | Every finding needs an exploitable scenario; secrets-in-history = Critical |
| 8 | [session-notes-pro](plugins/session-notes-pro/) | remember (50k) | Zero hooks: /recap + self-contained /handoff, every claim traceable |
| 9 | [test-writer-pro](plugins/test-writer-pro/) | testing demand (Playwright 180k) | Characterization tests pin current behavior; suspected bugs flagged, never silently fixed |
| 10 | [debug-pro](plugins/debug-pro/) | Superpowers suite (480k) | Root-cause contract: mechanism + red→green test; band-aids explicitly banned |

**Dogfood receipts**: billing module LOC 111→78 / nesting 7→2 with 8/8 tests green every batch; a planted-real gift-receipt bug caught independently by two plugins; a timezone-boundary bug taken red→green with hypothesis tree; security audit of a 30-line server found 2 Critical + 1 High with exploit scenarios; a CLAUDE.md audited to 11% accuracy. Reports ship in the repo docs.

## Install

```bash
/plugin marketplace add duchopj5b2bw4-byte/devpack-pro
/plugin install simplify-pro@devpack-pro   # or any single plugin
```

## Pricing

- **Free & open source (MIT)** — full plugins, no crippleware
- **Pro bundle $49** — team convention packs + CI gate integration, delivered as a private marketplace repo
- Singles $19 — [Lemon Squeezy store](#) *(link after launch)*

## License & provenance

MIT. All prompt content is original; each plugin README credits the open-source concept it rebuilds on. No upstream text was copied.
