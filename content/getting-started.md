# Getting Started

## 1. Choose How to Add Aserith

| Install type | Where it works | How to add |
|---|---|---|
| **Server Install** | Inside a Discord server | Invite Aserith from `/dashboard` and grant requested permissions. Missing permissions disable only the features that need them. |
| **User Install (Personal)** | Any server, DMs, and group DMs | Authorize Aserith on your Discord account to use [`/account`](/docs/reference/commands), [`/remind`](/docs/reference/commands), [`/ask`](/docs/reference/commands), [`/together`](/docs/reference/commands), and right-click message actions anywhere. |

## 2. Manage a Server

Every server feature works from **Discord panels** or the **web workspace** (`/dashboard`):

- **In Discord:** Run [`/configure`](/docs/reference/commands), [`/mod`](/docs/reference/commands), [`/music`](/docs/reference/commands), [`/automate`](/docs/reference/commands), [`/economy`](/docs/reference/commands), [`/giveaway`](/docs/reference/commands), [`/voice`](/docs/reference/commands), or [`/record`](/docs/reference/commands).
- **Server Control Center (`/dashboard/<id>`):** Shows live server vitals, a setup checklist, core settings (language, timezone), plan status, and an access-filtered grid of server modules.
- **Workspace Navigation:** Switch between **Chat**, **Manage**, and **Personal** scopes from the left rail (remembers your last page per section), browse everything in `/explore`, or toggle the starry theme.
- **Permissions:** Server owners, `Administrator`, and `Manage Server` have full access. Delegate `Read` or `Write` access per module in **Permissions** (see [Permissions Reference](/docs/reference/permissions) and [Dashboard Permissions](/docs/admin/permissions)).

## 3. Turn On AI (Optional)

Server AI starts **off** until an admin enables it. While off, Eiryn does not read the server or answer mentions (mentions receive one short notice per 30 minutes), and [`/ask`](/docs/reference/commands) runs as a private personal chat.

1. Open **Dashboard → AI Settings** (`/dashboard/<id>/ai`) and enable AI.
2. Pick which features are on ([AI Chat & Modes](/docs/ai/overview)).
3. In **AI Tools** (`/dashboard/<id>/ai-tools`), toggle optional tool categories like web search, GitHub, YouTube, or activity stats.
4. In **Chat & Catch Up** (`/dashboard/<id>/ai-chats`), select channels Eiryn may read.
5. In **AI Access & Links** (`/dashboard/<id>/ai-access`), set who can use each feature.

## 4. Need Help?

- Use **Ask Eiryn** on `/docs` to search docs or jump directly to dashboard settings.
- Submit bug reports or feature requests via [`/report`](/docs/reference/commands) or `/feedback` (see [Tickets](/docs/support/tickets)).

Quick recipes by task: [I want to...](/docs/goals).
