# Sentry issue → triage agent → Slack

"When Sentry opens a new issue, can an AI find the cause and the matching Linear ticket, then tell the team?" Yes. Sentry sends a webhook, an agent-mode LLM call reads Sentry and Linear through connectors, and an HTTP action posts its answer to Slack.

```
sentry (listener) → triage (llm, agent) → post_to_slack (http)
```

## What the person sets up

1. **Connectors.** In Fabrik › Connectors, add Sentry (`https://mcp.sentry.dev/mcp`) and Linear (`https://mcp.linear.app/mcp`), both with OAuth. Then `list_connectors` gives their IDs. You can't add them yourself; send the person the `addConnector` link.
2. **Sentry webhook.** Settings › Developer Settings › New Internal Integration. Webhook URL: the listener URL. Turn on Alert Rule Action or the `issue` resource. Copy the Client Secret.
3. **Slack.** An incoming webhook for the channel.

## Env vars

| Key | Secret | Value |
| - | - | - |
| `SENTRY_TRIAGE_CLIENT_SECRET` | yes | The integration's Client Secret |
| `ANTHROPIC_API_KEY` | yes | The org's Anthropic key, shared by every workflow |
| `SENTRY_TRIAGE_SLACK_URL` | yes | The incoming webhook URL |

Set the secrets as SKILL.md › Secret values describes: pipe them into `fabrik env set` if you can, or send the `set_env_var` link.

## edit_graph ops

Replace `con_sentry` and `con_linear` with the IDs from `list_connectors`.

```json
[
  { "op": "add_action", "type": "listener", "name": "Sentry",
    "config": {
      "signature": { "header": "sentry-hook-signature", "algorithm": "sha256", "encoding": "hex", "secretEnv": "SENTRY_TRIAGE_CLIENT_SECRET" },
      "conditions": { "kind": "group", "combinator": "and", "items": [
        { "kind": "check", "left": "{{ sentry.headers.sentry_hook_resource }}", "operator": "eq", "right": "issue" },
        { "kind": "check", "left": "{{ sentry.body.action }}", "operator": "eq", "right": "created" } ] } } },
  { "op": "add_action", "type": "llm", "name": "Triage", "after": "sentry",
    "config": {
      "provider": "anthropic", "model": "claude-sonnet-5-5", "apiKeyEnv": "ANTHROPIC_API_KEY",
      "system": "You triage new Sentry issues for the on-call engineer. Read the issue and its latest event in Sentry, then search Linear for an open ticket about the same problem. Don't change anything. Be brief.",
      "prompt": "New Sentry issue {{ sentry.body.data.issue.shortId }}: {{ sentry.body.data.issue.title }}\n{{ sentry.body.data.issue.web_url }}",
      "output": { "mode": "json", "schema": {
        "type": "object",
        "properties": {
          "cause": { "type": "string", "description": "The likely cause in one or two sentences." },
          "linear_url": { "type": "string", "description": "The matching Linear issue URL, or empty." } },
        "required": ["cause", "linear_url"] } },
      "agent": {
        "tools": [ { "connectorId": "con_sentry", "access": "read" }, { "connectorId": "con_linear", "access": "read" } ],
        "maxTurns": 8 } } },
  { "op": "add_action", "type": "http", "name": "Post to Slack", "after": "triage",
    "config": {
      "method": "POST",
      "url": "{{ env.SENTRY_TRIAGE_SLACK_URL }}",
      "body": { "mode": "json", "template": {
        "text": "*{{ sentry.body.data.issue.shortId }}* {{ sentry.body.data.issue.title }}\n{{ triage.cause }}{% if triage.linear_url != \"\" %}\nLinear: {{ triage.linear_url }}{% endif %}" } } } }
]
```

Check field names against `get_reference` topics `actions` and `agents` before sending. Check payload paths against a real Sentry event with `get_event`.

## Notes

- **Access stays at Read.** The agent only looks things up. To have it comment on the Linear ticket, set Linear to `read_write` and say so in the system prompt.
- **Cost.** Each turn is one billable action, so `maxTurns: 8` caps a run at 8 for the agent plus the listener and the Slack post. The last turn has no tools, so the agent always answers.
- **Debugging.** `get_event` on `triage` shows `agent.turns[]`: each tool call, its input and its result. If the agent stops with `stop_reason: "max_turns"`, tighten the prompt or raise the limit.

## Test

1. Switch `post_to_slack` off.
2. `send_test_request` with a Sentry issue payload (`action: "created"`, `data.issue` with `shortId`, `title` and `web_url` of a real issue) and the `sentry-hook-resource: issue` header.
3. Read `triage`'s output and turns. Then switch `post_to_slack` on, with the person's go-ahead.
