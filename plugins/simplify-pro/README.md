# simplify-pro

Behavior-preserving code simplification with verification. Dogfooded v1.1 — full history in the standalone repo's CHANGELOG.

An enhanced take on the "code-simplifier" concept (340k+ installs on the official marketplace): every simplification batch is verified against the project's own typecheck/lint/tests, failures are auto-reverted via inverse edits, and the run ends with a before/after metrics report (LOC, max nesting) plus "untested behavioral surface" and "deliberately skipped" lists.

## Components

- `agents/simplify-pro.md` — the refactoring agent (rules, do/don't lists, inventory-verify-then-report workflow)
- `commands/simplify.md` — `/simplify-pro:simplify [path|all|dry]` with scope resolution
- `commands/scan.md` — `/simplify-pro:scan [path]` ranks complexity hotspots (no edits)

## Modes

| Invocation | Scope |
|---|---|
| `/simplify-pro:simplify` | Recent session changes / uncommitted diff (default) |
| `/simplify-pro:simplify src/utils` | A specific path |
| `/simplify-pro:simplify all` | Whole repo, after explicit user confirmation |
| `/simplify-pro:simplify dry` | Report and proposals only, no edits |
