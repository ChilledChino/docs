# Social Alerts

Post automatic alerts to Discord when creators upload videos, go live, post updates, or ship code. Configure feeds in [`/configure`](/docs/reference/commands) (`socialalerts`) or **Dashboard → Social Alerts** (`/dashboard/<id>/socialalerts`).

## Supported Platforms & Events

Every feed uses **explicit event toggles** so you choose exactly which notifications post. Old content published before a feed is added is never re-posted.

| Platform | Delivery mode | Supported events |
|---|---|---|
| **YouTube** | WebSub push + RSS polling fallback | New videos (`video`) |
| **Twitch** | EventSub webhooks + polling | Stream live (`stream_online`), stream offline (`stream_offline`), channel update (`channel_update`), cheers/bits (`channel_cheer`) |
| **Bluesky** | Polling | New posts (`post`) |
| **GitHub** | Polling | Releases (`release`), issues opened (`issue_opened`), PRs opened (`pr_opened`), PRs merged (`pr_merged`), pushes (`push`) |

### Twitch Cheers Approval

`channel_cheer` stays **off** until explicitly enabled and requires the Twitch broadcaster's consent:

1. Enable cheers on the Twitch feed to generate a streamer authorization link.
2. The streamer opens the link, signs in with the matching Twitch account, and approves (or declines/revokes) cheer access for your server.

## Feed Controls & Reliability

- **Custom Message & Role Ping:** Customize the notification text (or start from quick templates) and optionally ping an assignable role.
- **Test, Pause & Resume:** Send a sample test notification (30-second cooldown, without pinging roles), or pause and resume any feed from Discord or the dashboard.
- **Offline Backlog Draining:** If Aserith reconnects after downtime, queued alerts drain smoothly at up to 1 message per Discord channel every 2 seconds instead of being dropped.
- **Permissions:** Managed via the delegable **Social alerts** [dashboard module](/docs/reference/permissions). Plan limits apply (see [Pricing and Limits](/docs/reference/pricing)).

## Delivery Health States

Each feed displays its delivery mode (`WebSub + RSS`, `Polling + EventSub`, `RSS polling`, or `Polling`) and live health state:

| Status | Meaning |
|---|---|
| **Healthy** | Polling and any required push/EventSub subscriptions are active |
| **Starting** | Feed was just added or is waiting for its first check/subscription |
| **Stale** | Last check is overdue compared to the platform polling interval |
| **Attention** | Last check or push/EventSub subscription returned an error or was revoked |
| **Paused** | Feed is disabled by an admin |
| **Muted** | Feed is enabled but has no events selected |
