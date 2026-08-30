---
description: Simplify recently-changed code (or a given path) without changing behavior, verified by the project's own checks
argument-hint: "[path] [all] [dry]"
allowed-tools: Task, Read, Grep, Glob, Bash
---

# Simplify

Delegate to the `simplify-pro` agent with the resolved scope, then surface its final report (table + verification + skipped sections) to the user verbatim.

## Scope resolution for $ARGUMENTS

- **empty** → recent changes only: the current session's edits, or the uncommitted diff (`git status` / `git diff`). This is the default and safest mode.
- **a path** (file or directory) → limit the pass to that path. Behavior-preserving rules still apply.
- **all** → the whole repository. Before dispatching, confirm with the user: state roughly how many files qualify (exclude `node_modules`, `dist`, `build`, `vendor`, lockfiles, generated code, migrations) and get an explicit go-ahead.
- **dry** → analysis only. The agent must not edit anything; it produces the report table plus a concrete list of proposed changes instead.

Compose the dispatch prompt explicitly, e.g. "Simplify scope: <resolved scope>. Mode: <default|dry>." If the `simplify-pro` agent is unavailable, perform the same workflow directly, following the agent's rules: behavior-preserving, project conventions first, baseline checks before edits, verify after each batch, revert on failure, end with the full report.
