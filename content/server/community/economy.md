# Economy, Shop & Quests

Run a server currency (**ChinoCoins**) with a role-integrated shop and rotating daily quests.

![Economy shop and daily quests](/images/feature_economy_shop_quest.webm)

## Member Commands

| Command | What it does |
|---|---|
| [`/daily`](/docs/reference/commands) | Claim your daily ChinoCoins reward |
| [`/work`](/docs/reference/commands) | Work a shift to earn ChinoCoins (on cooldown) |
| [`/pay`](/docs/reference/commands) `<user> <amount>` | Transfer ChinoCoins to another member |
| [`/rob`](/docs/reference/commands) `<user>` | Attempt to steal ChinoCoins (risks a penalty on failure) |
| [`/profile`](/docs/reference/commands) `[user]` | View balance, quest progress, and badges |
| [`/inventory`](/docs/reference/commands) `[user]` | View owned shop items, what each one does, and your running boosts |
| [`/use`](/docs/reference/commands) `<item>` | Use an item from your inventory (boosts, loot boxes, shields, temporary roles, rewards) |
| [`/quests`](/docs/reference/commands) | View today's active server quests and progress |
| [`/economy`](/docs/reference/commands) | All-in-one panel (`wallet`, `inventory`, `shop`, `settings`) |

## Shop & Quests Admin

Configure in [`/economy`](/docs/reference/commands) (`settings`) or **Dashboard → Economy / Shop / Quests** (`/dashboard/<id>/economy`, `/shop`, `/quests`):

- **Rates:** Starting balance, per-message coin rate, daily reward amount, and quest reward amount.
- **Shop Items:** Create items with prices, stock/inventory caps and a type (for up to date limits, see [Pricing and Limits](/docs/reference/pricing)). See the item types below.
- **Daily Quests:** Rotating daily pool for activities like winning quizzes, running commands, and spending coins (for up to date limits, see [Pricing and Limits](/docs/reference/pricing)).
- **Inventory Admin:** Inspect or adjust member balances and items from the dashboard.

## Item Types

Roles and XP apply the moment an item is bought. Every other type goes to the member's inventory and works when they run `/use`.

| Type | What `/use` does | Settings |
|---|---|---|
| **Ordinary** | Nothing, it is a collectible | None |
| **Role** | Gives the role on purchase, for good | Role |
| **XP** | Gives XP on purchase | 1 to 500 XP |
| **Temporary role** | Gives the role, Chino takes it back when the time is up | Role, 1 to 720 hours |
| **Coin boost** | More ChinoCoins from messages, `/daily` and `/work` | 10 to 300%, 1 to 168 hours |
| **XP boost** | More XP from messages | 10 to 300%, 1 to 168 hours |
| **Loot box** | A random amount of ChinoCoins | Minimum and maximum, up to 100,000 |
| **Rob shield** | Nobody can `/rob` the member | 1 to 168 hours |
| **Redeemable** | Posts in a staff channel so a moderator hands out the reward (a custom emoji, a shout-out, anything) | Staff channel |

- One boost, shield or temporary role of each kind runs at a time. Using a second one while the first is active is refused and keeps the item.
- A temporary role the member already has is refused, so its end never removes a role they own.
- If Discord refuses a temporary role or the staff post, the item is given back.
