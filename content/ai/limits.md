# Usage Limits & Fair Use

View live usage meters (percent used, remaining allowance, and reset time; highlighted amber at 85% and red at 100%) in **Chat Settings → Usage** and **Dashboard → Usage & Limits** (`/dashboard/<id>/ai-usage`).

For all current numbers, tiers, and thresholds, see [Pricing and Limits](/docs/reference/pricing).

## Plan Allowances

- **Per-Person Limits:** All AI usage is metered by token-weighted credits. Your plan sets concurrent runs, requests per minute, max steps, max tool calls, max answer length, and separate 5-hour and 7-day credit windows for **General AI** (chat, message actions, drafts, setup, and member-initiated Knowledge Q&A) and **Docs Assistant**. Each model call charges uncached input, cached input at its configured discount or rate, and output tokens. Failed turns and retries are automatically refunded.
- **Credit Rates:** The launch defaults are provisional: 100 credits per million uncached input tokens, 10 per million cached input tokens (a 90% discount), and 300 per million output tokens. Model rates and each plan's General AI, Docs, and server credit budgets can be changed by a platform admin. The pricing page reads the current plan values from the bot.
- **Per-Server Credit Buckets:** Each server has three separate 5-hour and daily credit buckets: **General Usage** (Form Studio), **AI Support Usage** (Support Desk ticket replies, with admin-configurable per-member allowances), and **Background AI Usage** (music autoplay and analytics digests/reports). Member-initiated Knowledge Q&A stays on the member's own General AI credits.
- **One Request Per Chat & Auto-Refund:** A chat runs one request at a time. Requests failing through no fault of yours are automatically refunded.

## Misuse Pauses

Eiryn refuses harmful, illegal, harassing, private-data, or rule-override requests (including prompt injections in chat or `/ask-server`). Refusals accrue points over 24 hours, triggering a warning and then a temporary pause (thresholds in [Pricing and Limits](/docs/reference/pricing#misuse-pauses)). Asking *about* another user's hostile message never penalizes the asker.

## Guest Caps & Docs Assistant Quota

- **Guests:** Guest chat and guest Docs Assistant use separate session, IP, and global credit budgets sized to roughly 3 to 5 typical turns (see [Pricing and Limits](/docs/reference/pricing#guests-not-signed-in)).
- **Docs Assistant (`/docs`):** Has separate usage from General AI. Signed-in users use the Docs credit pool; guests use the guest Docs credit pool. Documentation questions do not use General AI credits.

## AI Studio (`/me/studio`)

Signed-in users can view paginated audit metadata of their own AI requests (timestamp, feature, model alias, tokens, duration, status) at `/me/studio`. Prompts and answers are never stored there.
