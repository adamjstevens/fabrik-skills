# Senders

Fabrik's listener verifies `HMAC(secret, raw body)` against one header, with an optional prefix. Check each sender's docs for the current details before relying on these.

Each webhook has its own signing secret, so name the key after the workflow (`LINEAR_ROUTINE_WEBHOOK_SECRET`, not `LINEAR_WEBHOOK_SECRET`). See SKILL.md › Naming.

## Linear

- Webhook settings: Settings › API › Webhooks. Choose resource types (Issues, Comments…). Linear shows the signing secret once.
- Signature: header `linear-signature`, SHA-256, hex, no prefix.
- Delivery ID: `linear-delivery`. Event type header: `linear-event`.
- Body: `{ action: "create" | "update" | "remove", type: "Issue" | "Comment" | …, data: {…}, url, updatedFrom?, createdAt, webhookTimestamp }`.
- On updates, `updatedFrom` holds the previous values of fields that changed. Use it to react to specific changes (a label added, a state changed).
- Issue `data` includes `id`, `identifier`, `title`, `description`, `labelIds`, `stateId`, `teamId`, `assigneeId`. Confirm against a real event before relying on a field.

```json
"signature": { "header": "linear-signature", "algorithm": "sha256", "encoding": "hex", "secretEnv": "LINEAR_ROUTINE_WEBHOOK_SECRET" },
"dedupe": { "header": "linear-delivery" }
```

## GitHub

- Repo or org Settings › Webhooks. Content type `application/json`. Set a secret.
- Signature: header `x-hub-signature-256`, SHA-256, hex, prefix `sha256=`.
- Delivery ID: `x-github-delivery`. Event: `x-github-event` (read as `headers.x_github_event`).
- Body has `action` for most events (`opened`, `closed`, `created`…), plus `repository` and `sender`.

```json
"signature": { "header": "x-hub-signature-256", "algorithm": "sha256", "encoding": "hex", "prefix": "sha256=", "secretEnv": "GITHUB_MERGES_WEBHOOK_SECRET" },
"dedupe": { "header": "x-github-delivery" }
```

## Stripe and Slack (timestamped signatures)

Stripe (`stripe-signature: t=…,v1=…`) and Slack (`x-slack-signature` over `v0:timestamp:body`) sign a timestamp with the body. Fabrik's listener can't verify these yet. Options, in order of preference:

1. **Verify by fetching.** Treat the webhook as a hint and fetch the object from the sender's API with your key (Stripe: `GET /v1/events/{{ listener.body.id }}`), then use the fetched data. Forged requests fail the fetch.
2. Rely on the unguessable listener URL, add listener conditions on the expected shape, and rotate the URL with `rotate_webhook_url` if it leaks.

Slack's URL verification: set the listener's accepted response body to `{{ listener.body.challenge }}` with a condition-free listener, or a Condition that skips `type == "url_verification"` downstream.

## Your own app

Sign the raw body with HMAC SHA-256, hex, in a header such as `x-signature`, and send a unique delivery ID header for dedupe.
