# claude-patterns

A Claude Code plugin marketplace of design patterns I have verified myself.

This repository only holds the catalog (`.claude-plugin/marketplace.json`). Each pattern's skill and reference implementation live in their own repository.

| plugin | What it does | Repository |
|---|---|---|
| `azure-easy-auth-google` | 4-layer Google-account allowlist auth for Azure Container Apps | [SzTk/azure-easy-auth-google-template](https://github.com/SzTk/azure-easy-auth-google-template) |
| `fastapi-pyo3` | Write CPU-heavy parts of a FastAPI backend in Rust (PyO3 + maturin), built with uv and a two-stage Docker image | [SzTk/fastapi-pyo3-template](https://github.com/SzTk/fastapi-pyo3-template) |

## Install

In Claude Code:

```
/plugin marketplace add SzTk/claude-patterns
/plugin install azure-easy-auth-google@claude-patterns
/plugin install fastapi-pyo3@claude-patterns
```

Or put this in `~/.claude/settings.json` so new environments get them automatically:

```json
{
  "extraKnownMarketplaces": {
    "claude-patterns": {
      "source": { "source": "github", "repo": "SzTk/claude-patterns" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "azure-easy-auth-google@claude-patterns": true,
    "fastapi-pyo3@claude-patterns": true
  }
}
```

## Updating

- In the pattern's repository, bump `version` in `.claude-plugin/plugin.json` and push.
- In each environment, run `/plugin marketplace update claude-patterns` (automatic with `autoUpdate: true`).

## Adding a pattern

1. In the pattern's repository, add `.claude-plugin/plugin.json` and `skills/<name>/SKILL.md`. Write the skill in English; add a few Japanese trigger phrases to its `description`.
2. Add an entry to `plugins` in this repository's `marketplace.json`. Do not set `version` here; it is managed in plugin.json.
   - Write `source` as `{ "source": "url", "url": "https://github.com/<owner>/<repo>.git" }`. With `{ "source": "github", "repo": ... }`, Claude Code tries to clone over SSH, which fails on machines without an SSH key or github.com host key (machines that only use `gh auth login`).
3. Make `claude plugin validate .` pass.

## License

MIT-0
