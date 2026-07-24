# fundoshi-llc Claude Plugins

Common Claude Code plugins for fundoshi-llc.

## Install

```shell
/plugin marketplace add fundoshi-llc/claude-plugins
/plugin install fundoshi-tools@fundoshi-llc
/reload-plugins
```

## Skills

### `fundoshi-tools`

| Skill | Description | Usage |
|-------|-------------|-------|
| `figma-make-migrate` | Migrate Figma Make (Vite + React Router) to Next.js 16 App Router + SSG | `/fundoshi-tools:figma-make-migrate <path>` |
| `nextjs-new` | Scaffold a Next.js 16 App Router + SSG + pnpm project | `/fundoshi-tools:nextjs-new <project-name>` |

## Adding a new skill

Create `plugins/fundoshi-tools/skills/<skill-name>/SKILL.md` and update `marketplace.json` if needed.
