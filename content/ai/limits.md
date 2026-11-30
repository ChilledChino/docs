# Usage Limits & Fair Use

View live usage meters (percent used, remaining allowance, and reset time; highlighted amber at 85% and red at 100%) in **Chat Settings → Usage** and **Dashboard → Usage & Limits** (`/dashboard/<id>/ai-usage`).

For all current numbers, tiers, and thresholds, see [Pricing and Limits](/docs/reference/pricing).

## Plan Allowances

- **Per-Person Limits:** Your plan sets daily window requests, concurrent runs, requests per minute, max steps, max tool calls, and max answer length.
- **Per-Server Allowances:** Background server AI (AI music autoplay, scheduled analytics summaries) draws from the **server's** background allowance. Interactive **Form Helper** uses its own dedicated per-server allowance. Neither consumes a member's personal quota.
- **One Request Per Chat & Auto-Refund:** A chat runs one request at a time. Requests failing through no fault of yours are automatically refunded.

## Misuse Pauses

Chino refuses harmful, illegal, harassing, private-data, or rule-override requests (including prompt injections in chat or `/ask-server`). Refusals accrue points over 24 hours, triggering a warning and then a temporary pause (thresholds in [Pricing and Limits](/docs/reference/pricing#misuse-pauses)). Asking *about* another user's hostile message never penalizes the asker.

## Guest Caps & Docs Assistant Quota

- **Guests:** Daily caps apply per session, per visitor address hash, per server, and globally (see [Pricing and Limits](/docs/reference/pricing#guests-not-signed-in)).
- **Docs Assistant (`/docs`):** Uses a separate quota for both signed-in users and guests so documentation questions never use up normal chat requests.

## AI Studio (`/me/studio`)

Signed-in users can view paginated audit metadata of their own AI requests (timestamp, feature, model alias, tokens, duration, status) at `/me/studio`. Prompts and answers are never stored there.
