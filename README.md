# team-marketplace

A private Claude Code plugin marketplace for a 50-engineer team. Ships three reference plugins (`deploy-checklist`, `pr-review-rules`, `security-scan`) that standardize how the team deploys services, reviews pull requests, and scans branches for security issues before push. Use this repo as the single source of truth for shared Claude Code automation.

## Subscribe

Add this marketplace to your Claude Code instance:

```
/plugin marketplace add your-org/team-marketplace
```

To pin the marketplace at the project level (so every contributor in this repo gets it automatically), commit `.claude/settings.json` with:

```json
{
  "extraKnownMarketplaces": {
    "team-marketplace": {
      "source": { "source": "github", "repo": "your-org/team-marketplace" }
    }
  }
}
```

## Install a plugin

```
/plugin install deploy-checklist@team-marketplace
/plugin install pr-review-rules@team-marketplace
/plugin install security-scan@team-marketplace
```

## Update flow

Each plugin is versioned and tagged on its own (`<plugin>--v<version>`).

- Maintainers bump `version` in `plugins/<plugin>/.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json`, merge to `main`, then tag from the marketplace root:

```
claude plugin tag ./plugins/<plugin> --push
```

- The tag triggers `.github/workflows/release-notes.yml`: it validates the plugins, drafts a `CHANGELOG.md` entry for that plugin (as a PR) and a draft GitHub Release.
- Consumers update with `claude plugin update <plugin>@team-marketplace`, or **Update marketplace** in the `/plugin` Marketplaces tab.

## Contribute

1. Read [SECURITY.md](./SECURITY.md) before opening a PR — every plugin runs with full user privileges, review accordingly.
2. Use conventional-commit prefixes (`feat:`, `fix:`, ...); the release pipeline turns them into the [CHANGELOG.md](./CHANGELOG.md) entry.
3. CI validates every plugin on every PR via `.github/workflows/validate-plugins.yml`.
4. Get the named maintainer-approver of the affected plugin to review: `deploy-checklist` and `pr-review-rules` → @platform-team, `security-scan` → @acme/security-team.

Test push 2026-12-22
