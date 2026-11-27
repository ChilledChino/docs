# Server Automation (Workflows)

Build **Trigger → Conditions → Actions** rules visually or from plain English in [`/automate`](/docs/reference/commands) or **Dashboard → Workflows** (`/dashboard/<id>/automation`).

## Triggers, Conditions & Actions

| Part | Supported options |
|---|---|
| **Triggers (14)** | Member joins, Member leaves, Message sent, Reaction added, Role changed, Server boosted, Joins voice, Leaves voice, Levels up, Quest completed (`quest_complete`), Giveaway won (`giveaway_win`), Form accepted (`form_accepted`), Member birthday (`birthday`), Schedule (`5` to `10,080` minutes) |
| **Condition Fields (12)** | Message content, Member, Channel, Role changed, Emoji, Is bot, Role added or removed, Member has role, Account age (days), Days in server, New level, Hour and weekday (UTC) |
| **Operators (7)** | Is, Contains, Starts with, Regex, Is one of, plus for numbers: Is more than, Is less than |
| **Actions (10)** | Send a message, Reply in the same channel, DM the member, Add role, Remove role, Give reward (`give_reward`: Aserith Coins, XP, shop item, or role), Time the member out, Delete the message, React, Create reminder |
| **Message Variables** | `{user}` (mention), `{username}`, `{server}`, `{memberCount}`, `{channel}`, `{role}`, `{level}` (with `{` autocomplete in the builder) |

The builder automatically filters options to match the chosen trigger: replies require an in-channel event, deleting and reacting require a message, and schedule triggers cannot target an individual member (so `give_reward` requires a member trigger).

## Persistent Delayed Actions

Any action can wait up to **30 days** before running (for example, assigning a role 10 minutes after someone joins). Pending delayed actions are persisted in the database so bot restarts never lose them. Disabling or deleting a rule cancels its pending actions automatically.

## Built-In Safety

- **No Infinite Loops:** Bots and Aserith's own automation actions never trigger rules. A role-change rule that adds or removes a role must target a different role.
- **No Mass Pings:** Automation messages can only mention the member who triggered the event, never roles or `@everyone`.
- **Hierarchy Enforcement:** Role changes and timeouts respect Aserith's role position; server owners and administrators cannot be timed out.
- **Transparent DMs:** Every automation DM identifies which server sent it. Members with closed DMs are skipped and noted in the run log.
- **Isolated Action Failures:** If one action fails, remaining actions still execute, and every failure is recorded in the rule's run log.

## Visual Builder, AI Drafting & Simulation

- **Desktop Canvas & Mobile Editor:** Build rules on a draggable node canvas with an inspector drawer (or a keyboard-accessible step editor on desktop and mobile), start from built-in **templates**, and handle concurrent edits cleanly with revision conflict recovery.
- **AI Rule Drafting:** Describe what you want in [`/automate`](/docs/reference/commands) (`draft`) or `/dashboard/<id>/chat` (`Automation` mode). Chino outputs a validated rule card with **Create (turned off)**, **Create and turn on**, or **Discard**.
- **Event Simulator & Version History:** Test rules against sample events without touching Discord, and inspect revision diffs in `/dashboard/<id>/automation`.

## Limits & Rate Caps

| Limit | Cap |
|---|---|
| Max rules per server | **25** |
| Max conditions / actions per rule | **8** conditions / **5** actions |
| Max message text / rule name | **1,900** chars / **80** chars |
| Max action delay | **30 days** (43,200 minutes) |
| Max timeout duration | **28 days** |
| Pending delayed actions per server | **5,000** |
| Hourly execution caps | **300/hr** (joins, leaves, role changes, boosts, level-ups, feature triggers), **60/hr** (messages, reactions, voice, schedules), overall ceiling **600/hr** |
