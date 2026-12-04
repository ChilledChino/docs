# Aserith Finance Overview

Aserith Finance (`/finance`) is a live macro, crypto, equities, and derivatives terminal paired with Discord alerts and **Eiryn**, a code-grounded market analyst.

![Aserith Finance Terminal Map](/images/finance_terminal_map.jpg)

## Terminal Map (Sections 1 to 7)

| # | Section | What it shows | Deep dive |
|---|---|---|---|
| **1** | **Top Bar & `CMD>` Console** | Back link, `ME (PERSONAL)` or server context switcher, `CMD>` quick command input, ticker presets, desk presets (`perps`, `macro`, `dex`, `news`), `1x1`/`2x1`/`2x2` grid toggle, and `? Tour` | [Terminal Navigation & Commands](/docs/finance/terminal-navigation) |
| **2** | **Ticker Tape, Macro & TradFi Strip** | Global market cap, `BTC.D`, Fear & Greed Index, US Treasury yields (`2Y`/`10Y`/`30Y`), `EUR/USD`, and cached spot/equity quotes | [News Feeds, Clustering & Scoring](/docs/finance/news-wire-and-scoring) |
| **3** | **Chart Area (`TV` & `AI View`)** | Embedded TradingView chart (`TV`) or Interactive Quant Chart (`AI View`) with auto S/R, Volume POC, EMA, FVG, Liquidation Zones, Walls, Whale CVD, and Eiryn setups | [Charts, Order Book & Quant Algorithms](/docs/finance/charts-and-quant) |
| **4** | **Order Book & Market Trades** | Live Hyperliquid L2 depth (`bids`/`asks` + spread bps), burst-grouped Market Trades tape, and 1-click price handoff to Risk Calc | [Charts, Order Book & Quant Algorithms](/docs/finance/charts-and-quant) |
| **5** | **Left Desk** | Tabbed workspace: `Alerts`, `Subs` (server feeds), `Perps`, `Watch` (watchlist), `Risk` (position sizer & trade journal), `Cal` (macro calendar), and `Eiryn` (AI desk) | [Alerts & Discord](/docs/finance/alerts-and-discord) · [Risk & Perps](/docs/finance/risk-and-perps) · [How Eiryn AI Works](/docs/finance/eiryn-ai) |
| **6** | **Movers, Anomaly Radar & DEX Pools** | Top 24h gainers, losers, volume leaders, 15m WYIM price outliers, and batched DEX Screener pools | [Risk, Journal, Perps & Movers](/docs/finance/risk-and-perps) |
| **7** | **Live Wire, Pollers, Live TV & Console** | Real-time 30+ source news stream with importance badges, per-source poller health, embedded Live TV, and bottom pipeline telemetry console | [News Feeds, Clustering & Scoring](/docs/finance/news-wire-and-scoring) |

## Quick Links

- [How Eiryn determines anything](/docs/finance/eiryn-ai)
- [Algorithms used (1): Charts, Quant Overlays & Order Flow](/docs/finance/charts-and-quant)
- [Algorithms used (2): News Clustering & Importance Scoring](/docs/finance/news-wire-and-scoring)
- [Algorithms used (3): Alert Evaluation, WYIM Outliers & Position Risk](/docs/finance/risk-and-perps)

## Access Levels & Disclaimer

| Mode | What is available | What requires sign-in |
|---|---|---|
| **Guest Preview** | Public snapshot preview (15 latest wire items, macro/TradFi strip, client-side TradingView & Hyperliquid L2 book, cached equity/token chart fallback) | Live SSE stream, Discord alerts, Eiryn AI actions, custom DEX/equity watches |
| **Signed-in (`ME`)** | Real-time SSE (`snapshot`, `telemetry`, `alert.ticks`, news/summary updates), personal DM price & signal alerts, Eiryn Desk Brief / Explain / Audit / Chart Analyze | Server feed subscriptions & server alert channels |
| **Server Admin** | Everything in `ME`, plus `Subs` (15m/1h news digests & breaking bursts), server-channel price alerts, and `/configure` Finance settings | Manage Server or `Finance` [module permission](/docs/reference/permissions) |

> Aserith Finance provides informational market data, technical math, and AI synthesis only. Nothing in the terminal or Discord alerts is financial advice. Signed-in users acknowledge a 7-day disclaimer before using live terminal tools.
