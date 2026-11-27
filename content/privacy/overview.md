# Privacy & Data Rules

What Aserith and its AI character, Chino, process, what is stored, for how long, and the controls you have.

## What Reaches the AI Provider

Prompts go to Aserith's AI provider. The provider's own terms apply to what it receives.

- **What is sent:** System rules, your message and recent chat turns, tool results Chino requested (e.g. allowed channel messages, knowledge passages, or public web and GitHub excerpts), and pictures if allowed.
- **What is never sent:** tokens, passwords, or other server data.

## Public Research Tools

When you use interactive **Chat**, **Ask Chino**, or message summaries and both your personal setting and (in a server) the server's setting allow a provider, Chino can look up public GitHub repositories, YouTube public metadata, or bounded public web pages (up to 4 pages and 20,000 characters on the same site):

- **Minimal Outbound Data:** External providers receive only the search term or public URL, never your Discord identity, server ID, or conversation text.
- **Untrusted & Ephemeral:** Fetched text is treated as untrusted evidence, is never saved to storage or logged, and only returned source URLs may be cited. Private-network targets are refused before connecting.
- **Strict Scope:** Public research tools are never offered to guests, Server Knowledge, scheduled runs, or Support Desk.

## What Is Stored

| Data | Stored? | Retention |
|---|---|---|
| **Saved AI Chats** | Only when **both** you and (for server chats) server admins enable saving | **30 days** without activity |
| **Unsaved AI Context** | In memory only | **~30 minutes** |
| **Docs Assistant Questions** | Never saved (even if chat saving is on) | - |
| **Raw Channel History, Images, Model Reasoning, Public Research Pages** | Never written to storage | - |
| **AI Usage Records** | Counts, timings, model alias, tokens only (no text); servers can set data use to `none` | - |
| **Guest Counters** | Session ID + short hash of visitor address (never raw IP) | **40 days** |
| **[Support Desk](/docs/server/support/desks) Transcripts** | Stored for closed tickets | Default period in [Support desks](/docs/reference/pricing#support-desks) (configurable per server) |
| **Analytics Digest Messages** | Read in memory, summarized without authors/links, and dropped | Never stored |
| **Voice Recordings** | The audio of each person who was recorded, in private storage. Only the host, server managers, and the people who took part (and did not opt out) can play it | **7 days** after the meeting, then deleted |
| **Meeting Transcripts** | Not made: no meeting audio is sent to an AI provider | - |
| **Premium Billing** | PayPal handles the payment; we never see card or bank details. We keep your PayPal subscription ID, your plan and its dates, and a log of premium changes (purchases, renewals, gifts, trials, cancellations, refunds) | For as long as billing records must be kept |

Turning off chat saving (personally or per server) immediately deletes the saved chats it covered. Guests' chats are never saved.

## Voice Recordings

A server can record a voice meeting with `/record` or the dashboard. Nobody is recorded silently:

- Aserith posts a notice in the voice channel's chat for the whole meeting, and does not record if it cannot post it.
- Turning **Include my voice** off (`/record` → Settings, or the server's Recordings page) means you are never recorded in that server.
- Pressing **Opt out** on the notice stops recording you and deletes what was recorded of you in that meeting.
- Recordings, and everything about them, are deleted 7 days after the meeting.

## Opting Out

Anyone can switch the AI off for themselves in [`/account`](/docs/reference/commands) (`privacy`) or `/me/settings`:

- Chino AI stops running for you immediately (including [`/ask-server`](/docs/reference/commands) and [Support Desk](/docs/server/support/desks) AI).
- Your messages and forum posts are skipped by AI reading tools and never quoted from [Server Knowledge](/docs/ai/knowledge).

## Admin Controls

Admins can disable AI, restrict features, disable image inputs, disable public research providers, disable chat saving, restrict readable channels, and audit all changes.

## Known Limitations

- **Delete lag:** A deleted or edited message can still be quoted from a knowledge source until the next re-read (up to 1 hour for public sources, 24 hours otherwise).
- **Opt-out and past calls:** Opting out stops future reads. However, it cannot remove text already sent to Aserith's AI provider.
- **Provider retention:** Aserith's AI provider keeps data under its own policy.
