# Solana Ecosystem Report

*Generated 2026-12-28 02:29 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.9K |
| TPS (non-vote) | 1.9K |
| Slot time | 216.2 ms |
| Slot | 487M |
| Block height | 465M |
| Epoch | 1126 (92.20% complete, ~2.0h remaining) |
| Lifetime transactions | 573.2B |
| Circulating supply | 596.7M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 0.00% of slots needed a priority fee (max 0 µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 53 |
| Delinquent stake | 0.06% |
| Total active stake | 415.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.64% / 25.21% / 36.21% |
| Commission (stake-weighted, delegatable validators) | 3.89% |
| Stake on private (100% commission) validators | 23.68% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.2M | 4.14% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 3 | `3N7s…iD5g` | 11.2M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.38% | 0% |
| 6 | `26pV…3dJx` | 9.1M | 2.18% | 7% |
| 7 | `Catz…Diqb` | 9.0M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.36 (-0.34% 24h) |
| Market cap | $35.42B (rank #7) |
| 24h volume | $1.36B |
| ATH | $293.31 (-79.76% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.11B |
| Stablecoin supply | $12.35B |
| DEX volume (24h) | $908.11M (-27.10% 1d) |
| App fees (24h, all protocols) | $5.33M |
| Chain fees (24h) | $273.88K |
| Jito MEV tips (24h) | $72.08K |
| **REV - Real Economic Value (24h)** | **$345.96K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.94B | -3.81% |
| USDT | $1.84B | -6.12% |
| USDGO | $1.24B | +2.47% |
| PYUSD | $701.51M | +0.86% |
| SOFID | $647.98M | +5.93% |
| USD1 | $483.47M | +0.04% |
| USDG | $331.66M | +7.84% |
| USDe | $267.95M | +0.06% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $196.41M |
| Raydium AMM | $91.16M |
| Orca DEX | $90.97M |
| pump.fun | $82.95M |
| BisonFi | $80.89M |
| Deriverse | $52.74M |
| Meteora DLMM | $43.68M |
| Manifest Trade | $41.78M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.25M |
| pump.fun | $1.01M |
| Collector Crypt | $253.78K |
| Axiom | $238.92K |
| Meteora DLMM | $129.66K |
| Jupiter Perpetual Exchange | $128.89K |
| Sanctum Validator LSTs | $125.48K |
| Orca DEX | $93.77K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $11.91M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | - |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 84,736 | 48.00% | 0.6 s |
| Pump.fun | 35,087 | 48.50% | 1.5 s |
| Orca Whirlpools | 7,267 | 30.10% | 8.2 s |
| Jupiter v6 | 2,966 | 50.50% | 20.1 s |
| Raydium AMM v4 | 856 | 7.00% | 69.8 s |

Median failure rate across the sampled programs: **48.00%** (range 7.00% to 50.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.79K SOL**.

## Exchange and large-holder balances

9.25M SOL ($549.01M) across 6 publicly-attributed accounts. Net **18K SOL (0.20%) moved off exchanges** over the last 20.5 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $534.24M | 0.2/h | 7 |
| Coinbase (2) | 88.23K | $5.24M | 226.1/h | 0 |
| Kraken | 55.54K | $3.30M | 46.3/h | 0 |
| Coinbase | 53.55K | $3.18M | 211.3/h | 0 |
| Bybit | 39.83K | $2.36M | 99.2/h | 0 |
| Bitget | 11.66K | $692.21K | 105.8/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1266 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.301 | 1265 | 0.0000 |
| DEX volume moves with App fees | +0.294 | 1224 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1193 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1193 | 0.0000 |
| Total TPS moves with Program failure rate | +0.212 | 1215 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.212 | 1234 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.212 | 1215 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1234 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1193 | 0.0000 |
| DEX volume moves with REV | +0.134 | 1265 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1193 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.36 USD | Jupiter (on-chain DEX): 59.30 USD | +0.10% | agree |
| Circulating supply | getSupply (RPC): 596.69M SOL | CoinGecko: 596.69M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-24
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

**Recently merged SIMDs:**

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-24
- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-23
- [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-23
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21

**Latest Agave release:** [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[The Year in Solana 2026: Faster Than Ever, Despite a Brutal Market](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market)** - Decrypt, 2026-12-24
- **[Welcome to The Trenches: Decrypt and Phantom's New Meme Coin Situation Room](https://decrypt.co/385612/welcome-to-the-trenches-decrypt-and-phantoms-new-meme-coin-situation-room)** - Decrypt, 2026-12-23
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.

⚠️ *Sections served from the previous snapshot due to source errors this run: defi.*

<details><summary>Collection errors this run</summary>

- `defi`: `FetchError('every DeFiLlama endpoint failed: {\'tvl\': \'FetchError("https://api.llama.fi/v2/chains failed after 3 attempts: TimeoutError(\\\'The read operation timed out\\\')")\', \'dex\': \'FetchError("https://api.llama.fi/overview/dexs/solana?excludeTotalDataChartBreakdown=true failed after 3 attempts: TimeoutError(\\\'The read operation timed out\\\')")\', \'fees\': \'FetchError("https://api.llama.fi/overview/fees/solana?dataType=dailyFees&excludeTotalDataChartBreakdown=true failed after 3 attempts: TimeoutError(\\\'The read operation timed out\\\')")\'}')`

</details>
