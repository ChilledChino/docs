# AI Chat & Modes

Aserith's AI character, **Chino**, answers questions, summarizes channels, drafts automations, and plans server changes. Chino uses only data the server and the person asking are allowed to see, and **never modifies a server by itself**.

## The Six AI Features

| Feature | What it does | Where to use | Who can use it |
|---|---|---|---|
| **Chat** | Everyday questions with server-aware read tools and optional public research tools | [`/ask`](/docs/reference/commands), `/chat`, `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Server Knowledge** | Answers strictly from approved sources and Memories with citations | [`/ask-server`](/docs/reference/commands), `/chat/<slug>` | Configurable (*Admins*, *Members*, *Public*) ([details](/docs/ai/knowledge)) |
| **Catch Up** | Summarizes recent messages in one channel (max 15 citations) | [`/catchup`](/docs/reference/commands), `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Automation** | Drafts event-condition-action rules for review | [`/automate`](/docs/reference/commands) (`draft`), `/dashboard/<id>/chat` | Admins only ([workflows](/docs/server/engagement/automation)) |
| **Server Setup** | Plans channel and role changes for approval | [`/setup`](/docs/reference/commands), `/dashboard/<id>/chat` | Admins only (always) |
| **Docs Help** | Answers questions about Aserith and highlights dashboard UI | `/docs` assistant (Ask Chino) | Everyone (guests included) |

## Models

Pick a model from the menu or leave it on **Auto**. **Auto** picks a stronger model for harder tasks like *Server Setup* and *Automation* and a lighter model for quick chat, within your plan's limits (for up to date data, see [Pricing and Limits](/docs/reference/pricing)).

## What Chino Can Read

- **Channels:** Readable only when **both** an admin added the channel in **Channels & Memory** (`/dashboard/<id>/ai-chats`) **and** the asker has Discord permission to read it.
- **Forum Channels:** Forum posts are listed, searched by title/tags, and read under the same two conditions.
- **Public Replies:** In a public Discord channel, Chino only reads what that channel's audience can see; private threads are never read there.
- **Discord Replies:** When you reply to a message in the same channel and DM or @mention Chino, Chino can use that replied-to message (and its supported images, within image limits) while respecting the author's AI opt-out.
- **Opt-Outs:** Messages from anyone who [opted out of AI](/docs/privacy/overview) are skipped, and their names/mentions are never resolved.
- **Personal Tools:** Signed-in users in interactive Personal or Server chat can ask Chino to list, create, snooze, or cancel their own [DM reminders](/docs/personal/reminders) and list or create their own [Aserith Together plans](/docs/together/plans).

## Public Research Tools

In interactive **Chat**, **Ask Chino**, and message summaries, Chino can look up public external sources when you share a URL or ask to inspect a public project:

- **GitHub:** Search public repositories, browse files, read bounded source excerpts, inspect issues and pull requests (including changed files and patches), and run repository-scoped code search when configured.
- **YouTube:** Fetch public video metadata (title, channel, description, stats). Captions/transcripts are not fetched unless publicly accessible, and Chino will not claim a transcript it cannot read.
- **Public Web Pages:** Run a short, request-only same-site read capped at **4 pages** and **20,000 characters**, following up to **5 HTTPS redirects** with public DNS checks (private-network targets are blocked).
- **Per-User & Per-Server Toggles:** Configure which providers are allowed in your personal AI settings ([`/account`](/docs/reference/commands) or `/me/settings`) and per server ([`/configure`](/docs/reference/commands) or `/dashboard/<id>/ai`). Inside a server, **both** the user and the server must allow a provider; in DMs or personal chat, only your personal setting applies.
- **Citations & Boundaries:** Returned links are cited directly. External text is treated as untrusted evidence, is never saved or logged, and providers receive only the search query or URL (never your identity, server ID, or chat). Public research tools are **never enabled** for guests, Server Knowledge, scheduled runs, or Support Desk.

## Pictures

An image reaches Chino only when **your personal switch**, **the server's switch**, and **your plan** all allow it.

- **Where:** In chat, in DMs to Chino, and in messages that @mention Chino.
- **Blocked:** If pictures are off, Chino still answers your text and says it could not see the picture.
- **Limits:** A few pictures per message, each up to a size limit (`PNG`, `JPEG`, `WebP`, `GIF`). See [Messages and pictures](/docs/reference/pricing#messages-and-pictures).
- **Guests:** Cannot send images.

## Safe Server Changes

- **Server Setup ([`/setup`](/docs/reference/commands)):** Starts by asking *"What may Chino change?"*, inspects the server, and outputs an approval card. Requires `Manage Server` (and bot `Manage Channels` + `Manage Roles`). Nothing runs until you press **Approve**.
- **Automation Drafts:** Outputs a validated rule card with **Create (turned off)**, **Create and turn on**, or **Discard**.
