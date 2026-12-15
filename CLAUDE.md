# Fabrik skills

The public Claude Code plugin that teaches agents to use [Fabrik](https://app.fbrk.cloud): the `fabrik` skill and the MCP server config.

## Sibling repos

Fabrik is three repos. A change in one often needs a change in another.

| Repo | Local path | What it is |
| --- | --- | --- |
| [fabrik-workflows/fabrik](https://github.com/fabrik-workflows/fabrik) (private) | `~/Projects/chain` | The app, MCP server, OAuth server, docs (`apps/docs`) and marketing site. |
| [fabrik-workflows/fabrik-skills](https://github.com/fabrik-workflows/fabrik-skills) | `~/Projects/fabrik-skills` | This repo. |
| [fabrik-workflows/fabrik-cli](https://github.com/fabrik-workflows/fabrik-cli) | `~/Projects/fabrik-cli` | `fabrik`, the CLI (npm `@fbrk/cli`). Every command is an MCP tool call. |

## Rules

- **The app repo is the source of truth.** The rules for keeping this repo in step live in `~/Projects/chain/CLAUDE.md` › Agent skills. Read them before editing.
- **Never guess config field names.** Read them from `~/Projects/chain/packages/engine/src/schemas.ts`.
- **Check recipes against the engine** with `applyOps` and `validateGraph`, as the app's CLAUDE.md describes.
- **Mention the CLI where it helps an agent,** above all for secrets: piping a value into `fabrik env set` keeps it out of the conversation. Only document commands the CLI actually has (`~/Projects/fabrik-cli/README.md`).
- **Release:** bump `version` in `.claude-plugin/plugin.json`, then commit. The repo is public, so ask Adam before pushing.
