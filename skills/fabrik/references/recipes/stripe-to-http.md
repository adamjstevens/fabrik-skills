# Stripe event → your API (verified by fetching)

"When a Stripe payment fails, can we flag the account in our app?" Yes. Fabrik can't check Stripe's timestamped signature, so the workflow fetches the event back from Stripe, which proves it's real.

```
stripe (listener) → fetch_event (http GET Stripe) → flag_account (http POST your API)
```

## Setup

- **Stripe:** Developers › Webhooks › Add endpoint. URL: the listener URL. Events: `invoice.payment_failed` (or what's needed).
- **Your API:** an endpoint that accepts the update, with a token.

## Env vars

| Key | Secret | Notes |
| - | - | - |
| `STRIPE_API_KEY` | yes | A restricted key with read access to Events |
| `APP_API_TOKEN` | yes | |
| `APP_API_URL` | no | e.g. `https://api.example.com` |

These keep plain names because they are org-wide credentials that other workflows can share. A key only this workflow uses would take its prefix, as in SKILL.md › Naming.

Set the secrets as SKILL.md › Secret values describes: pipe them into `fabrik env set` if you can, or send the `set_env_var` link.

## edit_graph ops

```json
[
  { "op": "add_action", "type": "listener", "name": "Stripe",
    "config": {
      "conditions": { "kind": "group", "combinator": "and", "items": [
        { "kind": "check", "left": "{{ stripe.body.type }}", "operator": "eq", "right": "invoice.payment_failed" } ] } } },
  { "op": "add_action", "type": "http", "name": "Fetch Event", "after": "stripe",
    "config": {
      "method": "GET",
      "url": "https://api.stripe.com/v1/events/{{ stripe.body.id | url_encode }}",
      "headers": [ { "key": "Authorization", "value": "Bearer {{ env.STRIPE_API_KEY }}" } ] } },
  { "op": "add_action", "type": "http", "name": "Flag Account", "after": "fetch_event",
    "config": {
      "method": "POST",
      "url": "{{ env.APP_API_URL }}/billing/payment-failed",
      "headers": [ { "key": "Authorization", "value": "Bearer {{ env.APP_API_TOKEN }}" } ],
      "body": { "mode": "json", "template": {
        "customer": "{{ fetch_event.body.data.object.customer }}",
        "invoice": "{{ fetch_event.body.data.object.id }}",
        "amount_due": "{{ fetch_event.body.data.object.amount_due }}" } } } }
]
```

Read everything downstream from `fetch_event`, never from the listener body. A forged request has an ID Stripe doesn't know, so `fetch_event` fails with 404 and nothing else runs.

Stripe sends no delivery ID header, so the listener can't dedupe. Stripe retries failed deliveries with the same event ID, so make your API ignore repeats by invoice or event ID.

## Test

`send_test_request` with a real event ID from the Stripe dashboard (test mode), so `fetch_event` succeeds. Switch `flag_account` off first unless the API is a test environment.
