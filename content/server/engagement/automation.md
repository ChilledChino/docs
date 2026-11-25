# Server Automation (Workflows)

Build **Trigger → Conditions → Actions** rules in [`/automate`](/docs/reference/commands) or **Dashboard → Workflows** (`/dashboard/<id>/automation`).

## Triggers, Conditions & Actions

| Part | Supported options |
|---|---|
| **Triggers** | Member joins, Member leaves, Message sent, Reaction added, Role changed, Server boosted, Joins voice, Leaves voice, Levels up, Quest completed (`quest_complete`), Giveaway won (`giveaway_win`), Form accepted (`form_accepted`), Member birthday (`birthday`), Schedule (`5` to `10,080` minutes) |
| **Condition Fields** | Message content, Member, Channel, Role changed, Emoji, Is bot, Role added or removed, Member has role, Account age (days), Days in server, New level, Hour and weekday (UTC) |
| **Operators** | Is, Contains, Starts with, Regex, Is one of, and for numbers: Is more than, Is less than |
| **Actions** | Send a message, Reply in the same channel, DM the member, Add role, Remove role, Give reward (`give_reward`: Aserith Coins, XP, shop item, or role), Time the member out, Delete the message, React, Create reminder |
| **Message variables** | `{user}` (mention), `{username}`, `{server}`, `{memberCount}`, `{channel}`, `{role}`, `{level}` |

The builder only offers what fits the trigger: replies need an event in a channel (message, reaction, voice, level up), deleting and reacting need a message, and schedule rules cannot act on a member (so `give_reward` requires a member trigger).

### Waiting before an action

Any action can wait up to **30 days** before it runs (for example "10 minutes after someone joins, give them the Member role"). Waiting actions are saved, so a bot restart does not lose them. Deleting or turning off the rule cancels what it was waiting to do.

### Safety

- Bots and Aserith's own automations never trigger rules, so rules cannot loop. A role-change rule that adds or removes a role must be limited to a different role.
- Messages can only ping the member who caused the event, never roles or `@everyone`.
- Role changes and timeouts respect Aserith's place in the role list; the server owner and administrators cannot be timed out.
- A DM always says which server sent it. Members with DMs closed are skipped and the run log says so.
- If one action fails, the others still run. Every failure is listed in the rule's run log.

## Drafting with AI & Testing

- **AI Rule Draft:** Describe what you want in [`/automate`](/docs/reference/commands) (`draft`) or `/dashboard/<id>/chat` (`Automation` mode). Chino outputs a validated rule card with **Create (turned off)**, **Create and turn on**, or **Discard**.
- **Visual Builder, Simulator & Diffs:** Build workflows on a node canvas or mobile step list, test rules against sample events without running Discord actions, and compare rule revisions in `/dashboard/<id>/automation`.

## Limits & Rate Caps

| Limit | Cap |
|---|---|
| Max rules per server | **25** |
| Max conditions / actions per rule | **8** conditions / **5** actions |
| Max text length / rule name | **1,900** chars / **80** chars |
| Max delay | **30 days** (43,200 minutes) |
| Max timeout | **28 days** |
| Waiting actions per server | **5,000** |
| Rate limits | **300/hr** (joins, leaves, role changes, boosts, level ups, feature triggers), **60/hr** (messages, reactions, voice, schedules), ceiling **600/hr** |
