# Keyword Alerts

Let members watch specific words in your server and receive a Discord DM whenever someone mentions one in a channel they can see. Keyword Alerts start **off by default** until an admin turns them on.

## For Members ([`/keywords`](/docs/reference/commands))

- **Watch List:** Save up to **10 words or phrases** per server (`3–32` characters; whole-word, case-insensitive matching). Common stopwords and server/built-in blocked words cannot be added.
- **DM Alerts:** When a watched word is posted in an allowed channel you can view, Aserith sends a DM with a centered snippet and a jump link to the message.
- **Noise Reduction:** Limited to **5 alerts per hour** per member per server. Alerts are skipped if you posted in that channel within the last **5 minutes**, or if the message is from a bot or contains Discord invite/gift links.
- **Opt-Out:** Members can pause or opt out of keyword alerts for themselves at any time via [`/keywords`](/docs/reference/commands).
- **Visibility:** Server admins and moderators with Keyword Alerts access can view and remove your watched words in this server's dashboard.

## For Admins (`/dashboard/<id>/keyword-alerts`)

Configure in **Dashboard → Keyword Alerts** (`/dashboard/<id>/keyword-alerts`):

- **Enable / Disable:** Turn Keyword Alerts on or off for the server.
- **Channel Scope:** Watch `all` channels (with optional excluded channels) or restrict to an `allowlist` of up to **50 channels**. Threads automatically inherit their parent channel's scope.
- **Blocked Words:** Add custom server blocked words on top of built-in blocked terms (such as `nitro`). Newly blocked words stop triggering immediately.
- **Watchers Directory:** Inspect which members are watching which words and remove individual words or clear a member's list (removals are recorded in the audit log by count only, never logging the watched words).
- **Permissions:** Managed via the delegable **Keyword alerts** [dashboard module](/docs/reference/permissions).
