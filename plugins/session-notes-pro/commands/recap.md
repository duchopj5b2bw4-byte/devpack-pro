---
description: Write a structured session recap to notes/ from the actual changes and this conversation
argument-hint: "[push]"
allowed-tools: Read, Write, Bash, Grep
---

# Recap

Produce a session note a teammate (or future you) can act on. Sources of truth, in order: this conversation's decisions, `git status` / `git diff` for what actually changed, `git log --oneline -15` for commits already made. Never invent work — if an area is silent, write "none". **If you have no memory of the working session** (fresh agent, new session), open the note with a one-line provenance statement and source every claim from git evidence and repo files — reconstructing a session you didn't witness is fabrication.

Write (or append today's section to) `notes/2026-08-30.md` — create `notes/` if missing — in this structure:

```markdown
## Session — <HH:MM>

**Goal**: what this session was trying to achieve (1 line)

**Shipped**: bullet per change — file/area → what changed → why (link commit hashes)

**Decisions**: decision → reason → alternatives rejected (only decisions with consequences; no decision is also worth recording if it took effort)

**Broken / unfinished**: known issues, TODOs with file:line, flaky things noticed

**Next**: the 1–3 highest-leverage next steps, concrete enough to start
```

With `push`: `git add notes/ && git commit -m "docs: session recap"` and stop before pushing.

End with: the note path, and one line — if the session's original goal was NOT met, say so here; a recap that hides failure is worthless.
