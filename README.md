# fundoshi-llc Claude Plugins

fundoshi-llcで共通利用するClaude Codeプラグイン集です。

## インストール

```shell
/plugin marketplace add fundoshi-llc/claude-plugins
/plugin install fundoshi-tools@fundoshi-llc
/reload-plugins
```

## スキル一覧

### `fundoshi-tools`

| スキル | 説明 | 使い方 |
|--------|------|--------|
| `figma-make-migrate` | Figma Make (Vite + React Router) を Next.js 16 App Router + SSG へ移行 | `/fundoshi-tools:figma-make-migrate <path>` |

## 開発

新しいスキルを追加する場合：

```
plugins/fundoshi-tools/skills/<skill-name>/SKILL.md
```

を作成し、`marketplace.json` を更新してください。
