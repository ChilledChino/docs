# Social Alerts

Post automatic Discord notifications when creators upload videos, go live, post updates, or ship code. Configure feeds in [`/configure`](/docs/reference/commands) (`socialalerts`) or **Dashboard → Social Alerts** (`/dashboard/<id>/socialalerts`).

## Supported Platforms & Events

Every feed uses **explicit event toggles** with **per-event message templates and role-ping toggles**. Content published before a feed is enabled is never backfilled. Up to **10 feeds** per server.

| Platform | Delivery mode | Supported events |
|---|---|---|
| **YouTube** | WebSub push + RSS polling (plus live broadcast metadata when enabled) | New videos (`video`, default), Shorts (`short`, default), live streams and premieres (`live`, default), upcoming scheduled streams (`upcoming`, opt-in) |
| **Twitch** | EventSub webhooks + polling | Stream live (`stream.online`, default), stream offline (`stream.offline`), channel update (`channel.update`), cheers/bits (`channel.cheer`) |
| **Bluesky** | Polling | New posts (`post`, default) |
| **GitHub** | Polling | Releases (`release`, default), issues opened (`issue_opened`), PRs opened (`pr_opened`), PRs merged (`pr_merged`), pushes (`push`) |

## Twitch Cheers Approval & Creator Hub (`/me/twitch`)

`channel.cheer` starts **off** and requires explicit broadcaster approval:

1. Enabling cheers on a Twitch feed generates a streamer approval link.
2. The streamer opens the link, signs in with Discord, connects their matching Twitch account, and chooses **Approve** or **Decline**.
3. Streamers can manage connected Twitch accounts and revoke any server's cheer access anytime at **`/me/twitch`**. Raw cheer messages are never stored or exposed.

## Controls & Reliability

- **Per-Event Templates & Pings:** Set custom templates (`1-500` chars, `{` autocomplete) and role-ping behavior per event type.
- **Test, Pause & Resume:** Send a test post per event (`30s` cooldown, no role ping), or pause/resume feeds from Discord or the dashboard.
- **Paced Backlog Draining:** Offline backlogs drain in publish order at up to 1 message per Discord channel every 2 seconds.
- **Permissions:** Managed via the delegable **Social alerts** [module](/docs/reference/permissions).

## Delivery Health States

| Status | Meaning |
|---|---|
| **Healthy** | Polling and required push or EventSub subscriptions are active |
| **Starting** | Feed was just added or is waiting for its initial check/subscription |
| **Stale** | Last check is overdue compared to the platform interval |
| **Attention** | Last check or subscription returned an error or was revoked |
| **Paused** | Feed is paused by an admin |
| **Muted** | Feed is enabled with no events selected |
