# AI Chat & Modes

Aserith's AI character, **Chino**, answers questions, summarizes channels, triages support tickets, drafts automations, and plans server changes. Chino uses only data the server and the person asking are allowed to see, and **never modifies a server by itself**.

## The Seven AI Features

| Feature | What it does | Where to use | Who can use it |
|---|---|---|---|
| **Chat** | Everyday questions with server-aware read tools, personal tools, and optional public research | [`/ask`](/docs/reference/commands), `/chat`, `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Server Knowledge** | Answers strictly from approved sources and Memories with citations | [`/ask-server`](/docs/reference/commands), `/chat/<slug>` | Configurable (*Admins*, *Members*, *Public*) ([details](/docs/ai/knowledge)) |
| **Catch Up** | Summarizes recent messages in one channel (up to 15 citations) | [`/catchup`](/docs/reference/commands), `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Support AI** | Triages private Support Desk tickets from knowledge and hands off to staff | Private ticket threads | Configurable (*Admins*, *Members*) ([details](/docs/server/support/triage)) |
| **Automation** | Drafts event-condition-action rules for admin review | [`/automate`](/docs/reference/commands) (`draft`), `/dashboard/<id>/chat` | Admins only (always) ([workflows](/docs/server/engagement/automation)) |
| **Server Setup** | Plans channel and role changes for admin approval | [`/setup`](/docs/reference/commands), `/dashboard/<id>/chat` | Admins only (always) |
| **Docs Help** | Answers questions about Aserith and highlights dashboard controls | `/docs` assistant (Ask Chino) | Everyone (guests included) |

## Models & Automatic Routing

Pick a model alias from the selector next to the send button, or leave it on **Auto**:

- **Auto Routing:** Matches model strength to the task within your plan's limits. Harder tasks (e.g. *Server Setup* and *Automation*) automatically receive a stronger model, while quick chat uses a faster one.
- **Automatic Failover:** If a model temporarily degrades or fails before streaming a reply, Aserith automatically fails over to another healthy model so your request completes.
- **Aliases Only:** Underlying model and provider names stay private. Plan allowances are listed in [Pricing and Limits](/docs/reference/pricing).

## Custom AI Characters

Change how Chino sounds without changing its safety rules, tools, or permissions:

- **Personal Character:** Set a custom name (up to **40 characters**) and description (**10 to 1,500 characters**) in [`/account`](/docs/reference/commands) (`ai`) or your chat settings. Applies to your own private chats.
- **Server Character:** Admins with the **AI** module can set a custom server character in **Dashboard → AI Settings** (`/dashboard/<id>/ai`) when supported by the server's plan. For answers about that server (e.g. Server Knowledge), the server character overrides both Chino's default personality and any member's personal character.
- **Safety Boundaries:** Custom character descriptions are fenced as style instructions and screened against rule-override attempts. They adjust tone only and cannot grant extra abilities or bypass restrictions.

## What Chino Can Read

- **Channels:** Readable only when **both** an admin enabled the channel in **Channels & Memory** (`/dashboard/<id>/ai-chats`) **and** the asker has Discord permission to read it.
- **Forum Channels:** Forum posts can be listed, searched by title and tags, and read under the same two conditions.
- **Public Replies:** In a public Discord channel, Chino reads only what that channel's audience can see; private threads are never read there.
- **Discord Replies:** When you reply to a message in the same channel and DM or @mention Chino, Chino can include that one replied-to message (and its supported images, within image limits) while respecting the author's AI opt-out. Replied text is used for that single turn and is never copied into saved chat history.
- **Opt-Outs:** Messages and forum posts from anyone who [opted out of AI](/docs/privacy/overview) are skipped, and their names and mentions are never resolved.
- **Personal Tools:** Signed-in users in interactive Personal or Server chat can ask Chino to list, create, snooze, or cancel their own [DM reminders](/docs/personal/reminders) and list or create their own [Aserith Together plans](/docs/together/plans). Every call is strictly scoped to your own account.

## Public Research Tools

In interactive **Chat**, **Ask Chino**, and message summaries, Chino can look up public external sources when relevant to your conversation:

- **GitHub:** Search public repositories, browse directories, read bounded source excerpts, inspect issues and pull requests (including changed files and patches), and run repository-scoped code search on confirmed public repos.
- **YouTube:** Fetch public video metadata (title, channel, description, stats). Private or edit-gated captions are not fetched, and Chino never claims a transcript it cannot read.
- **Public Web Pages:** Run a bounded, request-only same-site read capped at **4 pages** and **20,000 characters**, following up to **5 HTTPS redirects** with public DNS checks (private-network addresses are always blocked).
- **Per-User & Per-Server Toggles:** Configure allowed providers in your personal settings ([`/account`](/docs/reference/commands) or `/me/settings`) and per server ([`/configure`](/docs/reference/commands) or `/dashboard/<id>/ai`). Inside a server, **both** you and the server must allow a provider; in DMs or personal chat, only your personal setting applies.
- **Privacy & Scope:** External sites receive only the search term or public URL, never your Discord ID, server ID, or conversation text. Returned text is treated as untrusted evidence, is never saved or logged, and only returned source URLs may be cited. Public research is **never enabled** for guests, Server Knowledge, Support Desk, or scheduled runs.

## Pictures

An image reaches Chino only when **your personal switch**, **the server's switch**, and **your plan** all allow it:

- **Where:** Web chat, Ask Chino message actions, DMs to Chino, and @mentions in Discord.
- **When Blocked:** If pictures are off, Chino still answers your text and tells you it could not view the image.
- **Limits:** Up to your plan's image count and size caps (`PNG`, `JPEG`, `WebP`, `GIF`). See [Messages and pictures](/docs/reference/pricing#messages-and-pictures).
- **Guests:** Cannot send images.

## Safe Server Changes & Interactive Docs Help

- **Server Setup ([`/setup`](/docs/reference/commands)):** Always starts by asking *"What may Chino change?"*, inspects your server, and outputs an approval card. Requires `Manage Server` (and bot `Manage Channels` + `Manage Roles`). Nothing changes until you press **Approve**.
- **Automation Drafts:** Outputs a validated rule card with **Create (turned off)**, **Create and turn on**, or **Discard**.
- **Interactive Docs Assistant (`/docs`):** Reads public docs and live reference pages. For signed-in managers, it can offer to open a dashboard settings page you have access to and highlight specific controls step by step. It only navigates and highlights, and never clicks, types, or edits settings.
