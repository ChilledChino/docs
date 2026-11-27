# Privacy & Data Rules

What Aserith and its AI character, Chino, process, what is stored, how long it is kept, and the controls available to members and server admins.

## What Reaches the AI Provider

Prompts are sent to Aserith's configured AI provider. The AI provider's own terms apply to data it receives.

- **What is sent:** System rules, your message and recent turns of that chat, tool results Chino requested (e.g. permitted channel messages, knowledge passages, or public web and GitHub excerpts), and images if allowed.
- **What is never sent:** Tokens, passwords, or other servers' data.

## Public Research Tools

When you use interactive **Chat**, **Ask Chino**, or message summaries and both your personal toggle and (inside a server) the server's toggle allow a provider, Chino can look up public GitHub repositories, YouTube public metadata, or bounded public web pages (up to 4 pages and 20,000 characters on the same site):

- **Minimal Outbound Data:** External providers receive only the search query or public URL, never your Discord ID, server ID, or conversation text.
- **Untrusted & Ephemeral:** Fetched text is treated as untrusted evidence, is never saved to storage or logged, and only returned source URLs may be cited. Private-network targets are blocked before connecting.
- **Strict Scope:** Public research tools are never offered to guests, Server Knowledge, Support Desk, or scheduled runs.

## What Is Stored & Retention

| Data | Stored? | Retention |
|---|---|---|
| **Saved AI Chats** | Only when **both** you and (for server chats) server admins enable saving (off by default) | **30 days** without activity |
| **Unsaved AI Context** | In memory only | **~30 minutes** |
| **Docs Assistant Questions** | Never saved (even if chat saving is on) | Not stored |
| **Raw Channel History, Replied Message Text, Images, Model Reasoning, Public Research Pages** | Never written to storage | Not stored |
| **AI Usage Records** | Counts, timings, feature, model alias, tokens, and status only (no text); servers can set data use to `none` | Metadata only |
| **Guest Counters** | Session ID + short hash of visitor address (never raw IP) | **40 days** (rate-limit buckets expire after 1 minute or at session end) |
| **[Support Desk](/docs/server/support/desks) Transcripts** | Stored for closed tickets | Server-configurable period (30 days by default; see [Support desks](/docs/reference/pricing#support-desks)) |
| **Analytics Digest Messages** | Read in memory without authors, links, or mentions, then discarded | Not stored |
| **Voice Recordings** | Per-speaker audio in private storage, accessible only to the host, server managers, and non-opted-out participants | **7 days** after the meeting, then deleted |
| **Meeting Transcripts** | Not created: no voice meeting audio is sent to any AI provider | Not stored |
| **Premium Billing** | PayPal processes payments; Aserith never sees card or bank details. Stores PayPal subscription ID, plan dates, and a billing event log | Kept as required for billing records |

Turning off chat saving (personally or per server) immediately deletes the saved chats it covered. Guest chats are never saved.

## Voice Recordings

Voice meetings are never recorded silently:

- Aserith posts a visible notice with an **Opt out** button in the voice channel's chat for the entire meeting, and refuses to start if it cannot post that notice.
- Turning **Include my voice** off (`/record` → Settings, or the server's Recordings page) prevents Aserith from recording you in that server.
- Pressing **Opt out** stops recording you immediately and deletes everything recorded of you in that meeting.
- Recordings, merged files, and metadata are deleted automatically **7 days** after the meeting.

## Personal Opt-Out

Anyone can turn Chino AI off for themselves in [`/account`](/docs/reference/commands) (`privacy`) or `/me/settings`:

- Chino AI stops running for you immediately (including [`/ask-server`](/docs/reference/commands) and [Support Desk](/docs/server/support/desks) AI).
- Your messages and forum posts are skipped by AI reading tools, never quoted from [Server Knowledge](/docs/ai/knowledge), and skip AI drafting when promoting support tickets to Memories.

## Server Admin Controls

Admins can disable server AI entirely, toggle individual AI features, disable image inputs, toggle public research providers, disable chat saving, choose readable channels, configure per-feature access levels, and audit every settings change.

## Known Limitations

- **Delete & Edit Lag:** A deleted or edited message in a channel or forum knowledge source can still appear until the next refresh (within ~1 minute for live forum post updates, up to 1 hour for public sources, or up to 24 hours otherwise).
- **Opt-Out & Past Requests:** Opting out prevents all future reads. However, it cannot remove text that was already processed by the AI provider in earlier requests.
- **Provider Retention:** Aserith's AI provider governs retention of processed requests under its own policy.
- **Attachments in Knowledge Sources:** Files and pictures in indexed messages are named as `(attached file: name)` and are never read or searchable.
