# DevPack Pro — Claude Code workflow plugins (3 free + Pro bundle)

**English** | [中文](README.md)

The free tier ships 3 complete plugins (rebuilt from the highest-demand open-source concepts, with the guardrails the originals lack — all original prompts, MIT). **Every component in the 10-plugin family went through two rounds of independent fresh-agent testing**; receipts in [docs/receipts/](docs/receipts/).

## Free plugins

| Plugin | Rebuilt from (installs) | Killer improvement |
|---|---|---|
| [simplify-pro](plugins/simplify-pro/) | code-simplifier (340k) | Runs your tests per batch, rolls back failures, reports LOC/nesting deltas (dogfooded: 111→78, nesting 7→2) |
| [session-notes-pro](plugins/session-notes-pro/) | remember (50k) | Zero hooks: /recap + self-contained /handoff |
| [design-pro](plugins/design-pro/) | frontend-design (1.1M) | Anti-slop rules + CJK/Chinese typography |

## Pro bundle ($49, private marketplace)

Unlocks 7 more quality plugins + premium capabilities:

**review-pro** (severity×confidence review) · **debug-pro** (hypothesis tree + root-cause contract) · **test-writer-pro** (behavior-pinning tests + TDD) · **security-review-pro** (OWASP-mapped, exploit scenarios) · **context-pro** (CLAUDE.md auditor) · **commit-pro** (breaking-change detection) · **feature-dev-pro** (plan-approval gate) · **report-pro** (CSV/JSON → daily/weekly reports, zero fabricated numbers) · **ci-gate + team-pack** (CI gate + team conventions)

Purchase grants collaborator access to the private marketplace repo. Landing page: https://duchopj5b2bw4-byte.github.io/devpack-pro/

## Install

```bash
/plugin marketplace add duchopj5b2bw4-byte/devpack-pro
```

## License

Free plugins MIT. Pro bundle is proprietary.
