# How Eiryn AI Works (Data, Tools & Decisions)

**Eiryn** in Aserith Finance is constrained by code: quantitative numbers (RSI, ATR, S/R, R:R, liquidation zones, order book walls) are computed deterministically in C# or TypeScript first, and Eiryn interprets those verified numbers alongside live market context.

## What Data Eiryn Receives (and What It Never Does)

- **Market context:** Live global market cap, `BTC.D`, Fear & Greed Index, US Treasury yields (`2Y`/`10Y`/`30Y`), `EUR/USD`, CoinXview top gainers/losers, Hyperliquid/perp funding & OI, 15m whale flow, and 15m technical setups.
- **Wire context:** Recent wire headlines from PostgreSQL wrapped inside `<wire>` / `<headline>` / `<source_context>` tags and explicitly marked as **untrusted data** (prompt-injection fenced).
- **No trading execution:** Eiryn cannot place orders, connect wallets, or modify your server settings from the terminal.

---

## Isolated AI Pipelines (`Desk AI` vs `News AI`)

Background news summarization and interactive Eiryn Desk calls are isolated in both **rate-limit buckets** (`AiGateway` uses separate `bg:feat:<feature>` windows) and **UI status**:

- **`Desk AI` (`aiStatus`):** Tracks Eiryn Desk Brief, Event Explain, Trade Audit, and Chart Analyze.
- **`News AI` (`newsAiStatus`):** Tracks background breaking news summaries and backfill. High-volume news backfills never degrade or starve your interactive Desk AI.

---

## The 8 Deterministic Tools (`finance_desk`)

When you chat with Eiryn in the Finance Desk (`FinanceAgentTools.cs`), Eiryn decides which read-only tools to call based on your question:

| Tool | What it computes in code | Why Eiryn chooses it |
|---|---|---|
| **`get_asset_snapshot`** | Spot price, 24h %, Hyperliquid perp mark/oracle, 8h & APR funding, OI, 15m technical setup, and 15m whale net delta | First check when you ask about a specific coin or stock |
| **`analyze_candles_quant`** | Fetches Hyperliquid (crypto) or Yahoo (equities) candles (coalesced 15s cache) and computes `EMA 20/50`, `RSI 14`, `ATR 14`, S/R pivots, Volume `POC`/`VAH`/`VAL`, `FVG`, and `25x`/`50x` liq zones | When you ask for technical structure, levels, or momentum |
| **`get_orderbook_walls`** | Fetches Hyperliquid L2 book (coalesced 3s cache) and computes spread bps, top-15 bid/ask imbalance %, and largest resting bid/ask walls | When you ask where resting liquidity or resistance walls sit |
| **`get_macro_and_wire`** | US `2Y`/`10Y`/`30Y` yields, `EUR/USD`, global cap, `BTC.D`, Fear & Greed, recent 15m WYIM outliers, and top breaking headlines | When you ask about macro regime or why the broader market is moving |
| **`search_finance_news`** | Searches stored PostgreSQL wire events by keyword and/or ticker (up to 25 items) | When you ask about news/catalysts for a specific asset or topic |
| **`get_market_movers_and_dex`** | Top 24h gainers, losers, volume leaders, and trending DEX Screener pools from RAM | When you ask what is moving today or what is hot on-chain |
| **`get_perp_funding_and_spreads`** | Cross-venue funding (`8h` and annualized APR) and mark-vs-oracle basis | When you ask about crowded positioning or funding arbitrage |
| **`compute_position_risk`** | Exact position size (units), dollar risk, reward, `R:R` multiple, and breakeven win rate | Whenever you ask to size a trade or check `R:R` |

All upstream tool HTTP calls pass through `FinanceUpstreamGate` (per-host budgets + `429 Retry-After` backoff) and coalesce concurrent requests for the same symbol so 4 simultaneous users trigger 1 upstream fetch.

---

## Specialized Eiryn Modes

| Mode | Trigger | How it works & caching |
|---|---|---|
| **Desk Brief** | `Eiryn` tab (`Refresh`) | Synthesizes macro, TradFi rates, top 4 gainers/losers, and latest 16 headlines into `regime` (`risk-on`, `risk-off`, `mixed`, `cautious`), `headline`, `bullets`, `macroTake`, and `watchTickers`. Cached globally for **90 seconds** with a **15-second global cooldown** on `force: true`. |
| **Event Explain** | Click `Explain` on a wire headline | Explains why a headline matters using macro + perp context. Cached per event ID. |
| **Trade Audit** | `Audit` button in Risk Calc | Reviews your `LONG`/`SHORT`, `Entry`, `Stop`, `Target`, `R:R`, funding, whale flow, 15m RSI/volume, and wire risk, returning `GO`, `CAUTION`, or `AVOID` with 3 bullets. |
| **Chart Analyze** | `Analyze (Eiryn)` on AI View | Validates `10..500` candles, combines the last 36 bars with S/R, POC, perps, whale flow, and macro, and returns `bias`, `setupName`, `entryZone`, `invalidation`, `target1`, `target2`, and `keyLevels` drawn directly on the chart. |
| **WYIM (15m Outliers)** | Automatic when a `>=$5M` volume coin moves `>= ±3.5%` in 15m | Eiryn checks the last 10 wire headlines + perp funding and explains why the asset is moving (15m cooldown per symbol). |
| **News Backfill** | Opening `/finance` SSE (logged in) | Summarizes up to **12** un-summarized high-impact (`Score >= 60`) headlines **from latest to oldest**, paced 1.5s apart, only while viewers are connected (`HasActiveViewers`). |

## Interactive Eiryn Widgets

Eiryn can emit structured `eiryn-widget` blocks rendered inline in the Desk (and as native Discord embeds in `/finance`):

- **`setup`:** Trade card with `Entry`, `Stop`, `TP1`, `R:R`, and 1-click **Copy to Risk Calc**.
- **`metrics`:** Compact key-value market snapshot grid.
- **`calculator`:** Interactive sliders/inputs evaluated safely in the browser by `safeEvalFormula.ts` (a recursive-descent arithmetic parser supporting `+ - * / ( ) abs min max` with zero `eval()` or `Function()`).
- **`actions`:** Quick buttons to switch chart symbols, filter the wire, or prefill an alert.
