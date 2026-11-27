# Master Feature List

Every live feature in Aserith in one index. Looking for the highlights first? See [Top Features](/docs/top-features), or check [Commands](/docs/reference/commands), [Permissions](/docs/reference/permissions), and [Pricing](/docs/reference/pricing).

## 1. AI & Knowledge Base

| Feature | What it does | How to access |
|---|---|---|
| [**AI Chat, Custom Characters & Public Research**](/docs/ai/overview) | Conversational assistant with server read tools, personal/server custom AI characters, GitHub/YouTube/same-site web research, personal reminder/plan tools, and optional image analysis | [`/ask`](/docs/reference/commands), `/chat`, `/dashboard/<id>/chat` |
| [**Server Knowledge & Memory Graph**](/docs/ai/knowledge) | Grounded Q&A from web docs (up to 50 pages), channels, pins, forums (1-minute live post sync), and reviewed Memories with `[[WikiLink]]` 1-hop retrieval, AI compaction, and an interactive force-directed graph | [`/ask-server`](/docs/reference/commands), `/dashboard/<id>/knowledge`, `/chat/<slug>` |
| [**Channel Catch Up**](/docs/ai/overview) | Ephemeral summary of missed messages in a channel with up to 15 citations | [`/catchup`](/docs/reference/commands), `/dashboard/<id>/chat` |
| [**AI Server Setup**](/docs/ai/overview) | Inspects your server and proposes channel and role change plans for admin approval | [`/setup`](/docs/reference/commands), `/dashboard/<id>/chat` |
| [**AI Automation Drafting**](/docs/server/engagement/automation) | Drafts event-condition-action workflow rules from plain English | [`/automate`](/docs/reference/commands) (`draft`), `/dashboard/<id>/automation` |
| [**Guest Chat & Public Knowledge Links**](/docs/ai/access-guests) | Random, rotatable `/chat/<slug>` links protected by Turnstile for public Server Knowledge Q&A | `/chat`, `/chat/<slug>`, `/dashboard/<id>/ai-access` |
| [**Interactive Docs Assistant**](/docs/ai/overview) | Built-in `/docs` helper (Ask Chino) that reads documentation, navigates to settings you can access, and highlights controls on screen | `/docs` |

## 2. Music & Web DJ

| Feature | What it does | How to access |
|---|---|---|
| [**Standalone Web DJ**](/docs/music/web-dj) | Browser music player with live catalog search, official charts, Spotify Canvas visuals, idle auto-join, drag-and-drop queue, cross-server listening history, and real-time sync | `/music` |
| [**Discord Playback & Dedicated Player Channel**](/docs/music/playback) | Instant JIT 1,000-track Spotify playlist loading, SoundCloud fallback, always-on player channel with auto-cleanup and one-click repair, DJ role, and safeguards | [`/play`](/docs/reference/commands), [`/music`](/docs/reference/commands), `/dashboard/<id>/music/settings` |
| [**Crossfade, Automix & Autoplay**](/docs/music/advanced) | 1-12s server-synced crossfade transitions, automix, and AI-curated (30-track history) or Spotify Radio autoplay | [`/crossfade`](/docs/reference/commands), [`/autoplay`](/docs/reference/commands), `/music` |
| [**Syllable-Synced Lyrics**](/docs/music/advanced) | Live-updating public lyrics card with a 3,800-character sliding window and word/syllable timing | [`/lyrics`](/docs/reference/commands), `/music` |
| [**Audio Effects**](/docs/music/advanced) | Tone, Spatial/8D, Time & Pitch (Nightcore/Vaporwave), Modulation, and Distortion DSP filters | [`/music`](/docs/reference/commands) (`effects`) |
| [**Personal Playlists**](/docs/music/web-dj) | Save, edit, and launch your own playlists across any server | [`/music`](/docs/reference/commands) (`playlists`), `/music/playlists` |

## 3. Moderation, AutoMod & Server Safety

