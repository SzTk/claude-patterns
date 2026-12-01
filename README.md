# claude-patterns

Claude Code 用の、自分で検証した設計パターンの目録（plugin marketplace）。

このリポジトリには一覧（`.claude-plugin/marketplace.json`）しかない。各パターンの Skill と参照実装は、それぞれのリポジトリにある。

| plugin | 内容 | リポジトリ |
|---|---|---|
| `azure-easy-auth-google` | Azure Container Apps に Google アカウントの許可リスト付き4層認証を入れる | [SzTk/azure-easy-auth-google-template](https://github.com/SzTk/azure-easy-auth-google-template) |

## インストール

Claude Code の中で:

```
/plugin marketplace add SzTk/claude-patterns
/plugin install azure-easy-auth-google@claude-patterns
```

`~/.claude/settings.json` に書いておけば、新しい環境でも自動で入る:

```json
{
  "extraKnownMarketplaces": {
    "claude-patterns": {
      "source": { "source": "github", "repo": "SzTk/claude-patterns" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "azure-easy-auth-google@claude-patterns": true
  }
}
```

## 更新

- 各パターンのリポジトリで `.claude-plugin/plugin.json` の `version` を上げて push する。
- 各環境では `/plugin marketplace update claude-patterns`（`autoUpdate: true` なら自動）。

## パターンを追加する

1. パターンのリポジトリに `.claude-plugin/plugin.json` と `skills/<name>/SKILL.md` を追加する。
2. このリポジトリの `marketplace.json` の `plugins` に1件追加する（`version` は書かない。plugin.json 側で管理する）。
   - `source` は `{ "source": "url", "url": "https://github.com/<owner>/<repo>.git" }` で書く。`{ "source": "github", "repo": ... }` だと Claude Code が SSH で clone しようとし、SSH 鍵や github.com のホスト鍵がない環境（`gh auth login` だけの環境）でインストールに失敗する。
3. `claude plugin validate .` を通す。
