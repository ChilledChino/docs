# Privacy & Data Rules

How Aserith processes, stores, and protects data across its infrastructure, Discord bot, web workspace, AI character (**Eiryn**), and voice recording workers.

## 1. Infrastructure & Security

| Layer | Role | How data is protected |
|---|---|---|
| **Web Workspace (`himari-fe`)** | Next.js web app | Handles Discord OAuth2 sign-in (`identify` + `guilds`), CSRF binding, and same-origin `/api/v1` calls; never talks directly to the bot or database |
| **API Gateway (`Himari-api`)** | Go gateway | Validates sessions, strips browser-spoofed identity headers, enforces IP/stream rate limits, verifies Cloudflare Turnstile and webhooks, and forwards trusted requests to the bot with a service token |
| **Bot (`Aserith.Bot` / `Aserith.Host`)** | Discord gateway & REST core | Owns business rules, RBAC enforcement, and database migrations; outbound probes (AI URL reader, Knowledge crawler, Game Server Monitor) block private, loopback, link-local, and cloud metadata IP ranges before connecting |
| **PostgreSQL** | Primary database | Stores server configs, RBAC grants, feature records, logs, sessions, and custom templates/fonts |
| **Private Object Storage (R2)** | Voice recording audio | Stores per-speaker recording chunks and merged exports privately; temporary local upload spools flush and delete after upload |
| **Voice Workers (`ChinoRecorder`)** | Isolated audio capture | Connects only with its own restricted PostgreSQL role limited to recording functions |

## 2. Authentication, Sessions & IP Addresses

- **Discord Sign-In:** Signing in uses Discord OAuth2 (`identify` and `guilds` scopes). Encrypted NextAuth JWT session cookies stay in your browser.
- **Database Session Storage:** PostgreSQL stores only **SHA-256 hashes** of dashboard session tokens and **AES-256-GCM encrypted** short-lived OAuth refresh tokens (`SESSION_ENCRYPTION_KEY`), so a database copy cannot directly replay sessions. Revoke individual sessions or sign out everywhere anytime at `/me/security`.
- **Guest & Public Abuse Protection:** Public forms (`/f/<id>`), guest AI chat (`/chat`, `/chat/<slug>`), Docs Assistant, and feedback tickets use **Cloudflare Turnstile** and short-lived HMAC-signed tokens. Bot guest quota/abuse counters and anonymous form deduplication store **short hashes** of the visitor's IP address, never raw IPs. Gateway per-minute IP rate-limit buckets are short-lived and pruned automatically.

## 3. Server & User Data Stored in PostgreSQL

| Category | What is stored | Retention / deletion |
|---|---|---|
| **Server Config & RBAC** | Settings, role/user module grants, [draft/published revisions](/docs/admin/backup-revisions) (up to 50), and dashboard audit log | Kept while configured; updated or deleted on edit/import |
| **Moderation & Appeals** | Warnings, active temp-ban schedules, member reports, ban appeal configs/submissions, and moderator action logs | Kept per server; event logs (e.g. deleted/edited messages) are stored **only** if a server turns those event logs on |
| **Server Snapshots** | Role and channel structure only (never messages or member lists) | Up to **10** manual + **7** daily auto snapshots per server |
| **Support Desk & Forms** | Ticket metadata/transcripts; form schemas and submissions (`members_anonymous` omits submitter Discord IDs) | Support transcripts purge automatically after the server's configured retention days (default in [Pricing](/docs/reference/pricing)) |
| **Community & Engagement** | XP/levels, economy balances/inventories, quests, giveaways, birthdays, voice room configs, auto-responses, starboard, counters, announcements, workflows | Kept while active; delayed workflow actions cancel if a rule is disabled/deleted |
| **Keyword Alerts** | Member watch words per server (up to 10); admins can inspect/remove words in their server | Removals log only the count, never the watched words |
| **Social Alerts & Monitor** | Public creator IDs; encrypted Twitch creator OAuth tokens (AES-256-GCM, revocable at `/me/twitch`; raw cheer messages never stored); game server addresses, SHA-256 hashed `mtr_...` keys, and metric samples | Monitor raw metric history follows the server plan (see [Pricing and Limits](/docs/reference/pricing)) |
| **Analytics** | Aggregate server counts, retention cohorts, and optional anonymized swear-word counts | Purged automatically past the server's configured retention window (capped by plan in [Pricing](/docs/reference/pricing)) |
| **Personal & Together** | Timezone, language, character mode, About Me, reminders (right-click message reminders store only the jump link, never message text), personal playlists, Canvas templates/fonts, Together plans/ballots/RSVPs | Kept until you edit, cancel, or delete them |
| **Billing** | PayPal subscription IDs, plan tiers, dates, and billing event logs (never card or bank details) | Webhook dedupe events prune after 90 days; billing history kept as required for accounting |
| **Feedback Tickets** | Reports, feedback, and opt-in DM subscription state synced with YouTrack (`CHI`) | Kept with issue tracking |

