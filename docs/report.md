# Solana Ecosystem Report

*Generated 2026-11-30 12:34 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.5K |
| TPS (non-vote) | 1.5K |
| Slot time | 212.8 ms |
| Slot | 476M |
| Block height | 454M |
| Epoch | 1101 (30.52% complete, ~17.7h remaining) |
| Lifetime transactions | 569.0B |
| Circulating supply | 592.5M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 56.2K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 651 |
| Delinquent validators | 22 |
| Delinquent stake | 0.07% |
| Total active stake | 424.3M SOL |
| Nakamoto coefficient | 17 |
| Top-5 / Top-10 / Top-20 stake share | 15.49% / 25.07% / 36.23% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.24% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 17.1M | 4.03% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.76% | 7% |
| 3 | `3N7s…iD5g` | 12.4M | 2.93% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.41% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.34% | 10% |
| 6 | `Catz…Diqb` | 9.7M | 2.28% | 5% |
| 7 | `26pV…3dJx` | 9.2M | 2.17% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.90% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.64% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $71.14 (+1.18% 24h) |
| Market cap | $42.16B (rank #7) |
| 24h volume | $2.12B |
| ATH | $293.31 (-75.74% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.63B |
| Stablecoin supply | $12.57B |
| DEX volume (24h) | $892.13M (+10.60% 1d) |
| App fees (24h, all protocols) | $5.79M |
| Chain fees (24h) | $304.79K |
| Jito MEV tips (24h) | $81.17K |
| **REV - Real Economic Value (24h)** | **$385.96K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.37B | -7.05% |
| USDT | $2.23B | +9.29% |
| USDGO | $932.16M | -5.30% |
| PYUSD | $730.75M | +1.97% |
| USD1 | $726.60M | -16.07% |
| USDG | $383.93M | -13.55% |
| SOFID | $284.89M | +0.94% |
| USDe | $246.66M | -2.46% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $169.32M |
| Orca DEX | $153.81M |
| BisonFi | $100.16M |
| Raydium AMM | $93.68M |
| pump.fun | $81.28M |
| Meteora DLMM | $56.85M |
| Manifest Trade | $43.23M |
| Deriverse | $36.45M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.34M |
| pump.fun | $1.03M |
| Axiom | $303.64K |
| Jupiter Perpetual Exchange | $254.45K |
| Sanctum Validator LSTs | $203.01K |
| Meteora DLMM | $177.68K |
| Lunar Lander | $128.47K |
| Raydium AMM | $119.38K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $27.82M |
| xStocks holder positions | 973.6K (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $529.21M |

## Program activity and chain health

Chain tip lag: **+1.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 94,455 (approx.) | 63.40% | 0.4 s |
| Pump.fun | 20,236 | 61.80% | 2.8 s |
| Orca Whirlpools | 9,445 | 64.10% | 6 s |
| Jupiter v6 | 2,279 | 63.60% | 26 s |
| Raydium AMM v4 | 958 | 17.30% | 62.1 s |

Median failure rate across the sampled programs: **63.40%** (range 17.30% to 64.10%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **516.61 SOL**.

## Exchange and large-holder balances

9.48M SOL ($674.68M) across 6 publicly-attributed accounts. Net **41K SOL (0.43%) moved off exchanges** over the last 23.8 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $661.60M | 0.3/h | 8 |
| Bybit | 59.50K | $4.23M | 36.7/h | 0 |
| Bitget | 53.39K | $3.80M | 176.3/h | 0 |
| Kraken | 27.63K | $1.97M | 271.3/h | 0 |
| Coinbase | 21.81K | $1.55M | 144.3/h | 0 |
| Coinbase (2) | 21.54K | $1.53M | 127.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1185 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.272 | 1144 | 0.0000 |
| SOL price moves with DeFi TVL | +0.270 | 1185 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1112 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1112 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1153 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1153 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.187 | 1134 | 0.0000 |
| Total TPS moves with Program failure rate | +0.186 | 1134 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1112 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.137 | 1112 | 0.0000 |
| Share paying base fee only moves with Activity index | +0.118 | 818 | 0.0007 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 71.14 USD | Jupiter (on-chain DEX): 71.14 USD | 0.00% | agree |
| Circulating supply | getSupply (RPC): 592.54M SOL | CoinGecko: 592.54M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD-0701: Vote Account v5](https://github.com/solana-foundation/solana-improvement-documents/pull/701) - *merged*, updated 2026-11-09

**Open SIMD proposals:**

- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-16
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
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
