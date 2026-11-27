# Usage Limits & Fair Use

Limits keep AI responsive and fair across members, servers, and guests. View live meters (showing percent used, amount remaining, and reset time; highlighted amber from 85% and red at 100%) in **Chat Settings → Usage** and **Dashboard → Usage & Limits** (`/dashboard/<id>/ai-usage`).

## Plan Allowances

- **Per-Person Limits:** Your personal plan sets your **daily allowance**, **concurrent requests**, **requests per minute**, **max steps**, **max tool calls**, and **max answer length**. See [Pricing and Limits](/docs/reference/pricing) for current numbers.
- **Per-Server Background Allowance:** Automated server AI work (e.g. AI music autoplay or scheduled analytics conversation summaries) draws from the **server's** background allowance, never a member's quota.
- **One Request Per Chat:** A conversation cannot start a second request while its current reply is still running or saving.
- **Automatic Refund on Failure:** A request is reserved before running and automatically refunded if it fails through no fault of yours.

## Misuse Pauses

Chino refuses requests that are illegal, harmful, harassing, seek private data, or attempt to override its safety rules (including prompt-injection phrases in chat or `/ask-server`).

Refused requests accumulate as misuse points within a 24-hour window. Reaching the warning threshold displays a **warning**, and reaching the pause threshold temporarily **pauses** AI access. Current thresholds are listed in [Misuse pauses](/docs/reference/pricing#misuse-pauses).

Keep in mind that asking Chino *about* someone else's hostile message in a channel never penalizes the person who asked.

## Guest Caps & Docs Assistant Quota

- **Guests (Not Signed In):** Separate daily caps apply per guest session, per visitor address (across sessions), per server (based on the server's plan), and across all guests. See [Guests](/docs/reference/pricing#guests-not-signed-in).
- **Docs Assistant (`/docs`):** Uses its own separate allowance for both signed-in users and guests, so asking documentation questions never consumes your regular AI chat quota.

## AI Studio (`/me/studio`)

Signed-in users can inspect a paginated audit log of their own AI requests (timestamp, feature, model alias, tokens, duration, status) at `/me/studio`. Prompts and answers are never stored there.
