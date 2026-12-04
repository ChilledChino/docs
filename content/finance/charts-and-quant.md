# Charts, Order Book & Quant Algorithms

Switch between **TV** (client-side TradingView widget) and **AI View** (Lightweight Charts with code-computed quant overlays and Eiryn setups).

![Aserith Finance AI View with Quant Overlays and Eiryn Setup](/images/finance_ai_view.jpg)

## Color & Line Legend

| Color | Style | Labels | Meaning |
|---|---|---|---|
| **Green** (`#10b981` / `#34d399`) | Dashed / Dotted / Solid | `SUP 1/2`, `Bull FVG`, `BID WALL`, `TARGET`, `EIRYN TP1/TP2`, `SWEEP` / `BULL DIV` | Support, bullish FVG, resting bid liquidity, journal target, Eiryn take-profit targets, and bullish structure pins |
| **Red / Rose** (`#f43f5e` / `#fb7185`) | Dashed / Dotted / Solid | `RES 1/2`, `Bear FVG`, `ASK WALL`, `STOP`, `EIRYN INVAL` | Resistance, bearish FVG, resting ask liquidity, journal stop, and Eiryn invalidation |
| **Amber** (`#f59e0b`) | Solid / Dotted / Dashed | `EMA 20`, `POC`, `VAH` / `VAL`, `ALERT >/<`, `NEWS` pin | 20-period EMA, Volume Point of Control + 70% Value Area bounds, active price alerts, and news catalyst pins |
| **Sky Blue** (`#38bdf8`) | Solid / Pin | `EMA 50`, `Whale` pin | 50-period EMA and whale flow pins |
| **Purple** (`#a855f7` / `#a78bfa`) | Dotted / Histogram | `25x S-LIQ`, `50x S-LIQ`, `OI` | Estimated **short** liquidation zones above swing high (`+2%` / `+4%`) and Open Interest series |
| **Orange** (`#fb923c`) | Dotted | `25x L-LIQ`, `50x L-LIQ` | Estimated **long** liquidation zones below swing low (`-2%` / `-4%`) |
| **Champagne** (`#d5be9a`) | Solid (2px) / Dotted | `EIRYN ENTRY`, custom `keyLevels`, `WYIM` pin | Eiryn Chart Analysis entry zone, AI key levels (e.g. `Resistance`, `Target 1`), and 15m WYIM outlier pins |
| **Light Gray** (`#e4e4e7`) | Solid | `LONG ENTRY` / `SHORT ENTRY` | Your logged Risk Journal entry price |

## Data Sources & Caching

- **Crypto Perps:** Browser connects directly to Hyperliquid (`candleSnapshot` + WS trades/L2).
- **Non-Hyperliquid Crypto:** `/api/finance/token-candles` tries Binance, Bybit, MEXC, Gate, then GeckoTerminal.
- **US Equities / ETFs:** `/api/finance/equity-candles` fetches Yahoo Finance (`5m`, `15m`, `1h`, and `1h`-aggregated `4h`) every `20s`.
- **Server Proxy Protection:** All `/api/finance/*` routes share a `3s` in-memory TTL cache with in-flight coalescing (`1` upstream call for concurrent viewers) and a `120 req/min` per-IP limit (`cf-connecting-ip` first).

---

## Quant Formulas (`chartAlgorithms.ts`)

Every overlay is computed deterministically in code from OHLCV bars `[t, O, H, L, C, V]` and L2 depth:

- **`EMA 20` & `EMA 50`:**
  $$k = \frac{2}{N + 1}, \quad \text{EMA}_i = C_i \cdot k + \text{EMA}_{i-1} \cdot (1 - k)$$
- **`RSI 14` (Wilder):**
  $$\text{RS}_i = \frac{\text{AvgGain}_{14}}{\text{AvgLoss}_{14}}, \quad \text{RSI}_i = 100 - \frac{100}{1 + \text{RS}_i}$$
- **`S/R` (Auto Support & Resistance):**
  - Swing high at `i` if $H_i > H_j$ for all $j \in [i-3, i+3], j \ne i$ (inverse for swing low).
  - Pivots within $0.4\%$ (`|px - anchor| / anchor <= 0.004`) cluster to their running mean (`touches` count).
  - Keeps top 2 supports (`price < 0.998 * close`) and top 2 resistances (`price > 1.002 * close`) sorted by `touches`.
- **`POC`, `VAH`, `VAL` (Volume Profile):**
  - Splits `[minLow, maxHigh]` into `24` equal buckets; assigns each bar's `volume` to the bucket containing typical price $(H + L + C) / 3$.
  - `POC` = midpoint of the highest-volume bucket. `VAH` / `VAL` expand outward one bucket at a time (picking the higher-volume side) until `>= 70%` of total volume is included.
- **`FVG` (Fair Value Gaps):**
  - Bullish FVG if $L_{i+2} > H_i$ and $(L_{i+2} - H_i) / H_i \ge 0.001$ (mitigated if any later bar has $L \le H_i$).
  - Bearish FVG if $H_{i+2} < L_i$ and $(L_i - H_{i+2}) / L_i \ge 0.001$ (mitigated if any later bar has $H \ge L_i$). Keeps last `3` unmitigated gaps.
- **`25x` / `50x` Liquidation Zones:**
  - From the last `60` bars (`swingHigh`, `swingLow`), projects `50x L-LIQ = swingLow * 0.98`, `25x L-LIQ = swingLow * 0.96`, `50x S-LIQ = swingHigh * 1.02`, `25x S-LIQ = swingHigh * 1.04` (shown if within `15%` of `close`).
- **`SWEEP` & `BULL DIV`:**
  - `SWEEP_LOW`: $L_i < \min(L_{i-10..i-1})$ and $C_i > \min(L_{i-10..i-1})$ and $C_i > O_i$ (inverse for `SWEEP_HIGH`).
  - `BULL_DIV`: $L_i < L_{\text{minPrev}}$ (over `i-8..i-3`) while $\text{RSI}_i > \text{RSI}_{\text{minPrev}} + 4$ and $\text{RSI}_i \le 42$. Keeps last `10` signals.
- **`Walls` (Resting L2 Depth):**
  - Notional per level $= px \times sz$. Flags top 2 bid walls and top 2 ask walls where $\text{notional} \ge \max(50{,}000\ \mathrm{USD},\ 1.6 \times \text{avgNotional})$.
- **`CVD` & `OI`:** Per-candle net whale delta (`sum(notional * side)` for trades `>= $10,000`) and Open Interest change.
- **Basis (bps):**
  $$\text{Basis (bps)} = \text{round}\left(\frac{P_{\text{perp}} - P_{\text{spot}}}{P_{\text{spot}}} \times 10{,}000,\ 1\right)$$

## Order Book & Interactive Actions

- **1000ms Burst-Sweep Grouping:** Same-side fills within `1000ms` merge into one row using volume-weighted average price `totalNotional / totalSize`.
- **Click-to-Risk / Alert:** Click any price on `AI View` to set `Entry`, `Stop`, `Target`, or create an instant alert. On the Order Book: Click = `Entry`, `Shift+Click` = `Stop`, `Alt+Click` = `Target`. Unsupported symbols show an explicit state instead of falling back to `BTC`.
