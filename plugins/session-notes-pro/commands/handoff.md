---
description: Generate a self-contained handoff prompt for a fresh session (or teammate) to continue this work
argument-hint: "[for: <topic>]"
allowed-tools: Read, Bash, Grep
---

# Handoff

Create a handoff so good that a session with **zero memory of this conversation** can continue seamlessly. Output as a fenced block (copy-paste ready into a new session), and offer to also save it to `notes/handoff-<topic>.md`.

Compose from real state only (git diff/log, files read, this conversation):

```markdown
# Handoff: <topic>

**Context**: repo + branch + what this work is and why it exists (2–3 lines)

**State right now**: what is done and verified (with test/command evidence), what is half-done (exact file:line and what remains), what is decided and must not be relitigated (with the reason)

**How to run**: the exact commands to build/test/verify locally

**Watch out**: traps discovered this session — things that look equivalent but aren't, tests that pin non-obvious behavior, config that must not be touched

**Do next**: first concrete step (not "continue working on it")
```

Rules: every claim traceable to real state (a command you ran, a file you read) — no aspirational filler; keep under ~40 lines; the reader must never need this conversation to act.