| Feature | What it does | How to access |
|---|---|---|
| [**AutoMod Engine & Visual Rule Graph**](/docs/server/moderation/automod) | 14 real-time rules (including 41 ad types, anti-ghost-ping, and honeypot), 4 presets, 7 actions, and a dry-run tester | [`/mod`](/docs/reference/commands) (`automod`), `/dashboard/<id>/automod` |
| [**Moderation Commands, Warnings & Timeouts**](/docs/server/moderation/commands) | Permanent or timed auto-unban, kick, purge (up to 1,000), slowmode, warning cases, timeouts (up to 28d), and AFK clearing | [`/mod`](/docs/reference/commands), [`/ban`](/docs/reference/commands), [`/kick`](/docs/reference/commands), [`/purge`](/docs/reference/commands), [`/warn`](/docs/reference/commands), `/dashboard/<id>/moderation`, `warnings` |
| [**Member Reports & Audit Logs**](/docs/server/moderation/reports-logs) | Right-click message/member reporting into a staff queue, plus configurable moderator logs, server event logs, and dashboard audit history | Right-click *Report*, [`/mod`](/docs/reference/commands) (`reports`, `adminlogs`, `eventlogs`), `/dashboard/<id>/reports`, `modlogs` |
| [**Public Ban Appeal Portal**](/docs/server/moderation/ban-appeals) | Public web appeal form with custom questions, anti-enumeration protection, 7-day denial cooldown, staff queue, and atomic unban-before-accept | `/dashboard/<id>/appeals`, `/appeal/<id>` |
| [**Snapshots & Opt-In Anti-Nuke**](/docs/server/moderation/snapshots) | Manual and daily role/channel backups, live diff, dependency-ordered selective restore, and 60-second sliding-window anti-nuke protection | `/dashboard/<id>/snapshots` |

## 4. Support Desk

| Feature | What it does | How to access |
|---|---|---|
| [**Multi-Desk Ticket Panels**](/docs/server/support/desks) | Publish button or select-menu panels that open private support threads with custom types, greetings, and per-type notification overrides | [`/configure`](/docs/reference/commands) (`support`), `/dashboard/<id>/support/desks` |
| [**AI Triage, Escalation & Live Web Queue**](/docs/server/support/triage) | Chino triages tickets from Server Knowledge and Memories, hands off to staff automatically on request or failure, streams live transcripts, and auto-closes/purges on schedule | Private ticket threads, `/dashboard/<id>/support/queue`, `settings` |
| [**Ticket-to-Memory Promotion**](/docs/server/support/triage) | One-click Discord and dashboard promotion of resolved tickets into anonymized, reviewed Memories | Closed tickets, `/dashboard/<id>/support/queue`, `/dashboard/<id>/knowledge` |

## 5. Voice Rooms & Voice Recording

| Feature | What it does | How to access |
|---|---|---|
| [**Per-Speaker Voice Recording**](/docs/server/engagement/recordings) | Records voice meetings with a visible opt-out notice, per-speaker audio tracks, talk-time timelines, skip-silence, audio merge, live speaker view, and 7-day auto-deletion | [`/record`](/docs/reference/commands), `/dashboard/<id>/recordings` |
| [**Managed Voice Rooms (Join-to-Create)**](/docs/server/engagement/voice) | Auto-created temporary voice channels with room owner controls, lock/hide/bitrate, blacklists, and auto-cleanup when empty | [`/voice`](/docs/reference/commands), [`/configure`](/docs/reference/commands) (`voice`), `/dashboard/<id>/voice-channels` |

## 6. Onboarding, Roles & Canvas Studio

| Feature | What it does | How to access |
|---|---|---|
| [**Custom Canvas Card Studio**](/docs/server/onboarding/canvas) | Native 1000x300 PNG designer with up to 50 templates, 20 uploaded custom fonts, gradients, avatar decorations, progress bars, and live preview for Welcome, Farewell, Rank, and Profile | `/dashboard/<id>/canvas`, `/dashboard/<id>/canvas/studio` |
| [**Welcome & Farewell Greetings**](/docs/server/onboarding/greetings) | Join and leave messages with `{` placeholder autocomplete, live preview, image URLs, or Canvas cards | [`/configure`](/docs/reference/commands) (`welcome`, `farewell`), `/dashboard/<id>/onboarding` |
| [**Autoroles & Role Menus**](/docs/server/onboarding/roles) | Join roles plus reaction and button self-role menus with allow/block lists and role-hierarchy checks | [`/configure`](/docs/reference/commands) (`roles`, `joinroles`), `/dashboard/<id>/roles` |

