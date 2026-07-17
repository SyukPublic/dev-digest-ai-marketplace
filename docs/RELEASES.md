# Releases

## Versioning model

- Every plugin carries an explicit **SemVer** `version` in its `.claude-plugin/plugin.json`. This is the **only** place a version lives — never duplicate it in the marketplace entry (the manifest silently wins, and duplication only causes drift).
- **A release does not exist without a version bump.** Claude Code delivers updates to users only when the manifest version changes; pushing commits without a bump ships nothing to existing users.
- SemVer semantics for plugins:
  - **MAJOR** — breaking changes: removed or renamed skills/commands, changed hook behavior users may depend on.
  - **MINOR** — new skills, agents, commands, or capabilities; backward compatible.
  - **PATCH** — fixes and internal changes with no interface impact.
- The marketplace-level `version` in `marketplace.json` is informational; bump it on structural catalog changes (plugins added/removed/renamed).

## Release procedure

1. The PR includes: the change itself, a `version` bump in the plugin's `plugin.json`, and a `CHANGELOG.md` entry for that version.
2. CI is green and a code owner (see [CODEOWNERS](../CODEOWNERS)) has approved. Only code owners merge to `main` — merging to `main` **is** the release.
3. After merge, tag the commit per plugin: `<plugin-name>-vX.Y.Z` (e.g. `code-review-v1.2.0`), optionally with a GitHub Release carrying the changelog entry. Tags exist for humans, auditability, and rollback reference — Claude Code itself tracks `main`, not tags.

Recommended (not yet enforced): protect `main` with a GitHub ruleset requiring code-owner review, and protect `*-v*` tags so only release owners can create them. Note for a solo maintainer: with "Require review from Code Owners" enabled, your own PRs need an admin bypass, since an author's approval does not count.

## How users receive updates

```
/plugin marketplace update dev-digest-ai-marketplace
/plugin update <plugin-name>@dev-digest-ai-marketplace
```

Claude Code caches plugins in `~/.claude/plugins/cache`; stale caches after updates are a known issue — the workaround is uninstall/reinstall. Document user-facing breaking changes prominently in the changelog.

## Rollback: roll forward only

Never delete, reuse, or decrease a published version. To undo a bad release `X.Y.Z`:

1. `git revert` the offending commit(s) on `main`.
2. Release the result as a **new patch version**, even though its content matches the previous good release.
3. Tag it and add a changelog entry like any release ("reverts X.Y.Z").

Downgrades are not reliably delivered to users, and a deleted tag or version leaves installs in an inconsistent state — rolling forward is the only dependable path. For a security-driven rollback, also follow the incident response in [SECURITY.md](SECURITY.md).
