# Usage Limits & Fair Use

View live usage meters (percent used, remaining allowance, and reset time; highlighted amber at 85% and red at 100%) in **Chat Settings → Usage** and **Dashboard → Usage & Limits** (`/dashboard/<id>/ai-usage`).

For all current numbers, tiers, and thresholds, see [Pricing and Limits](/docs/reference/pricing).

## Plan Allowances

- **Per-Person Limits:** Your plan sets concurrent runs, requests per minute, max steps, max tool calls, and max answer length. When credit enforcement is enabled, signed-in General AI and Docs Assistant each use their own short and weekly credit windows. The windows default to five hours and seven days and start on the first charged call after the previous window expires. Each model call charges uncached input, cached input at its configured discount or rate, and output tokens. Tool rounds, retries, and fallback calls are charged separately. Until enforcement is enabled, existing signed-in request limits remain in effect.
- **Credit Rates:** The launch defaults are provisional: 100 credits per million uncached input tokens, 10 per million cached input tokens (a 90% discount), and 300 per million output tokens. Model rates and each plan's General AI and Docs budgets can be changed by a platform admin. The pricing page reads the current plan values from the bot.
- **Per-Server Allowances:** Background server AI (AI music autoplay, scheduled analytics summaries) draws from the **server's** background request allowance. Interactive **Form Helper** uses its own per-server daily request allowance, on the UTC day. Neither consumes a member's personal credit balance.
- **One Request Per Chat & Auto-Refund:** A chat runs one request at a time. Requests failing through no fault of yours are automatically refunded.

## Misuse Pauses

Chino refuses harmful, illegal, harassing, private-data, or rule-override requests (including prompt injections in chat or `/ask-server`). Refusals accrue points over 24 hours, triggering a warning and then a temporary pause (thresholds in [Pricing and Limits](/docs/reference/pricing#misuse-pauses)). Asking *about* another user's hostile message never penalizes the asker.

## Guest Caps & Docs Assistant Quota

- **Guests:** Daily caps apply per session, per visitor address hash, per server, and globally (see [Pricing and Limits](/docs/reference/pricing#guests-not-signed-in)).
- **Docs Assistant (`/docs`):** Has separate usage from General AI. Signed-in users use the Docs credit pool when credit enforcement is enabled; guests keep the separate Docs request quota. Documentation questions do not use General AI credits.

## AI Studio (`/me/studio`)

Signed-in users can view paginated audit metadata of their own AI requests (timestamp, feature, model alias, tokens, duration, status) at `/me/studio`. Prompts and answers are never stored there.