## 7. Leveling, Economy, Quests & Giveaways

| Feature | What it does | How to access |
|---|---|---|
| [**Leveling & XP**](/docs/server/community/leveling) | Message and voice XP, role/channel multipliers, ignored lists, stacking or highest-only role rewards, level-up coins, Canvas rank cards, and web leaderboards | [`/rank`](/docs/reference/commands), [`/leaderboard`](/docs/reference/commands), [`/xp`](/docs/reference/commands), `/dashboard/<id>/leveling` |
| [**Economy, Usable Shop & Rewards Everywhere**](/docs/server/community/economy) | Aserith Coins, daily/work/pay/rob, 9 shop item types (boosts, shields, loot boxes, temporary roles, redeemables), and unified rewards across 7 features | [`/economy`](/docs/reference/commands), [`/daily`](/docs/reference/commands), [`/work`](/docs/reference/commands), [`/use`](/docs/reference/commands), `/dashboard/<id>/economy`, `shop` |
| [**Aserith Quests**](/docs/server/community/economy) | Rotating daily server quests with automatic coin, XP, item, or role rewards | [`/quests`](/docs/reference/commands), `/dashboard/<id>/quests` |
| [**Giveaways & Lucky Draw**](/docs/server/community/giveaways) | [Requirement-gated](/docs/server/community/giveaways-requirements) giveaways with Random, Manual, or interactive web number-board [Lucky Draw](/docs/server/community/giveaways-lucky-draw) and public pages | [`/giveaway`](/docs/reference/commands), `/dashboard/<id>/giveaway`, `/giveaway/<id>/<giveawayId>` |
| [**Birthdays, Mini-Games & AFK**](/docs/server/community/birthdays-games) | Automated birthday announcements and gifts, trivia Quiz, multiplayer TypeRacer (WPM), and AFK notices | [`/birthday`](/docs/reference/commands), [`/quiz`](/docs/reference/commands), [`/typeracer`](/docs/reference/commands), [`/afk`](/docs/reference/commands), `/dashboard/<id>/birthdays`, `community` |

## 8. Automation, Analytics, Alerts & Engagement

| Feature | What it does | How to access |
|---|---|---|
| [**Visual Workflows (Server Automation)**](/docs/server/engagement/automation) | Node canvas and mobile step editor with 14 triggers, 12 condition fields, 10 actions, persistent delays up to 30 days, event simulator, version diffs, and AI drafting | [`/automate`](/docs/reference/commands), `/dashboard/<id>/automation` |
| [**Analytics, Cohort Retention & AI Digests**](/docs/server/engagement/analytics) | Time-series activity charts, 7-day and 30-day join cohorts, quiet-member tracking, and scheduled reports with anonymized AI conversation summaries | [`/analytics`](/docs/reference/commands), `/dashboard/<id>/analytics`, `analytics-settings` |
| [**Multi-Platform Social Alerts & Twitch Creator Hub**](/docs/server/engagement/social-alerts) | YouTube (WebSub + RSS), Twitch (EventSub + broadcaster-approved cheers), Bluesky, and GitHub (releases, issues, PRs, pushes) with explicit event toggles, delivery health, and paced backlog draining | [`/configure`](/docs/reference/commands) (`socialalerts`), `/dashboard/<id>/socialalerts`, `/me/twitch` |
| [**Forms & Staff Applications**](/docs/server/engagement/forms) | Modal forms (1-5 questions) with Apply buttons, Discord and web review, applicant DMs, automatic role/reward grants, and automation hook | `/dashboard/<id>/forms` |
| [**Keyword Alerts**](/docs/server/engagement/keyword-alerts) | Member-configured DM alerts with snippet and jump link when watched words appear in visible channels, with anti-spam caps and admin channel scopes | [`/keywords`](/docs/reference/commands), `/dashboard/<id>/keyword-alerts` |
| [**Auto Response, Starboard, Counters & Announcements**](/docs/server/engagement/tools) | Keyword auto-replies, live starboard with optional rewards, 14+ live stat voice counters, and scheduled channel announcements | [`/configure`](/docs/reference/commands), `/dashboard/<id>/auto-response`, `engagement`, `counters`, `announcements` |

