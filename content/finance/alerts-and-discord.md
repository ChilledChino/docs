# Alerts, Server Feeds & Discord Commands

## Price & Signal Alerts (Personal DM & Server Channels)

Create alerts from the **Alerts** tab (`ME` for personal DMs, or a server context for server channels), the active symbol bar (`+ Alert`), `CMD>` (`ALERT BTC > 100000`), or Discord `/finance alerts`.

### Supported Alert Conditions (10 Types)

| Condition | What it evaluates | Data source |
|---|---|---|
| **`above` / `below`** | Price crosses at or above / at or below target (`$`) | Real-time WS ticks (`hl_ws`, `bin_spot_ws`), CoinXview, or DEX Screener |
| **`pct_move`** | Rolling percentage move (`1h` default; configurable window `5..1440` min) | Provider rolling window (`FinanceMarketCache`) |
| **`rsi_below` / `rsi_above`** | 15m `RSI(14)` drops to (`<=`) or climbs to (`>=`) target (`1..99`) | `DerivativesStreamWorker` 15m candle scanner |
| **`whale_buy_above` / `whale_sell_above`** | 15m whale net inflow or net outflow (`$`) | Live Hyperliquid/Binance/Bybit/OKX derivatives tape |
| **`funding_above` / `funding_below`** | Perp annualized funding APR (`-1000%..10000%`) | `PerpsDerivativesClient` |
| **`volume_spike`** | 15m volume multiple (`x` average) | 15m candle scanner |

### Reliability & Discord Timestamps

- **Atomic Trigger & Queue:** `TryQueuePriceDispatchAsync` claims the alert cooldown/one-shot pause and inserts the `finance_price_dispatches` row in **one PostgreSQL transaction**, preventing lost or duplicate alerts.
- **One-Shot vs Recurring:** `above`/`below` alerts default to one-shot (auto-pause after firing); `pct_move` and signal alerts are recurring with configurable `cooldown_minutes` (`1..1440`).
- **Second-Level Reached Timestamps:** Every Discord price alert stores the exact `ObservedAtUtc` when the target was reached and formats it with Discord dynamic timestamps `<t:unix:T> (<t:unix:R>)` (showing exact seconds plus live relative elapsed time).
- **Case-Sensitive DEX Addresses:** Solana contract addresses preserve exact casing across lookup, storage, and batched DEX Screener polling.

---

## Server News Subscriptions (`Subs` Tab)

Admins with the **Finance** [module permission](/docs/reference/permissions) can subscribe Discord channels to live wire feeds:

- **Delivery Modes:** `Breaking` (immediate on breaking/high items, with burst coalescing) or `Digest` (`15m` or `1h` batched summaries).
- **Filters:** Choose specific sources (`fed`, `sec`, `gdelt`, `cnbc`, etc.), categories, minimum impact, or tickers, plus an optional role ping.
- **Test Alert Guard:** `Test` sends a preview embed to the target channel with a **30-second per-guild cooldown** and suppresses actual role ping notifications (`AllowedMentions.None`).

---

## Discord Commands

| Command | Where | What it does |
|---|---|---|
| **`/finance`** (`alerts`, `movers`) | Servers & DMs | Interactive Components V2 panel to list, create, pause, edit, or delete personal/server price alerts and view live market movers |
| **`/price`** & **`/crypto`** | Servers & DMs | Renders a live CoinMarketCap quote embed + SkiaSharp chart PNG (`1H`, `5H`, `1D`, `1M`, `1Y`) with `RSI(14)`, `MACD`, and range `S/R` |
| **`/configure`** (`Finance`) | Servers (Admins) | Manage server news subscriptions and default alert channel directly in Discord |
