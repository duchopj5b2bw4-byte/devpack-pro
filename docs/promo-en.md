# English distribution pack (Reddit / dev.to / X thread)

> Publish order: dev.to article first (canonical URL), then Reddit cross-link with dev.to as context, then the X thread pointing at dev.to. All numbers are real — see docs/ reports.

---

## 1. Reddit post — r/ClaudeCode

**Title**: I rewrote the 10 most-installed Claude Code plugins with verification guardrails — then dogfooded every single one

**Body**:

The official marketplace's most-installed plugins have a common shape: great workflows, zero verification. The 340k-install code-simplifier cleans up code blind — no tests, no baseline, no report. Review plugins drown you in sub-50%-confidence findings. Debug helpers will happily catch-and-suppress.

So I rebuilt the ten workflows I use daily (simplifier, code review, debug, test-writing, security review, commits, CLAUDE.md maintenance, feature planning, frontend design, session notes), each with the guardrail the original lacks — and then ran every one on real code before calling it done. Some receipts:

- **Simplifier**: billing module LOC 111→78, max nesting 7→2, and the suite stayed green after every single-file batch. I also planted a plausible-but-wrong "simplification" (rules-table rewrite); the pinned tests caught it and the batch rolled back by inverse edit. That's the whole point — prove it didn't break.
- **Review**: flagged a P1 in my own fixture: a gift receipt that prints unit prices while claiming "No prices shown on gift receipts." Every finding must state who-sends-what-breaks; findings under 80% confidence go to a separate section, and there's a "checked and cleared" list so you can see what was verified fine.
- **Debug**: a daily-report boundary bug (inclusive upper bound swallowed next-day midnight orders) taken red → hypothesis tree → one-line fix → green, with a sibling scan. Empty catches and sleep-masks are explicitly banned in the prompt.
- **Test-writer**: characterization mode pins *current* behavior — including three suspected bugs (`formatBytes(true)` → "1 B", `"-1h"` losing its sign, `"1,5h"` parsing as 300 minutes). It pins and annotates; it never silently "fixes" behavior.
- **Context maintenance**: audited a realistic CLAUDE.md to **11% accuracy** — two commands that don't exist, two conventions contradicted by the lockfile. Every line verified against the actual repo before classification.

Repo (MIT, all prompt content original — each README credits the concept it rebuilds on, no upstream text copied):
github.com/duchopj5b2bw4-byte/devpack-pro

Install: `/plugin marketplace add duchopj5b2bw4-byte/devpack-pro`

There's a paid tier (team convention packs + a CI gate) because I'd rather sell to teams than cripple the free version. Roast the prompts — that's the feedback I actually want.

---

## 2. dev.to article

**Title**: I Rewrote the 10 Most-Installed Claude Code Plugins — Here's What Verification Adds

**Cover tagline**: "A simplifier that runs your tests. A reviewer that verifies before reporting. A debugger that bans band-aids."

**Body structure** (write ~900 words):

1. **Hook**: The marketplace's top plugins validated the demand, then stopped at generation. Generation without verification is how AI code got its reputation. (2–3 sentences each: blind simplifier, noisy reviewer, band-aid debugger.)
2. **The thesis**: every workflow gets a verification contract. Examples: simplifier = baseline checks + per-batch verification + inverse-edit rollback; reviewer = confidence threshold + mandatory failure scenario; debugger = mechanism paragraph + failing test before fix; test-writer = pin behavior, never silently change it.
3. **The dogfood receipts** (same five numbers as Reddit, each with the mechanism, not just the result).
4. **What the plugins deliberately don't do**: no auto-fixing suspected bugs, no scope expansion, no git state changes, no findings without scenarios. Constraints are the product.
5. **Install + repo link.**
6. **Honest section**: 10/10 dogfooded, receipts in the repo; paid tier exists, free is complete.
7. **Invite**: "The prompts are the source code — read them, roast them."

---

## 3. X thread (5 posts)

**1/5**
The 10 most-installed Claude Code plugins all share one gap: generation without verification. So I rebuilt all ten with guardrails — and dogfooded every one on real code. Thread with receipts 🧵

**2/5**
The simplifier (340k installs) cleans code blind. Mine runs your typecheck/lint/tests before and after every batch, rolls back failures by inverse edit, and reports LOC/nesting deltas.
Real run: LOC 111→78, nesting 7→2, tests green every batch.

**3/5**
Code review plugins drown you in sub-50% confidence nitpicks. Mine: findings need a concrete failure scenario, <80% confidence goes to a separate section, and a "checked and cleared" list shows what was verified fine.
It caught a real bug in my own fixture. 11% CLAUDE.md accuracy too.

**4/5**
Debug plugins love band-aids (empty catches, sleep masks). Mine ships a contract: mechanism paragraph + failing-test-first + no symptom suppression. Test-writer pins current behavior including suspected bugs — flagged, never silently "fixed".

**5/5**
All 10 plugins (also commits, security review, feature planning, frontend design, session notes): MIT, open source, original prompts.
`/plugin marketplace add duchopj5b2bw4-byte/devpack-pro`
github.com/duchopj5b2bw4-byte/devpack-pro
