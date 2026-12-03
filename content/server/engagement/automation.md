# Server Automation (Workflows)

Build **Trigger → Conditions → Actions** rules visually or from plain English in [`/automate`](/docs/reference/commands) or **Dashboard → Workflows** (`/dashboard/<id>/automation`), controlled by the **Automation** [module](/docs/reference/permissions).

## Triggers, Conditions & Actions

| Part | Supported options |
|---|---|
| **Triggers (16)** | Member joins, Member leaves, Message sent, Reaction added, Role changed, Server boosted, Joins voice, Leaves voice, Levels up, Quest completed (`quest_complete`), Giveaway won (`giveaway_win`), Form submitted (`form_submitted`), Form accepted (`form_accepted`), Form denied (`form_denied`), Member birthday (`birthday`), Schedule (`5` to `10,080` minutes) |
| **Condition Fields (13)** | Message content, Member, Channel, Role changed, Emoji, Is bot, Role added or removed, Member has role, Account age (days), Days in server, New level, Hour (UTC), Weekday (UTC) |
| **Operators (7)** | Is, Contains, Starts with, Regex, Is one of, plus for numbers: Is more than, Is less than |
| **Actions (10)** | Send a message, Reply in the same channel, DM the member, Add role, Remove role, Give reward (`give_reward`: Aserith Coins, XP, shop item, or role), Time the member out, Delete the message, React, Create reminder |
| **Message Variables** | `{user}` (mention), `{username}`, `{server}`, `{memberCount}`, `{channel}`, `{role}`, `{level}` (with `{` autocomplete in the builder) |

The builder filters options to match the chosen trigger: replies require an in-channel event, deleting/reacting require a message, and schedule rules cannot target an individual member (so `give_reward` requires a member trigger).

## Persistent Delays & Safety

- **30-Day Delays:** Any action can wait up to **30 days** before running. Pending delays survive restarts and cancel automatically if the rule is disabled or deleted.
- **No Loops or Mass Pings:** Bots and Aserith's own automations never trigger rules. Messages can mention only the triggering member, never roles or `@everyone`.
- **Hierarchy & Fault Isolation:** Role edits and timeouts respect Aserith's role hierarchy (owners and administrators cannot be timed out). If one action fails, remaining actions still run and log details.

## Visual Builder, AI Drafting & Simulation

- **Desktop Canvas & Mobile Editor:** Build rules on a draggable node canvas or keyboard-accessible step editor, start from templates, and recover cleanly from concurrent edit conflicts.
- **AI Rule Drafting:** Describe a rule in [`/automate`](/docs/reference/commands) (`draft`) or `/dashboard/<id>/chat` (`Automation` mode). Eiryn outputs a validated preview card (**Create turned off**, **Create and turn on**, or **Discard**).
- **Simulator & Revisions:** Test rules against sample events without touching Discord, and inspect up to **50** revision diffs per rule.

## Limits & Rate Caps

| Limit | Cap |
|---|---|
| Max rules per server | **25** |
| Max conditions / actions per rule | **8** conditions / **5** actions |
| Max message text / rule name | **1,900** chars / **80** chars |
| Max action delay / timeout | **30 days** (43,200 min) / **28 days** |
| Pending delayed actions per server | **5,000** |
| Hourly execution caps | **300/hr** (member, role, boost, level, feature triggers), **60/hr** (messages, reactions, voice, schedules), overall ceiling **600/hr** |
