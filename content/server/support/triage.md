# AI Triage, Escalation & Queue

## Ticket Lifecycle

| Status | Meaning |
|---|---|
| **Active (AI)** | Chino answers inside the private thread using approved [Server Knowledge](/docs/ai/knowledge), reviewed Memories, enabled readable channels/forums, and thread context (never private threads or personal tools) |
| **Waiting for staff** | Escalated to moderators (member asked for a human in any language, AI lacked enough evidence, or AI was unavailable) |
| **Staff replied** | A moderator responded from Discord or directly from the web queue |
| **Closed** | Closed by the member, staff, AI (when resolved), or the inactivity timeout |

## Fail-Closed Moderator Handoff

Support Desk never leaves a member stuck without help:

- If server AI is off, the member opted out of AI, access is denied, or AI quota is exhausted, the ticket switches straight to **Waiting for staff**, notifies the member, and pings your configured staff channel.
- During active AI triage, Chino can call `escalate_to_moderator` whenever human help is requested or knowledge is insufficient, or `close_ticket` once the issue is resolved.

## Turning Resolved Tickets into Memories

Build a self-improving knowledge base from real staff resolutions:

- **Discord Shortcut & Queue Badges:** Closed tickets with a human staff reply show a **Save to Memories** button in Discord, and the web queue (`/dashboard/<id>/support/queue`) includes `In Memories` badges plus a `Not in Memories` filter.
- **Smart AI Drafting:** Promotion reads the transcript to draft a generalized title, tags, question, and resolution while stripping personal names, mentions, emails, phone numbers, and IDs. Drafts are cached per transcript, support instant skip (with an 18-second server timeout), skip AI automatically if any participant opted out, and flag similar existing memories to prevent duplicates.
- **Scope, Audience & Graph:** New promoted memories default to `support` scope (triage only) and can be opened to `general` (Server Knowledge + Support Desk). Manage tags, `[[WikiLink]]` connections, the interactive **Memory Graph**, revisions, AI compaction, and archive recovery in **Dashboard → Knowledge Base** (`/dashboard/<id>/knowledge`).

## Live Queue & Settings

- **Live Web Queue (`/dashboard/<id>/support/queue`):** Filter by status or memory state, watch live streaming transcripts, reply to Discord threads from the browser, escalate, close, reopen, or promote tickets to Memories.
- **Settings (`/dashboard/<id>/support/settings`):**
  - **Open Tickets Cap:** Maximum open tickets per user (`0` = unlimited), up to your plan cap in [Support desks](/docs/reference/pricing#support-desks).
  - **Inactivity Timeout:** Auto-close idle tickets within the range in [Support desks](/docs/reference/pricing#support-desks), or `0` to disable.
  - **Reopen Ping Cooldown:** Rate-limits staff notifications when a ticket is reopened repeatedly.
  - **Transcript Retention:** Closed ticket transcripts are kept for a server-configurable period (30 days by default, bounded by [Support desks](/docs/reference/pricing#support-desks)) before automatic purge.

![Support Desk AI triage and escalation](/images/feature_supportdesk_ai_escalation.png)
