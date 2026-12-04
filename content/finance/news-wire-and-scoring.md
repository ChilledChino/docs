# News Feeds, Clustering & Importance Scoring

## Background Pipeline

1. **Ingest (`FinanceIngestWorker`):** Single cluster-leased worker polls 30+ sources through `FinanceUpstreamGate` (respecting SEC `8 req/s` and `429 Retry-After` backoff), stores deduplicated rows in `finance_events`, and broadcasts new items over SSE.
2. **Summarization (`FinanceService` & `FinanceSummarizer`):** Skips AI completely while `HasActiveViewers == false`. When a viewer is connected, `Score >= 60` items on AI-enabled sources are summarized (`News AI`), and SSE connect backfills up to `12` missing `Score >= 60` items **latest-to-oldest** at `1.5s` pacing.
3. **Dispatch (`FinanceDispatchWorker`):** Shard-aware worker delivers breaking bursts and `15m`/`1h` digests to subscribed Discord channels.

## Monitored Sources (`FinanceSources`)

| Category | Sources |
|---|---|
| **Central Banks** | `fed`, `nyfed`, `atlfed`, `stlf`, `ecb`, `boe`, `boj`, `boc`, `rba`, `bis` |
| **US Regulators & Macro** | `sec`, `treasury`, `bls`, `bea`, `eia`, `cftc`, `fedreg`, `govinfo` |
| **Market & Crypto Wires** | `gdelt`, `cnbc`, `coindesk`, `cointelegraph`, `marketwatch` |
| **Protocol & Security** | `ethblog`, `optech`, `defillama`, `ghreleases`, `nist`, `cisa`, `cisa_kev` |

---

## Story Clustering Formula (`GdeltStoryClusterer`)

1. Normalize and tokenize each headline (strip punctuation and stop words; canonicalize `bitcoin -> btc`, `ethereum -> eth`, `solana -> sol`).
2. Two articles merge into the same cluster (`IsSameStory`) if:
   $$\text{Jaccard}(A, B) = \frac{|A \cap B|}{|A \cup B|} \ge 0.35 \quad \text{OR} \quad (\text{sharedTicker} \land \text{sharedHighImpactKeyword})$$
3. `ClusterSize` = count of distinct domains in the cluster. Canonical headline = highest-tier domain (`reuters.com`, `bloomberg.com` = 10; `apnews.com`, `wsj.com`, `ft.com` = 9; `cnbc.com`, `coindesk.com`, `theblock.co` = 8), tie-broken by earliest publish time.
4. **Breaking Rule:** `ClusterSize >= 5` **OR** (`ClusterSize >= 2` and `hasHighImpactKeyword` and reputable domain).

---

## Importance Score Formula (`FinanceEventClassifier`)

$$\text{Score} = \text{clamp}\big(35 + B_{\text{source}} + B_{\text{sec}} + B_{\text{catalysts}} + B_{\text{ticker}} + B_{\text{cluster}},\ 0,\ 100\big)$$

- **Base:** `35` (`Breaking` if `>= 80`, `High` if `>= 60`, else `Standard`).
- **$B_{\text{source}}$:** Central banks `+20`, US macro data `+15`, CISA `+18`, fast market wires `+12`.
- **$B_{\text{sec}}$:** `Form 4` overrides total score to `20` (skips keyword/ticker boosts). `8-K` / `8-K/A` adds `+22` (plus `+15` for Items `1.01`, `1.05`, `2.02`, `5.02`, `7.01`, `8.01`). `19B-4`, `S-1`, `13D` add `+28`.
- **$B_{\text{catalysts}}$:** Up to 4 matched keywords (`fomc`/`emergency` `+30`, `interest rate`/`bankrupt` `+28`, `hack`/`exploit` `+26`, `cpi`/`nonfarm`/`intervention` `+25`, `etf`/`halt`/`hard fork` `+22`, `tariff`/`plunge`/`tumble` `+16`, etc.).
- **$B_{\text{ticker}}$:** `+12` if matched to a tracked ticker.
- **$B_{\text{cluster}}$:** $\min(25,\ (\text{ClusterSize} - 1) \times 10)$ for multi-outlet stories.

## Live Financial Television (`Live TV`)

`/api/finance/live-tv` resolves the active `videoId` from `youtube.com/channel/<id>/live` (cached `5m` with coalescing and `120 req/min` per-IP protection) for **Bloomberg TV**, **Yahoo Finance**, **CNBC**, or custom `UC...` channels.
