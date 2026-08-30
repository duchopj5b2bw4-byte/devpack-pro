# Contributing to DevPack Pro

Thanks for looking under the hood — the prompts ARE the source code here.

## Ground rules

1. **Original content only.** Plugin prompts must be written from scratch. Rebuilding a concept from another open-source plugin is fine (and encouraged — credit it in the plugin README); copying its text is not.
2. **Dogfood before you ship.** Every plugin change needs a run on real code with behavior-pinning tests. Put the receipts (report, red→green, metrics) in the PR description. No dogfood = no merge, including for maintainer changes.
3. **Behavior preservation is the bar.** If your plugin edits code, it must verify: baseline checks before, after every batch, rollback by inverse edit. Never `git checkout/reset/stash` on user work.
4. **Report format is part of the contract.** Plugins that produce reports (simplify, review, security, debug, context) must keep the honest sections: reverted batches / untested surface / deliberately skipped. Removing them fails review.

## Adding a plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json` (name must match `^[a-z0-9][a-z0-9._-]{0,127}$`) and its components (`agents/`, `commands/`, or `skills/`).
2. Register it in `.claude-plugin/marketplace.json`.
3. Add a README with: what it rebuilds from, the improvement wedge, usage.
4. Include the dogfood evidence in the PR.

## Local install / update (maintainer)

Run `materialize-devpack.js` (kept next to this repo in the workspace) after bumping versions — it re-materializes the plugin cache for local testing. Bump the version in `plugin.json` + `marketplace.json` together.
