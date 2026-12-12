# Feasibility

## The shape Fabrik runs

```
webhook listener → [liquid transform | condition | llm call]* → http request(s)
```

- **Triggers:** incoming HTTP requests only. Each listener has its own URL, `https://webhooks.fbrk.cloud/<org>/<wh_…>`. A workflow can have several listeners.
- **Steps:** Liquid transforms (reshape to text or JSON), conditions (deterministic checks or an LLM yes/no), LLM calls (Anthropic or Google, with the org's own key, text or JSON-schema output; in agent mode they call connector tools in a loop) and HTTP requests (any method, JSON, form or raw body, Bearer, Basic or custom-header auth).
- **Flow:** a DAG. Paths fan out and run in parallel. Conditions route on `true` and `false`. There is no join, loop or wait.
- **Cost:** $0.40 per 1,000 actions after 2,500 free each month. Every action that runs counts once, whatever its type, so a listener → Liquid → HTTP Request workflow is 3 actions per request. Free: retries, disabled actions, and requests that never run (filtered, duplicate, rejected, rate-limited, unpaid). LLM Calls use the organisation's own key, so the provider bills those tokens directly. An agent-mode LLM call counts once per turn (each model request), up to Max turns (at most 100).

## Yes, with notes

| Want | How |
| - | - |
| React only to some events | Listener conditions on the payload or headers. Filtered requests are logged, nothing runs. |
| Only react to a specific change ("when the status changes to Done") | Condition on the new value and on the sender's "previous values" field (Linear `updatedFrom`, GitHub `changes`). |
| Call an API that needs data from another API first | Two HTTP actions in sequence; the second reads `{{ first.body.… }}`. |
| Summarise, classify or extract | LLM call, JSON mode with a schema, then use the fields downstream. |
| Look things up or act across apps with judgement ("find the cause and link the matching issue") | Agent-mode LLM call with connector tools (MCP servers the org has connected), Read or Read & write per connector. Set Max turns to cap cost. |
| Do two things at once | Two edges out of the same action. |
| Keep per-entity order | Listener ordering key, e.g. `{{ linear_issue.body.data.id }}`. |
| Ignore duplicate deliveries | Listener dedupe on the sender's delivery ID header. |
| Answer a verification challenge | Listener response body with Liquid over the request, e.g. Slack's `{{ listener.body.challenge }}`. |

## No, in v1

| Want | Why not | Suggest |
| - | - | - |
| "Every morning", "every 5 minutes" | No schedules or polling | A scheduler (cron, a Claude scheduled task, GitHub Actions) POSTing to a listener URL |
| "Check X until it's ready" | No loops or long waits | The sender's own "ready" webhook, or a scheduler |
| "Wait 2 days, then…" | Runs time out after 15 minutes | Schedule the follow-up in the target app |
| "For each item in the list, call…" | No per-item fan-out yet | A target API that accepts a batch, or a Liquid transform building one request |
| "Reply to the webhook with the result" | Responses are fixed per listener | Have the workflow call back to the sender's API instead |
| A sender with no webhooks | Nothing to start the run | That app's own automation, or a scheduler |
| An agent with local tools, stdio MCP servers or a sandbox | Connectors are remote MCP servers over Streamable HTTP only | A hosted MCP server, or an HTTP action to the service's API |
| An agent that runs for more than a few minutes | Agent runs time out (5 minutes by default) inside the 15-minute run limit | Split the work, or trigger a Claude scheduled task ([recipe](recipes/linear-to-claude-routine.md)) |

## Senders (webhook sources)

| App | Webhooks | Notes |
| - | - | - |
| Linear | Yes: issues, comments, projects, cycles, labels, reactions | HMAC SHA-256 signature. See [senders.md](senders.md). |
| GitHub | Yes: repo, org and app webhooks | HMAC SHA-256 with `sha256=` prefix. |
| Stripe | Yes | Signature includes a timestamp, which Fabrik's HMAC check can't verify. See [senders.md](senders.md) for the workaround. |
| Slack | Events API, slash commands, interactivity | Same timestamp issue as Stripe. URL verification challenge is supported. |
| Your own app | Anything that can POST | Sign the body with HMAC SHA-256 for easy verification. |
| Google Sheets, Gmail, Notion | Not as plain webhooks | Apps Script, Gmail push via Pub/Sub, or Notion automations can POST to a listener. |

## Targets

Anything reachable over HTTPS with a token: Slack incoming webhooks and Web API, Linear GraphQL, GitHub REST, Notion, Jira, PagerDuty, Discord webhooks, your own API, and Claude scheduled tasks via their fire URL ([recipe](recipes/linear-to-claude-routine.md)). Private networks and localhost are blocked.
