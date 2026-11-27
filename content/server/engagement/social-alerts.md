# Social Alerts

Post automatic Discord notifications when creators upload videos, go live, post updates, or ship code. Configure feeds in [`/configure`](/docs/reference/commands) (`socialalerts`) or **Dashboard → Social Alerts** (`/dashboard/<id>/socialalerts`).

## Supported Platforms & Events

Every feed uses **explicit event toggles** with **per-event message templates and role-ping settings**, so each notification type can use its own wording and ping behavior. Content published before a feed is enabled is never backfilled or spammed.

| Platform | Delivery mode | Supported events |
|---|---|---|
| **YouTube** | WebSub push + RSS polling (plus Data API classification when configured) | New videos (`video`, default), Shorts (`short`, default), live streams and premieres going live (`live`, default), upcoming scheduled streams (`upcoming`, opt-in when `YOUTUBE_API_KEY` is configured) |
| **Twitch** | EventSub webhooks + polling | Stream live (`stream.online`, default), stream offline (`stream.offline`), channel update (`channel.update`), cheers/bits (`channel.cheer`) |
| **Bluesky** | Polling | New posts (`post`, default) |
| **GitHub** | Polling | Releases (`release`, default), issues opened (`issue_opened`), PRs opened (`pr_opened`), PRs merged (`pr_merged`), pushes (`push`) |

When `YOUTUBE_API_KEY` is configured on the bot, YouTube feeds separate normal uploads (`video`), Shorts (`short`), premieres or live streams (`live`), and opt-in scheduled streams (`upcoming`), tracking upcoming and active broadcasts until they go live. Without a YouTube API key, YouTube feeds detect uploads (`video`) and Shorts (`short`) directly from WebSub and Atom feeds.

## Twitch Cheers Approval & Creator Hub (`/me/twitch`)

Because Twitch requires broadcaster permission to send cheer events, `channel.cheer` starts **off** and uses an explicit approval flow:

1. An admin enables cheers on a Twitch feed in Discord or the dashboard to generate a streamer approval link.
2. The streamer opens the link, signs in with Discord and connects their matching Twitch account, and chooses **Approve** or **Decline**.
3. Streamers can inspect all connected Twitch accounts and approve, decline, or revoke any server's cheer access at any time from **`/me/twitch`**.

## Feed Controls & Reliability

- **Per-Event Messages & Role Pings:** Customize the message template and whether it pings the feed's assignable role independently for each event type (for example, pinging on live alerts while posting offline or title updates silently).
- **Placeholders & Autocomplete:** Type `{` in the dashboard template editor to insert supported placeholders such as `{author}`, `{title}`, `{url}`, `{platform}`, `{event}`, and `{published}`, plus event metadata like Twitch `{category}` and `{viewers}` or GitHub `{repo}`, `{sha}`, and `{commits}`. Raw Twitch cheer messages are never stored or exposed.
- **Test, Pause & Resume:** Send a test notification for any selected event type (30-second cooldown, without pinging roles), or pause and resume any feed from Discord (`/configure`) or the dashboard.
- **Paced Offline Backlog Draining:** If events queue up during downtime, Aserith drains them in publish order at up to 1 message per Discord channel every 2 seconds so alerts arrive cleanly without burst rate-limit drops.
- **Permissions & Caps:** Managed via the delegable **Social alerts** [dashboard module](/docs/reference/permissions). Feed caps follow your server's plan (see [Pricing and Limits](/docs/reference/pricing)).

## Delivery Health States

Each feed shows its active delivery mode (`WebSub + RSS`, `Polling + EventSub`, `RSS polling`, or `Polling`) and live status:

| Status | Meaning |
|---|---|
| **Healthy** | Polling and any required push or EventSub subscriptions are active |
| **Starting** | Feed was just created or is waiting for its initial check or subscription |
| **Stale** | Last check is overdue compared to the platform interval |
| **Attention** | Last check or push/EventSub subscription failed or was revoked |
| **Paused** | Feed was paused by an admin |
| **Muted** | Feed is enabled but has no events selected |
