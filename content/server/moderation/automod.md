# AutoMod

Aserith's AutoMod evaluates messages and nickname updates in real time. Configure it in [`/mod`](/docs/reference/commands) (`automod`) or **Dashboard → AutoMod** (`/dashboard/<id>/automod`).

![AutoMod rule graph and editor](/images/feature_automod.webm)

## Presets, Visual Rule Graph & Dry-Run Tester

- **4 Built-in Presets:** Start fast with `basics`, `antispam`, `links`, or `cleanchat`.
- **Visual Rule Graph:** Wire any rule node directly to one or more action nodes in `/dashboard/<id>/automod`.
- **Dry-Run Tester:** Test sample messages against your active rule set in the dashboard or [`/mod`](/docs/reference/commands) before enforcing them live.

## All 14 Rule Types

| Rule | What it detects | Key settings |
|---|---|---|
| **Caps Lock Spam** | Excessive uppercase letters | Min `%` uppercase (`5-100`), min message length (`5-1000`) |
| **Message Flood** | Rapid message bursts | `3-10` messages within `1-10s` |
| **Duplicate Message** | Repeated identical or similar messages (including cross-channel spam) | `3-10` messages within `1-60s`, min length (`5-50`) |
| **Excessive Mentions** | Mass-ping spam | Max mentions (`2-50`) |
| **Excessive Links** | Link floods | Max links (`2-20`), whitelisted URLs |
| **Bad Words** | Exact or fuzzy banned terms | Custom word list |
| **Mass Emoji** | Emoji floods | Max emojis (`2-200`) |
| **Zalgo Text** | Corrupted combining-character spam | Zalgo density threshold |
| **Nickname Bad Words** | Banned words in member nicknames | Action: `resetnick` |
| **Ads Detection** | Unwanted promos and invites | **41 ad types** (Discord invites, YouTube, TikTok, Twitch, X, Telegram, Patreon, and more) |
| **Anti Ghost Ping** | Mentions removed via deleted or edited messages | Action: `notify` |
| **Spoiler Abuse** | Excessive spoiler tags | Max spoilers (`2-20`), max spoiler length (`50-2000`) |
| **Block Text Spam** | Wall-of-text or ASCII floods | Max special char `%`, max lines, repeated chars, consecutive spaces |
| **Honeypot** | Posting in a designated trap channel (typically catches compromised spam accounts) | Trap channel ID |

## Actions & Custom Notices

- **7 Actions:** `delete`, `warn`, `timeout` (`1m`-`28d`), `kick`, `ban`, `resetnick`, `notify`.
- **Notice Placeholders:** `{user}`, `{mention}`, `{username}`, `{channel}`, `{server}` (with `{` autocomplete in the dashboard).
