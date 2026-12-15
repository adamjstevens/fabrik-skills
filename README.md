# Fabrik skills

A Claude Code plugin for [Fabrik](https://fbrk.cloud), the webhook workflow tool. It gives coding agents two things:

- **The `fabrik` skill.** Answers "when X happens, can we do Y?" and walks the agent through building, testing and shipping the workflow.
- **The Fabrik MCP server** at `https://app.fbrk.cloud/api/mcp`, with 30 tools covering workflows, branches, tests, merges, rollbacks and environment variables.

## Install

In Claude Code:

```
/plugin marketplace add fabrik-workflows/fabrik-skills
/plugin install fabrik@fabrik-skills
```

The first tool call opens Fabrik in the browser. Sign in, pick an organisation and allow access.

MCP server only, without the skill:

```
claude mcp add --transport http fabrik https://app.fbrk.cloud/api/mcp
```

Other agents that support remote MCP servers with OAuth can use the same URL. Fabrik accepts Client ID Metadata Documents and dynamic client registration.

## Optional: the Fabrik CLI

With the [Fabrik CLI](https://github.com/fabrik-workflows/fabrik-cli), an agent that has a shell can set secrets without seeing them. It pipes the value in instead of asking you to paste it:

```
npm install -g @fbrk/cli
fabrik login
```

Without it, the agent sends you a link to enter secret values in the app.

## Try it

- "Can we start a Claude scheduled task when a Linear issue gets created or updated?"
- "Post to #eng in Slack when a PR is merged in our API repo."
- "Why did the last run of the Stripe workflow fail?"

## What the agent can and can't do

- It works on branches and tests there. Merging, rolling back, testing on main, setting Production values, switching actions or deployments on main, rotating a webhook URL and archiving a workflow need your yes in the chat.
- Test runs are real. The skill tells the agent to switch off side effects first.
- It never asks you to paste a secret into the chat. It pipes it into the CLI, or sends you a link.
- It can't manage members, billing or templates.

## Layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   marketplace entry
.mcp.json                         the Fabrik MCP server
skills/fabrik/SKILL.md            when to use it and the build loop
skills/fabrik/references/         feasibility, building, testing, senders, recipes
```

## Licence

MIT
