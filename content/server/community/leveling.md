# Leveling & XP

Reward active members with XP, ranks, and automatic role rewards.

![Leveling and rank card](/images/feature_level_rank.webm)

## Member Commands

| Command | What it does |
|---|---|
| [`/rank`](/docs/reference/commands) `[user]` | Shows your (or another member's) XP, current level, server rank, and Canvas rank card |
| [`/leaderboard`](/docs/reference/commands) | Paginated server XP leaderboard |

## Staff Commands

| Command | What it does |
|---|---|
| [`/xp give`](/docs/reference/commands) `<member> <amount>` | Give a member XP |
| [`/xp take`](/docs/reference/commands) `<member> <amount>` | Take XP away |
| [`/xp set-level`](/docs/reference/commands) `<member> <level>` | Put a member at the start of a level |
| [`/xp reset`](/docs/reference/commands) `<member>` | Set a member's XP and level back to zero |

These need `Manage Server` by default and write access to leveling in [Aserith's permissions](/docs/admin/permissions). Every change is in the audit log and moves reward roles to the new level; it does not announce a level-up or pay level-up coins.

## Configuration

Set up in [`/configure`](/docs/reference/commands) (`leveling`, `rewards`) or **Dashboard → Leveling** (`/dashboard/<id>/leveling` or `/dashboard/<id>/xp`):

- **General:** Enable/disable leveling, set XP gain rates, the custom level-up message, and where level-ups are announced: the level-up channel (nothing is sent until one is picked), where the member leveled up (a voice channel's chat for voice XP), a DM, or not at all.
- **Level-up coins:** Pay a set number of Aserith Coins on every level-up (0 to 10,000).
- **Multipliers:** Boost XP for specific roles or channels.
- **Ignored Lists:** Exclude specific roles or channels (e.g. bot-spam) from earning XP.
- **Role Rewards:** Automatically grant roles (and optional coins, XP, or shop items) when a member reaches a target level (for up to date limits, see [Pricing and Limits](/docs/reference/pricing)). Choose whether members keep every reward up to their level, or only the highest one reached (the old one is swapped for the new).
- **XP boosts:** XP boost items from the shop raise both message and voice XP while they run.
- **Web Leaderboard:** Browse and search the full server leaderboard in the dashboard.
