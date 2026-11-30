# Solana Ecosystem Report

*Generated 2026-11-30 02:47 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.0K |
| TPS (non-vote) | 2.0K |
| Slot time | 214.7 ms |
| Slot | 476M |
| Block height | 454M |
| Epoch | 1100 (92.42% complete, ~2.0h remaining) |
| Lifetime transactions | 569.0B |
| Circulating supply | 592.5M SOL |
| Inflation (annual) | 3.54% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 199.4K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 652 |
| Delinquent validators | 18 |
| Delinquent stake | 0.03% |
| Total active stake | 424.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.42% / 24.93% / 36.09% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.26% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.97% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.76% | 7% |
| 3 | `3N7s…iD5g` | 12.4M | 2.93% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.42% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.34% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.27% | 5% |
| 7 | `26pV…3dJx` | 9.3M | 2.20% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.90% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.64% | 0% |
| 10 | `CvSb…wycB` | 6.3M | 1.50% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $71.77 (+1.98% 24h) |
| Market cap | $42.51B (rank #7) |
| 24h volume | $2.28B |
| ATH | $293.31 (-75.53% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.60B |
| Stablecoin supply | $12.62B |
| DEX volume (24h) | $880.71M (+9.19% 1d) |
| App fees (24h, all protocols) | $5.47M |
| Chain fees (24h) | $291.34K |
| Jito MEV tips (24h) | $81.17K |
| **REV - Real Economic Value (24h)** | **$372.51K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.41B | -6.53% |
| USDT | $2.23B | +9.29% |
| USDGO | $932.38M | -5.30% |
| USD1 | $738.51M | -14.66% |
| PYUSD | $730.74M | +1.93% |
| USDG | $383.96M | -13.54% |
| SOFID | $284.92M | +0.94% |
| USDe | $246.66M | -2.46% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $192.06M |
| Orca DEX | $157.51M |
| Raydium AMM | $101.13M |
| pump.fun | $85.45M |
| BisonFi | $66.24M |
| Meteora DLMM | $56.85M |
| Manifest Trade | $41.97M |
| Scorch | $30.19M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.18M |
| pump.fun | $1.06M |
| Axiom | $303.64K |
| Sanctum Validator LSTs | $198.44K |
| Meteora DLMM | $177.68K |
| Lunar Lander | $128.47K |
| Jupiter Perpetual Exchange | $119.56K |
| Raydium AMM | $119.38K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $24.85M |
| xStocks holder positions | 974.8K (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $529.33M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 54,159 | 25.20% | 1.1 s |
| Pump.fun | 23,009 | 68.20% | 2.6 s |
| Orca Whirlpools | 5,353 | 52.30% | 11.2 s |
| Jupiter v6 | 3,860 | 70.70% | 14.8 s |
| Raydium AMM v4 | 780 | 27.10% | 76.6 s |

Median failure rate across the sampled programs: **52.30%** (range 25.20% to 70.70%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.38K SOL**.

## Exchange and large-holder balances

9.54M SOL ($684.48M) across 6 publicly-attributed accounts. Net **12K SOL (0.13%) moved onto exchanges** over the last 23.0 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $667.46M | 0.3/h | 8 |
| Coinbase (2) | 62.91K | $4.52M | 237.2/h | 0 |
| Bybit | 59.50K | $4.27M | 54.5/h | 0 |
| Bitget | 43.71K | $3.14M | 124.8/h | 0 |
| Coinbase | 42.10K | $3.02M | 263/h | 0 |
| Kraken | 28.92K | $2.08M | 153.1/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1184 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.272 | 1184 | 0.0000 |
| DEX volume moves with App fees | +0.271 | 1143 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.247 | 1111 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1111 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.216 | 1152 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.188 | 1133 | 0.0000 |
| Total TPS moves with Slot time | +0.187 | 1152 | 0.0000 |
| Total TPS moves with Program failure rate | +0.187 | 1133 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1111 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.137 | 1111 | 0.0000 |
| Share paying base fee only moves with Activity index | +0.118 | 818 | 0.0007 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 71.77 USD | Jupiter (on-chain DEX): 71.68 USD | +0.13% | agree |
| Circulating supply | getSupply (RPC): 592.49M SOL | CoinGecko: 592.49M SOL | -0.00% | agree |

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
