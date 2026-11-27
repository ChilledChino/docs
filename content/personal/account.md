# Account, Workspace & Profile

Personal Aserith preferences follow your Discord account everywhere: across servers, DMs, group DMs, and the web workspace at `/me`.

## Languages & Bot Character Modes

Aserith loads languages and character tones dynamically across both Discord and the web:

- **Languages:** Follow your Discord client language automatically, or explicitly pick **English (`en-US`)**, **Japanese (`ja-JP`)**, or **Indonesian (`id-ID`)**.
- **Character Modes:** Switch Aserith's bot voice between **Normal** (default) and **Maid** (polite maid persona) in [`/account`](/docs/reference/commands) (`settings`) or `/me/settings`. Server admins can also set a server default language on the server's General page.

## Discord Panel ([`/account`](/docs/reference/commands))

| Section | What it manages |
|---|---|
| **Start** (`start`) | First-run onboarding checklist and quick shortcuts |
| **Profile** (`profile`) | Discord ID, language, character mode, premium tier/expiry, and **About Me** (up to **300 characters**) |
| **Settings** (`settings`) | Language, bot character mode, and IANA timezone |
| **Privacy & AI** (`privacy`) | Toggles for DM reminders, activity sharing, profile visibility, **AI opt-out**, **AI image analysis**, and **public research tools** (see [Privacy](/docs/privacy/overview)) |
| **AI Settings** (`ai`) | Personal AI character (name up to **40 characters**, description **10 to 1,500 characters**) and preferred model alias |
| **Premium** (`premium`) | Current plan tier, renewal status, and server sponsorships (see [Plans & Limits](/docs/admin/plans)) |
| **What's New** (`whatsnew`) | Latest release notes and links to `/changelog` and `/status` |
| **Dashboard** (`dashboard`) | Direct links to your web workspace pages |

## Web Workspace (`/me` & `/explore`)

- **`/me`:** Personal home with onboarding checklist, next 5 upcoming reminders, and quick links.
- **`/me/settings`:** Manage timezone, language, bot character mode, privacy toggles, AI opt-out, AI image analysis, and public research providers.
- **`/me/security`:** Inspect every active web session (browser, last active time, expiry), revoke individual sessions, or sign out everywhere.
- **AI Studio (`/me/studio`):** Paginated audit metadata of your own AI requests (timestamp, feature, model alias, tokens, duration, status). Prompts and answers are never stored there.
- **Twitch Creator Hub (`/me/twitch`):** Connect or disconnect your Twitch account and approve, decline, or revoke server requests for Twitch cheer alerts (see [Social Alerts](/docs/server/engagement/social-alerts)).
- **Workspace Navigation:**
  - Switch between **Chat**, **Manage**, and **Personal** scopes from the left rail; each section remembers the last page you visited.
  - Open **`/explore`** (or the Explore directory) to search and jump to any personal tool, standalone app, or server module.
  - Toggle the **starry night-sky background** in the workspace theme picker.
  - Keyboard shortcuts: `Alt+M` toggles between Chat and Manage; `Alt+[` and `Alt+]` step across servers.
