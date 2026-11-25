# Playing Music in Discord

**Aserith Player** plays audio from search queries, Spotify links/playlists/albums (up to 1,000 tracks), and direct audio URLs, with automatic SoundCloud fallback when a primary stream source is unavailable.

![Music player and playlists](/images/feature_playlist.png)

## Essential Commands

| Action | Command | Notes |
|---|---|---|
| Play / Enqueue | [`/play`](/docs/reference/commands) | Supports instant autocomplete, chart quick-picks, and SoundCloud fallback |
| View Queue / Now Playing | [`/queue`](/docs/reference/commands), [`/nowplaying`](/docs/reference/commands) | Shows current track, progress bar, and metadata |
| Playback Controls | [`/pause`](/docs/reference/commands), [`/skip`](/docs/reference/commands), [`/stop`](/docs/reference/commands), [`/leave`](/docs/reference/commands) | `Stop` cancels pending requests, clears queue, keeps voice |
| Queue, Seek & Transitions | [`/jump`](/docs/reference/commands), [`/seek`](/docs/reference/commands), [`/crossfade`](/docs/reference/commands), [`/loop`](/docs/reference/commands), [`/shuffle`](/docs/reference/commands), [`/volume`](/docs/reference/commands) | Loop modes: `off`, `track`, `queue`; Crossfade: `1–12s`; Volume: `0–150` |
| All-in-One Panel | [`/music`](/docs/reference/commands) | Tabs: `control`, `playlists`, `effects`, `player` |

## Dedicated Player Channel

Set up in [`/music`](/docs/reference/commands) (`player`) or **Dashboard → Voice & Music → Music Settings** (`/dashboard/<id>/music/settings`):

- **Create or Attach:** Let Aserith create a dedicated player channel or attach to an existing text channel.
- **Typed Requests:** When enabled, any message typed in the player channel is treated as a song search/URL and auto-deleted in batches.
- **Self-Check & Repair:** Dashboard shows channel health (`ready`, `missing_panel`, `missing_channel`, `missing_permissions`) with a one-click **Repair** button.

## DJ Role & Safeguards

- **Voice Co-Presence:** Playback mutations require you to be in the **same voice channel** as Aserith. Read-only views (`/queue`, `/nowplaying`, `/lyrics`) do not.
- **DJ Role:** Restrict playback controls to a specific role or leave open to `@everyone`.
- **Cooldowns:** Configurable per-user (`1–60s`), per-server (`1–10s`), control (`1–10s`), and channel slowmode (`0–21,600s`).
- **Abuse Tripwire:** **5 violations within 30 seconds** triggers a temporary **1-minute** playback block (escalates to **5 minutes** if repeated within 10 minutes). Viewing the queue stays open.
- **Recordings:** Music cannot start while a meeting is [recorded](/docs/server/engagement/recordings) in that server, and a recording cannot start while music plays.
