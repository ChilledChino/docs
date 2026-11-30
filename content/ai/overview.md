# AI Chat & Modes

Aserith's AI character, **Chino**, answers questions, summarizes channels, triages support tickets, drafts workflows and forms, and plans server changes using only data the server and asker may access. Chino **never modifies a server by itself**.

## The Eight AI Features

| Feature | What it does | Where to use | Who can use it |
|---|---|---|---|
| **Chat** | Everyday conversation with server read tools, personal tools, and public research | [`/ask`](/docs/reference/commands), `/chat`, `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Server Knowledge** | Grounded answers strictly from approved sources and Memories with citations | [`/ask-server`](/docs/reference/commands), `/chat/<slug>` | Configurable (*Admins*, *Members*, *Public*) ([details](/docs/ai/knowledge)) |
| **Catch Up** | Summarizes recent messages in one channel (up to 15 citations) | [`/catchup`](/docs/reference/commands), `/dashboard/<id>/chat` | Configurable (*Admins*, *Members*) |
| **Support AI** | Triages private Support Desk threads from knowledge and escalates to staff | Private ticket threads | Configurable (*Admins*, *Members*) ([details](/docs/server/support/triage)) |
| **Automation** | Drafts event-condition-action workflow rules for review | [`/automate`](/docs/reference/commands) (`draft`), `/dashboard/<id>/chat` | Admins only (always) ([workflows](/docs/server/engagement/automation)) |
| **Server Setup** | Plans channel and role changes for admin approval | [`/setup`](/docs/reference/commands), `/dashboard/<id>/chat` | Admins only (always) |
| **Form Helper** | Drafts multi-page forms, `showIf` branching, and Decor themes inside Forms | `/dashboard/<id>/forms` | Admins only (always; requires Forms module) |
| **Docs Help** | Answers documentation questions and highlights dashboard controls | `/docs` assistant (Ask Chino) | Everyone (guests included) |

## Models & Automatic Routing

Pick a model alias next to the send button, or leave it on **Auto**:

- **Auto Routing:** Matches model strength to the task within your plan. Harder tasks (*Server Setup*, *Automation*, *Form Helper*) receive stronger models; quick chat uses lighter ones.
- **Automatic Failover:** If a model degrades or fails before streaming tokens, Aserith fails over cleanly to another healthy model.
- **Aliases Only:** Underlying model and provider names stay private. Allowances and limits are listed in [Pricing and Limits](/docs/reference/pricing).

## Custom AI Characters

Customize Chino's tone without altering safety rules, tools, or permissions:

- **Personal Character:** Set a custom name (up to **40 chars**) and description (**10-1,500 chars**) in [`/account`](/docs/reference/commands) (`ai`) or chat settings. Applies to your private chats.
- **Server Character:** Admins with the **AI** [module](/docs/reference/permissions) can set a server character in `/dashboard/<id>/ai` (availability shown in [Pricing and Limits](/docs/reference/pricing)). Overrides personal/default characters for server answers.
- **Safety Boundaries:** Descriptions are fenced as style guidance only and screened against rule-override attempts.

## AI Tools & Public Research

Manage per-feature tool categories in **Dashboard → AI Tools** (`/dashboard/<id>/ai-tools`) and your personal settings (`/me/settings` or [`/account`](/docs/reference/commands)):

- **How Toggles Work:** Core tools (server info, readable channels/forums, knowledge, drafting, moderator handoff) stay locked on. Optional categories follow who owns them:
  - **Shared (User + Server, stricter OFF wins):** `web_search` (SearXNG public web search with live expandable search activity and cited source chips), `url_reader` (opens public links; when `web_search` is on and `url_reader` is off, opens only exact URLs found by `search_web`), `github` (public repo search, files, issues, PRs), `youtube` (public video metadata only), and `activity_stats` (aggregate server counts up to 93 days).
  - **User Only:** `personal_tools` (manage your own [DM reminders](/docs/personal/reminders) and [Together plans](/docs/together/plans) in interactive chat). Servers cannot disable this for you.
  - **Server Only:** `support_close` (lets Support AI close resolved tickets when confirmed by the member).
- **Privacy & Caps:** Public web page reads cap at **4 pages** and **20,000 characters** across up to **5 HTTPS redirects** with public DNS checks (private IPs blocked). External hosts receive only the query or URL, never user/server IDs or chat history. Public research is **never enabled** for guests, Server Knowledge, Support Desk, or scheduled runs.

## What Chino Can Read & Pictures

- **Channels & Forums:** Readable only when **both** enabled under **Chat & Catch Up** (`/dashboard/<id>/ai-chats`) **and** readable by the asker in Discord. Public channel replies never expose private threads.
- **Discord Replies & Opt-Outs:** Replying to a message while DMing or @mentioning Chino includes that single message (for that turn only) unless its author [opted out](/docs/privacy/overview). Opted-out users' messages and forum posts are always skipped.
- **Pictures:** Sent only when **your personal switch**, **the server's switch**, and **your plan** allow it (caps in [Pricing and Limits](/docs/reference/pricing#messages-and-pictures)). Guests cannot send images.

## Safe Server Changes & Interactive Docs Help

- **Server Setup ([`/setup`](/docs/reference/commands)):** Starts with *"What may Chino change?"* and outputs an approval card (`Manage Server` required). Nothing runs until **Approve** is clicked.
- **Automation & Form Drafts:** Output preview cards only; nothing saves until you click Create/Apply.
- **Interactive Docs Assistant (`/docs`):** Reads public docs and live `/docs/reference/...` pages. For signed-in managers, it can offer to open accessible settings pages and highlight controls without changing any setting.
