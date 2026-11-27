# Getting Started

## 1. Choose How to Add Aserith

| Install type | Where it works | How to add |
|---|---|---|
| **Server Install** | Inside a Discord server | Invite Aserith from `/dashboard` and grant the requested permissions. Missing permissions disable only the features that need them. |
| **User Install (Personal)** | Any server, DMs, and group DMs | Authorize Aserith on your Discord account to use [`/account`](/docs/reference/commands), [`/remind`](/docs/reference/commands), [`/ask`](/docs/reference/commands), [`/together`](/docs/reference/commands), and right-click message actions anywhere. |

## 2. Manage a Server

Every server feature works from **Discord panels** or the **web workspace** (`/dashboard`):

- **In Discord:** Run [`/configure`](/docs/reference/commands), [`/mod`](/docs/reference/commands), [`/music`](/docs/reference/commands), [`/automate`](/docs/reference/commands), [`/economy`](/docs/reference/commands), [`/giveaway`](/docs/reference/commands), [`/voice`](/docs/reference/commands), or [`/record`](/docs/reference/commands).
- **Server Control Center (`/dashboard/<id>`):** Shows live server vitals, a per-module setup checklist, core server settings (language, bot character mode, timezone), plan status, and an RBAC-aware grid of modules you have access to.
- **Navigating the Web Workspace:** Switch between **Chat**, **Manage**, and **Personal** scopes from the rail while keeping your last visited page per section. Open `/explore` to browse every page and tool, or toggle the starry night-sky theme in your theme picker.
- **Who can manage what:** Server owners, `Administrator`, and `Manage Server` have full access. Other roles or members can receive **Read** (browsable with edits disabled) or **Write** access per [module](/docs/reference/permissions) in **Permissions** (see [Dashboard Permissions](/docs/admin/permissions)).

## 3. Turn On AI (Optional)

Server AI starts **off** until an admin enables it. While off, Chino does not read the server or answer mentions (mentions receive one short notice per 30 minutes), and [`/ask`](/docs/reference/commands) runs as a private personal chat that knows nothing about the server.

To enable server AI:

1. Open **Dashboard → AI Settings** (`/dashboard/<id>/ai`) and switch AI on.
2. Enable the features you want ([Chat](/docs/ai/overview), [Server Knowledge](/docs/ai/knowledge), [Catch Up](/docs/ai/overview), [Support AI](/docs/server/support/desks), [Automation](/docs/server/engagement/automation), [Server Setup](/docs/ai/overview)).
3. In **Channels & Memory** (`/dashboard/<id>/ai-chats`), pick which channels Chino may read.
4. In **Permissions & Links** (`/dashboard/<id>/ai-access`), set who can use each feature ([Access Levels & Guest Chat](/docs/ai/access-guests)).

## 4. Need Help?

- Use **Ask Chino** on `/docs` to search documentation or jump directly to dashboard settings.
- Submit a bug report, feedback, or feature request with [`/report`](/docs/reference/commands) in Discord or on `/feedback` (see [Bug Reports, Feedback & Tickets](/docs/support/tickets)).

Not sure where to start? See [I want to...](/docs/goals) for quick recipes by goal.
