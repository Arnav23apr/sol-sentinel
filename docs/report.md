# Solana Ecosystem Report

*Generated 2026-11-28 17:51 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.1K |
| TPS (non-vote) | 2.1K |
| Slot time | 213.2 ms |
| Slot | 475M |
| Block height | 453M |
| Epoch | 1099 (63.89% complete, ~9.2h remaining) |
| Lifetime transactions | 568.8B |
| Circulating supply | 592.4M SOL |
| Inflation (annual) | 3.54% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 2.7M µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 655 |
| Delinquent validators | 10 |
| Delinquent stake | 0.03% |
| Total active stake | 423.4M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.43% / 24.95% / 36.11% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.29% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.97% | 0% |
| 2 | `CcaH…oTN1` | 15.9M | 3.76% | 7% |
| 3 | `3N7s…iD5g` | 12.4M | 2.94% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.42% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.34% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.27% | 5% |
| 7 | `26pV…3dJx` | 9.3M | 2.20% | 7% |
| 8 | `9QU2…29mF` | 8.0M | 1.90% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.3M | 1.50% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $70.12 (-1.84% 24h) |
| Market cap | $41.55B (rank #7) |
| 24h volume | $1.49B |
| ATH | $293.31 (-76.09% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.58B |
| Stablecoin supply | $13.00B |
| DEX volume (24h) | $1.03B (+18.48% 1d) |
| App fees (24h, all protocols) | $5.79M |
| Chain fees (24h) | $309.63K |
| Jito MEV tips (24h) | $87.19K |
| **REV - Real Economic Value (24h)** | **$396.82K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.73B | +1.11% |
| USDT | $2.23B | +7.71% |
| USDGO | $932.00M | -5.30% |
| USD1 | $794.78M | -10.38% |
| PYUSD | $738.10M | +2.34% |
| USDG | $383.79M | -13.87% |
| SOFID | $282.96M | +1.31% |
| USDe | $240.96M | -4.79% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $139.67M |
| BisonFi | $111.45M |
| Orca DEX | $108.63M |
| Raydium AMM | $95.95M |
| pump.fun | $94.90M |
| Meteora DLMM | $91.81M |
| Scorch | $53.53M |
| Manifest Trade | $40.78M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.30M |
| pump.fun | $1.20M |
| Axiom | $300.54K |
| Jupiter Perpetual Exchange | $240.69K |
| Meteora DLMM | $204.49K |
| Raydium AMM | $148.14K |
| Lunar Lander | $136.42K |
| Collector Crypt | $133.54K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $15.16M |
| xStocks holder positions | 970.8K (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $527.89M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 49,024 | 32.60% | 1.1 s |
| Pump.fun | 20,306 | 67.50% | 2.8 s |
| Jupiter v6 | 2,368 | 49.70% | 25.2 s |
| Orca Whirlpools | 1,664 | 4.40% | 36 s |
| Raydium AMM v4 | 594 | 10.80% | 100.8 s |

Median failure rate across the sampled programs: **32.60%** (range 4.40% to 67.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.15K SOL**.

## Exchange and large-holder balances

9.58M SOL ($671.92M) across 6 publicly-attributed accounts. Net **668 SOL (0.01%) moved off exchanges** over the last 23.3 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $652.12M | 0.3/h | 8 |
| Coinbase | 83.85K | $5.88M | 255.5/h | 0 |
| Bitget | 65.50K | $4.59M | 228.6/h | 0 |
| Bybit | 59.50K | $4.17M | 56.8/h | 0 |
| Kraken | 49.71K | $3.49M | 275.9/h | 0 |
| Coinbase (2) | 23.82K | $1.67M | 324.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1179 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.272 | 1179 | 0.0000 |
| DEX volume moves with App fees | +0.268 | 1138 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1106 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1106 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.215 | 1147 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.187 | 1128 | 0.0000 |
| Total TPS moves with Slot time | +0.186 | 1147 | 0.0000 |
| Total TPS moves with Program failure rate | +0.186 | 1128 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.145 | 1106 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1106 | 0.0000 |
| Share paying base fee only moves with Activity index | +0.118 | 818 | 0.0007 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 70.12 USD | Jupiter (on-chain DEX): 70.16 USD | -0.06% | agree |
| Circulating supply | getSupply (RPC): 592.43M SOL | CoinGecko: 592.43M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD-0701: Vote Account v5](https://github.com/solana-foundation/solana-improvement-documents/pull/701) - *merged*, updated 2026-11-09

**Open SIMD proposals:**

- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-16
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-24
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-11-04
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26
- [amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) - updated 2026-11-20

**Recently merged SIMDs:**

- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-11-27
- [Withdraw SIMD-0506](https://github.com/solana-foundation/solana-improvement-documents/pull/738) - updated 2026-11-26
- [SIMD-0706: Reject unknown syscalls and `sol_alloc_free_`](https://github.com/solana-foundation/solana-improvement-documents/pull/706) - updated 2026-11-23
- [SIMD-0701: Vote Account v5](https://github.com/solana-foundation/solana-improvement-documents/pull/701) - updated 2026-11-09
- [SIMD-0602: Disallow Nonce Account as Program ID](https://github.com/solana-foundation/solana-improvement-documents/pull/602) - updated 2026-11-06
- [SIMD-0685: Loader V3: Remove ExtendProgram](https://github.com/solana-foundation/solana-improvement-documents/pull/685) - updated 2026-11-02

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28
- **[The Price of Cheap Writes: How does RocksDB read?](https://www.helius.dev/blog/rocksdb-read-path)** - Helius, 2026-10-19

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
