# Building

`get_reference` topic `actions` has the full JSON Schema for every config. This file covers the patterns.

## Slugs and Liquid

- Every action has a slug, which is how Liquid reads its output: `{{ build_prompt.text }}`. In `edit_graph` the slug follows the `name` you give ("Build prompt" → `build_prompt`).
- The listener's slug reads the incoming request: `{{ linear_issue.body.data.title }}`, `{{ linear_issue.headers.linear_event }}`.
- Outputs: HTTP `{ status, headers, body }`; LLM text `{ text }` or the JSON object; Liquid text `{ text }` or the JSON object; condition `{ result, reason? }`.
- Env vars: `{{ env.KEY }}`. Run data: `{{ execution.mode }}`, `{{ workflow.name }}`.
- An action only sees its ancestors. Referencing an action on another path renders empty with a warning.
- Unknown slugs and env vars missing from the run's environment fail the action. Optional fields: `{{ x.y | default: "" }}`.
- Header names with dashes read with underscores: `headers.x_github_event`.
- In an HTTP JSON body, a value that is exactly one expression keeps its type. `"labels": "{{ issue.body.data.labelIds }}"` sends an array.

## edit_graph

One call, all or nothing. Later ops can refer to actions added earlier by their slug.

```json
{
  "workflow_id": "wf_…",
  "branch": "hazy-glow",
  "ops": [
    { "op": "add_action", "type": "listener", "name": "linear_issue",
      "config": { "signature": { "header": "linear-signature", "algorithm": "sha256", "encoding": "hex", "secretEnv": "LINEAR_WEBHOOK_SECRET" },
                  "dedupe": { "header": "linear-delivery" } } },
    { "op": "add_action", "type": "liquid", "name": "build_prompt", "after": "linear_issue",
      "config": { "template": "{{ linear_issue.body.data.title }}" } },
    { "op": "add_action", "type": "http", "name": "notify", "after": "build_prompt",
      "config": { "url": "https://…", "auth": { "kind": "bearer", "token": "{{ env.API_TOKEN }}" },
                  "body": { "mode": "json", "template": { "text": "{{ build_prompt.text }}" } } } }
  ]
}
```

- `update_action` deep-merges `config`: objects merge, arrays and values replace, `null` removes a key. Pass `replace_config: true` to swap the whole config.
- Edges from a condition need `"handle": "true"` or `"false"`, in `connect` or `add_action`.
- Pass `updated_at` from `get_graph` when the person may also be editing in the app.
- The result lists problems. Fix errors; warnings about lineage usually mean a reference to an action on another path.

## Conditions

```json
{ "mode": "checks", "group": { "kind": "group", "combinator": "and", "items": [
  { "kind": "check", "left": "linear_issue.body.type", "operator": "eq", "right": "Issue" },
  { "kind": "group", "combinator": "or", "items": [
    { "kind": "check", "left": "linear_issue.body.action", "operator": "eq", "right": "create" },
    { "kind": "check", "left": "linear_issue.body.action", "operator": "eq", "right": "update" } ] } ] } }
```

- `left` is a Liquid expression without braces and keeps its type, so `contains` on an array checks membership.
- `right` is a Liquid template: `"{{ env.CLAUDE_LABEL_ID }}"`.
- Put filters that decide whether anything should run on the listener (`config.conditions`), so filtered requests are logged and never queued. Use a Condition action to branch mid-flow.
- `judgement` mode asks an LLM: `{ "mode": "judgement", "provider": "anthropic", "model": "claude-haiku-5-5", "apiKeyEnv": "ANTHROPIC_API_KEY", "question": "Is this a bug report? {{ issue.body.data.description }}" }`.

## HTTP

- `failOnNon2xx` defaults to true. Set `settings.onError: "emit"` to handle failures downstream with `{{ slug.error.message }}` and `{{ slug.status }}`.
- POST and PATCH try once by default; other methods three times. Set `settings.retry` to change it, but only for idempotent targets.
- Fabrik sends `Idempotency-Key` with the event ID.

## LLM

- `provider` `anthropic` or `google`, `model` the provider's model ID, `apiKeyEnv` the env var holding the key.
- JSON mode: `"output": { "mode": "json", "schema": { …JSON Schema… } }`. The output is the parsed object.
