# Risk Calculator, Trade Journal, Perps & Movers

## Risk Calculator & Trade Journal (`Risk` Tab)

- **Formulas:**
  $$\text{Risk (\$)} = \text{Balance} \times \frac{\text{Risk \%}}{100}, \quad \text{Units} = \frac{\text{Risk (\$)}}{|\text{Entry} - \text{Stop}|}$$
  $$\text{Notional} = \text{Units} \times \text{Entry}, \quad \text{Eff. Leverage} = \frac{\text{Notional}}{\text{Balance}}, \quad \text{R:R} = \frac{|\text{Target} - \text{Entry}|}{|\text{Entry} - \text{Stop}|}$$
- **Direction Validation:** `LONG` requires `Stop < Entry < Target`; `SHORT` requires `Target < Entry < Stop`. Invalid targets are rejected in both the Risk Calculator and Eiryn Trade Audit.
- **Trade Journal:** Saved in `localStorage`; plots `ENTRY`, `SL`, and `TP` on **AI View** and auto-marks `TP_HIT` or `SL_HIT` on live ticks.

---

## Background Market Workers & Perps (`Perps` Tab)

- **`FinancePriceWorker` (cluster-leased):** Polls CoinXview (`20s`, `180s` RAM TTL), DEX Screener (`5s`, `45s` TTL), Yahoo equities (`20s`, `60s` TTL), and macro (`5m`), overlaid with live WebSocket ticks (`hl_ws`, `bin_spot_ws`).
- **`DerivativesStreamWorker`:** Streams Hyperliquid trades/L2 and Binance/Bybit/OKX liquidations, polls perp funding/OI (`10s–15s`), DeFiLlama flows (`5m`), and runs a 15m candle technical scanner (`60s`).
- **15m Whale Divergence (`FinanceMarketCache`):**
  - `NetDelta = BuyUsd15m - SellUsd15m`
  - **Absorption:** `15m move <= -0.5%` and `NetDelta >= +$100,000`
  - **Distribution:** `15m move >= +0.5%` and `NetDelta <= -$100,000`

---

## Movers, WYIM Anomalies & Watchlists (`Movers` & `Watch`)

- **CoinXview Movers:** Top 5 24h Gainers, Losers, and Volume Leaders (`Volume24h >= $100,000`).
- **15m WYIM Outliers:** For coins with `Volume24h >= $5,000,000` and `HasActiveViewers == true`:
  $$\text{Move}_{15\text{m}}\% = \frac{P_{\text{now}} - P_{\text{baseline}}}{P_{\text{baseline}}} \times 100, \quad |\text{Move}_{15\text{m}}\%| \ge 3.5\%$$
  Triggers Eiryn to explain the move using the last 10 wire headlines + perp funding (`15m` cooldown per symbol).
- **Custom Watchlists:** Per-user caps (`5` DEX tokens, `5` equities; `50` / `25` global) with per-user ownership so users cannot overwrite or delete each other's watches.
