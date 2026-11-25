# AI Triage, Escalation & Queue

## Ticket Lifecycle

| Status | Meaning |
|---|---|
| **Active (AI)** | Chino AI is answering using approved [Server Knowledge](/docs/ai/knowledge), reviewed Memories, and thread context |
| **Waiting for staff** | Escalated to staff (user asked for a human, AI couldn't answer, or AI is unavailable) |
| **Staff replied** | A staff member replied from Discord or the web queue |
| **Closed** | Ticket closed by user, staff, AI, or inactivity timeout |

## Automatic Handoff

If server AI is disabled, the user opted out of AI, AI quota is used up, or access is denied, the ticket switches straight to **Waiting for staff**, notifies the member, and pings the configured staff channel.

## Support Desk Memories

Turn resolved staff answers into reusable reviewed knowledge so Chino handles repeat questions accurately:

- **Promote Resolved Tickets:** Any closed ticket with a human staff reply can be promoted to your server's built-in **Memories** source from the ticket queue (`/dashboard/<id>/support/queue`). An optional AI draft summarizes the issue and resolution while anonymizing member names, mentions, emails, phone numbers, and IDs, and highlights similar existing memories to avoid duplicates.
- **Scope & Audience:** Choose whether each memory applies to `support` triage only or `general` ([Server Knowledge](/docs/ai/knowledge) + Support Desk), and keep audience at `members` (default) or `everyone` (`Manage Server` required, audited).
- **Organize, Compact & Recover:** Manage manual and promoted memories in **Dashboard → Knowledge Base** (`/dashboard/<id>/knowledge`) with tags, `[[Title]]` related links, revision history, AI compaction (merges multiple entries while archiving originals), and archive restoration. Active capacity is **100,000 characters** and **200 passages** per server.

## Live Queue & Settings

- **Ticket Queue (`/dashboard/<id>/support/queue`):** Filter by status, read live transcripts, reply directly from the web, promote resolved answers to Memories, or close/reopen tickets.
- **Settings (`/dashboard/<id>/support/settings`):**
  - **Open Tickets Cap:** Open tickets allowed per user (`0` = unlimited), up to the maximum in [Support desks](/docs/reference/pricing#support-desks).
  - **Inactivity Timeout:** Within the range in [Support desks](/docs/reference/pricing#support-desks), or `0` to disable auto-close.
  - **Reopen Ping Cooldown:** Prevents notification spam when tickets are reopened.
  - **Transcript Retention:** Closed transcripts are kept for a default period (configurable per server, see [Support desks](/docs/reference/pricing#support-desks)) before automatic purge.

![Support Desk AI triage and escalation](/images/feature_supportdesk_ai_escalation.png)