## 4. AI Processing & Storage

Prompts are sent to Aserith's configured OpenAI-compatible AI provider (whose own terms apply). Sent: system rules, your message, recent turns of that chat, tool results Eiryn requested, and allowed images. **Never sent:** tokens, passwords, or other servers' data.

| AI Data | Stored? | Retention |
|---|---|---|
| **Saved AI Chats** | Only when **both** you and (in servers) server admins enable saving (off by default) | **30 days** of inactivity; turning saving off deletes covered chats immediately. Guest chats are never saved |
| **Unsaved Chat Context** | In memory only | **~30 minutes** |
| **Docs Assistant Questions** | Never saved (even if chat saving is on) | Not stored |
| **Raw Channel History, Replied Text, Images, Reasoning** | Never written to storage | Not stored |
| **Public Research (`search_web`, `research_url`, GitHub, YouTube)** | External hosts receive only the query or public URL (never user/server ID or chat); live search activity shows bounded queries/links in memory only | Text fetched is never saved or logged |
| **AI Usage & Abuse Records** | Counts, timings, feature, model alias, tokens, and status (servers can set data use to `none`); abuse category + timestamp only | Usage metadata kept for quotas; guest quota counters delete after **40 days**, abuse events prune after **60 days** |
| **Analytics Digest Messages** | Read in memory without authors, links, or mentions, then discarded | Not stored |

### AI Opt-Out & Admin Controls

- **Personal Opt-Out:** Turn AI off in [`/account`](/docs/reference/commands) (`privacy`) or `/me/settings`. Eiryn immediately stops running for you (including [`/ask-server`](/docs/reference/commands) and [Support Desk](/docs/server/support/desks) AI), skips your messages/forum posts in AI reading tools and [Server Knowledge](/docs/ai/knowledge), and skips AI drafting when promoting tickets to Memories.
- **Admin Controls:** Disable AI, restrict features/channels/tools ([AI Tools](/docs/ai/overview)), toggle images or chat saving, set per-feature access levels, and audit every change.

## 5. Voice Recordings

Voice meetings are never recorded silently:

- Aserith posts a persistent notice with an **Opt out** button in the voice channel's chat for the entire meeting, and refuses to start if it cannot post it.
- Turning **Include my voice** off (`/record` → Settings, or `/dashboard/<id>/recordings`) prevents recording you in that server.
- Pressing **Opt out** stops recording you immediately and deletes your audio from that meeting.
- Recordings, merged files, and metadata are deleted automatically **7 days** after the meeting. Meetings are **not transcribed** and no audio is sent to any AI provider.

## 6. Third-Party Services

| Service | Purpose |
|---|---|
| **Discord** | Bot gateway, slash commands, panels, OAuth2 sign-in |
| **Configured AI Provider & SearXNG** | AI completions (when AI is used) and optional public web search |
| **PayPal** | Subscription checkout and billing webhooks |
| **Cloudflare (Turnstile & R2)** | Bot protection on public endpoints; private object storage for voice recordings |
| **YouTube, Twitch, Bluesky, GitHub** | Social Alerts feeds and optional public research lookups |
| **YouTrack** | Tracking public bug reports and feature requests submitted via `/report` or `/feedback` |

## 7. Known Limitations

- **Knowledge Delete/Edit Lag:** Deleted or edited messages in channel/forum knowledge sources clear on the next refresh (~1 minute for live forum posts, up to 1 hour for public sources, up to 24 hours otherwise).
- **Opt-Out & Past Requests:** Opting out stops future AI reads; it cannot remove text already processed by the AI provider in earlier requests.
- **Attachments in Knowledge Sources:** Files and images in indexed messages are named `(attached file: name)` and are never downloaded or read.