## 9. Aserith Together

| Feature | What it does | How to access |
|---|---|---|
| [**Group Plans & Availability Grids**](/docs/together/plans) | Coordinate game, study, and watch plans with reusable templates, invite codes, 7-day 30-minute availability grids, and overlap ranking | [`/together`](/docs/reference/commands), `/together` |
| [**Ranked Voting, Sessions & Voice Handoff**](/docs/together/sessions) | Instant-Runoff ranked-choice voting, RSVPs, member-only SVG share cards, and one-click Discord voice room + music launch | [`/together`](/docs/reference/commands), `/together/<id>` |

## 10. Personal Tools & Workspace

| Feature | What it does | How to access |
|---|---|---|
| [**Right-Click AI Actions**](/docs/personal/context-actions) | Ephemeral Ask Chino, Explain, Summarize, and Translate on any message in any server, DM, or group DM with follow-up modals | Right-click *Apps* |
| [**Natural-Language & Link-Only Reminders**](/docs/personal/reminders) | One-off and DST-aware recurring DM reminders from Discord, web, AI chat, or right-click link-only message capture | [`/remind`](/docs/reference/commands), Right-click *Remind me*, `/me/reminders` |
| [**Account, Languages, Character Modes & Workspace**](/docs/personal/account) | Dynamic languages (`en-US`, `ja-JP`, `id-ID`, or follow Discord), bot character modes (`Normal`, `Maid`), Server Control Center, `/explore` directory, starry theme, session manager, and AI Studio metadata logs | [`/account`](/docs/reference/commands), `/me`, `/me/settings`, `/me/security`, `/me/studio`, `/explore` |
| [**Utilities, Lookups & Fun**](/docs/personal/utilities) | Urban Dictionary, IP lookup, movie search, translation, anime/animal/booru images, `/server` inspector, `/user info`, and `/info` | [`/define`](/docs/reference/commands), [`/ip`](/docs/reference/commands), [`/movie`](/docs/reference/commands), [`/translate`](/docs/reference/commands), [`/anime`](/docs/reference/commands), [`/animal`](/docs/reference/commands), [`/booru`](/docs/reference/commands), [`/server`](/docs/reference/commands), [`/user info`](/docs/reference/commands) |

## 11. Permissions, Backups, Plans & Support

| Feature | What it does | How to access |
|---|---|---|
| [**3-Level Dashboard RBAC & Diagnostics**](/docs/admin/permissions) | `None`, `Read`, or `Write` grants per role or member across web and Discord panels, read-only browsing, View As, and Why Can't I? traces | `/dashboard/<id>/permissions` |
| [**Settings Backup & Revision Rollback**](/docs/admin/backup-revisions) | Permission-checked JSON export/import with dry-run validation, plus draft/publish/diff/rollback history (up to 50 revisions) | `/dashboard/<id>/insights` |
| [**User-Owned Premium & Server Sponsorships**](/docs/admin/plans) | Account-owned subscriptions with prorated upgrades, server share slots, shareable sponsorship links, free trials, and gifts | [`/account`](/docs/reference/commands) (`premium`), `/premium`, `/me/subscription` |
| [**Bug Reports & Feedback Tickets**](/docs/support/tickets) | Submit bug reports, feedback, or feature requests with optional Discord DM reply notifications | [`/report`](/docs/reference/commands), [`/tickets`](/docs/reference/commands), `/feedback`, `/tickets` |
