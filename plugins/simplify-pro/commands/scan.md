---
description: Rank complexity hotspots in a repo or path to pick simplification targets before running a full pass
argument-hint: "[path]"
allowed-tools: Read, Grep, Glob, Bash
---

# Scan for simplification targets

Analyze the given path (default: repository root, always excluding `node_modules`, `dist`, `build`, `vendor`, lockfiles, generated files, migrations) and produce a ranked hotspot table. **Do not edit anything** — this overrides the agent workflow's baseline/batch/verify steps; scan is analysis only. If the target is not a git repository, proceed on the explicit path and say so.

For each candidate file, gather cheap signals (Bash for line counts, Grep/Glob for pattern hits; read only what you need):

- LOC and number of exported symbols
- Max block nesting depth (an indent heuristic is fine; state the method)
- Duplication signals: repeated similar lines, copy-pasted error strings, near-identical branches
- AI-slop signals: else-if pyramids, ternaries nested inside ternaries, commented-out code, parameters that are never used, abstractions with exactly one caller, `&&`/`||` chains over 3 conditions, boolean flags with `? true : false`
- Verification coverage: do test files reference this module, and roughly how tightly (exact-string asserts > snapshot > smoke)?

Then output:

| Rank | File | LOC | Nesting | Signals | Test coverage | Risk |

Followed by:
- **Top 3 recommendations** (or fewer when fewer candidates — never pad to three): which files to simplify first and why; rate risk low/medium/high by pin-strength × blast radius
- **No-go files**: generated, vendored, or domain-intrinsic code you skipped, with reasons

End by offering the next step: run `/simplify-pro:simplify <path>` on the top pick (if it is part of the uncommitted diff, recent-changes mode works; in a repo without git, ask the user to confirm the explicit-path scope).
