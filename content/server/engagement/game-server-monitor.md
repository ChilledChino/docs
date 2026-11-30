# Game Server Monitor

Track availability, player counts, and custom server telemetry from Discord and **Dashboard → Game Server Monitor** (`/dashboard/<id>/game-server-monitor`). Access is controlled by the **Game server monitor** [module](/docs/reference/permissions).

## Data Sources

| Monitor type | Sources | How status (`Online` / `Offline`) is decided |
|---|---|---|
| **Supported game** (`java`, `bedrock`, `source`, `fivem`) | **Poll + optional Push** (hybrid) | Decided by the game probe. Optional API keys push extra `custom.*` metrics alongside probed stats |
| **Custom / unsupported** (`custom`) | **Push only** | Decided solely by incoming API pushes or heartbeats (`{"heartbeat": true}`). Marked offline if no push arrives within `offlineAfterSeconds` |

## Supported Games

| Key | Game | Default port | Protocol & reported metrics |
|---|---|---|---|
| `java` | Minecraft Java | `25565` | TCP Server List Ping (resolves `_minecraft._tcp` SRV records on default port): `players`, `maxPlayers`, `version`, `motd`, `latency` |
| `bedrock` | Minecraft Bedrock | `19132` | UDP RakNet ping: `players`, `maxPlayers`, `version`, `motd`, `latency` |
| `source` | Source Engine | `27015` | UDP A2S_INFO query: `players`, `maxPlayers`, `version`, `name`, `latency` |
| `fivem` | FiveM | `30120` | HTTP status endpoints: `players`, `maxPlayers`, `name`, `mode`, `latency` |

- **Public Addresses Only:** Loopback, private, link-local, metadata, and `.local` / `.internal` targets are blocked on save and on DNS/SRV resolution.
- **Intervals & Limits:** Probe intervals run from `30s` (paid plans) or `60s` (Free plan) up to `24h`. Server limits and history retention follow your plan (see [Pricing and Limits](/docs/reference/pricing)).

## Custom Metrics & API Keys (`mtr_...`)

Create keys after adding a monitor, on its details page (`/dashboard/<id>/game-server-monitor/<serverId>` → **Metric keys**):

1. Pick a key mode:
   - **Aserith plugin:** Give the key a name only. Download the plugin build for your Minecraft loader or proxy at [app.aserith.com](https://app.aserith.com). When it reports metrics, Aserith automatically registers new `custom.*` fields (with friendly labels and units for known metrics, plus safe fallback labels for newer plugin versions) up to **50 custom metrics** per server. Use **Clear unused metrics** to remove stale fields not pinned to status display, charts, or alert rules.
   - **Post myself:** Name the key and declare up to **20** fixed fields (`key`, display `label`, type `number` or `text`, optional `unit`, and whether numbers chart). If two manual keys define the same field key, label/type/unit/chart settings must match.
2. Copy the generated `mtr_...` token right away (only a SHA-256 hash is stored, so it cannot be viewed again).
3. For **Custom / unsupported** monitors, open **Edit** after creating a key to pick which `custom.*` fields show in Discord, choose a chart metric, or set alert rules.

Up to **5 active keys** and **50 custom metrics** (`custom.<key>`) are allowed per monitored server. Rate limits are enforced per key and per server: **1 accepted push per 15s per key** and **5 per 15s per server** on Free plans, or **1 per 10s per key** and **5 per 10s per server** on paid plans. Raw push samples are kept for 48 hours and then thinned to 15-minute buckets for the rest of your retention window.

## Aserith Minecraft Plugin Setup

The official collector supports Bukkit / Spigot / Paper, Folia, Fabric / Quilt (including 26.x), Forge, NeoForge (including 26.x), Sponge, Velocity, BungeeCord, and a standalone Vanilla sidecar:

1. Download the JAR for your server loader from **[app.aserith.com](https://app.aserith.com)**.
2. Place the JAR in your server's `plugins/` or `mods/` directory (or run `java -jar aserith-minecraft-metrics-vanilla-<version>.jar <server-root> <port>` for Vanilla), then start the server once to generate `config/aserith-metrics.toml`.
3. Paste your **Aserith plugin** `mtr_...` token into `config/aserith-metrics.toml` and restart:

```toml
enabled = true
interval_seconds = 15
heartbeat = true
api_keys = ["<mtr_token>"]
base_url = "{{API_BASE_URL}}"
# Omit metric_allowlist to use the curated 18-metric default, or customize:
# metric_allowlist = ["minecraft.tick.observed_tps", "minecraft.players.*", "jvm.heap.*"]
```

## Push Ingest API

> **Base URL:** `{{API_BASE_URL}}` · **Endpoint:** `POST /api/v1/monitor/ingest` · **Rate limit:** 1/15s Free or 1/10s Paid per key (5/window per server) · **Max body:** `32 KB`

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Bearer <mtr_token>` |
| `Content-Type` | Yes | Starts with `application/json` |
| `Idempotency-Key` | No | `1-128` chars (`A-Za-z0-9-_.:`), cached 24 hours. Matching retries return `204`; payload mismatches return `409` |

Send a JSON object with `metrics` (`number` fields require finite JSON numbers; `text` fields take non-empty strings up to 512 chars on manual keys or 128 chars on plugin keys), `heartbeat: true`, or both:

```bash
curl -X POST "{{API_BASE_URL}}/api/v1/monitor/ingest" \
  -H "Authorization: Bearer <mtr_token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: push-1732880000" \
  -d '{"metrics":{"tps":19.8,"memory_used_mb":2048},"heartbeat":true}'
```

| Status | Meaning |
|---|---|
| `204 No Content` | Accepted or matching `Idempotency-Key` replay |
| `400 Bad Request` | Malformed JSON, unknown field on manual key, invalid value type, or bad `Idempotency-Key` |
| `404 Not Found` | Missing, malformed, or revoked key |
| `409 Conflict` | Monitor is paused, or `Idempotency-Key` reused with a different payload |
| `413 Payload Too Large` | Body exceeds `32 KB` |
| `429 Too Many Requests` | Exceeded per-key or per-server push window (`Retry-After: 15` Free or `10` Paid), or repeated invalid-key probes |

## Discord Embeds, Alerts & History

- **Status & Alert Channels:** Pick a status channel for one auto-updating Discord embed (leave empty for dashboard-only), plus an optional alert channel for notifications.
- **Embed Image:** Attach a 24-hour chart for any numeric metric (`players`, `maxPlayers`, `latency`, or numeric `custom.*`) or, for **Minecraft Java** and **Bedrock**, a rendered server MOTD banner with colors, player count, and server icon.
- **Offline Grace & Rules:** Probes wait `offlineAfterSeconds` (`60s-24h`, at least `2x` interval) before marking offline. Set up to **20** per-metric alert rules (`change`, `gte`, `lte`) plus player low/high and down/recovery alerts.
- **Live Analytics:** Monitor details pages plot all numeric metrics with `Auto` (up to 30 days), custom ranges (5 minutes to 400 days, max 2,000 samples), and 30-second live refresh. Retention follows your server's plan in [Pricing and Limits](/docs/reference/pricing).
