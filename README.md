# Dev Digest AI Marketplace

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) with reusable, project-agnostic skills, agents, and MCP servers that can be installed into any project.

**[Browse the catalog →](https://syukpublic.github.io/dev-digest-ai-marketplace/)** — search every plugin, skill, and agent.

## Installation

Add the marketplace in Claude Code:

```
/plugin marketplace add SyukPublic/dev-digest-ai-marketplace
```

Then install a plugin:

```
/plugin install <plugin-name>@dev-digest-ai-marketplace
```

## Available plugins

| Plugin | Description | Category |
| ------ | ----------- | -------- |

_No plugins published yet — the catalog is being bootstrapped._

## Updating

Claude Code caches marketplaces and plugins locally. To pick up new releases:

```
/plugin marketplace update dev-digest-ai-marketplace
/plugin update <plugin-name>@dev-digest-ai-marketplace
```

If a plugin appears stale after an update, uninstall and reinstall it.

## Repository structure

```
.claude-plugin/
  marketplace.json      # marketplace catalog (name: dev-digest-ai-marketplace)
plugins/
  <plugin-name>/        # one directory per plugin (see docs/PLUGIN-GUIDELINES.md)
docs/                   # contributor and maintainer documentation
site/                   # catalog website (GitHub Pages), rebuilt on every push to main
```

## Documentation

- [CONTRIBUTING.md](CONTRIBUTING.md) — how a plugin gets from proposal to pull request
- [docs/PLUGIN-GUIDELINES.md](docs/PLUGIN-GUIDELINES.md) — naming, required structure, manifest fields
- [docs/RELEASES.md](docs/RELEASES.md) — versioning (SemVer), tags, updates, rollback
- [docs/SECURITY.md](docs/SECURITY.md) — security model, secrets policy, incident response

## License

[MIT](LICENSE)
