# Solana Ecosystem Report

*Generated 2026-12-07 04:03 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.4K |
| TPS (non-vote) | 1.4K |
| Slot time | 212 ms |
| Slot | 478M |
| Block height | 456M |
| Epoch | 1107 (51.05% complete, ~12.5h remaining) |
| Lifetime transactions | 570.1B |
| Circulating supply | 593.8M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 664.3K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent validators | 35 |
| Delinquent stake | 0.05% |
| Total active stake | 415.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.38% / 24.79% / 35.96% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.68% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 2 | `CcaH…oTN1` | 16.1M | 3.88% | 7% |
| 3 | `3N7s…iD5g` | 11.3M | 2.72% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.44% | 0% |
| 5 | `51JB…UNAm` | 10.0M | 2.41% | 10% |
| 6 | `26pV…3dJx` | 9.0M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.8M | 2.13% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.54% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $61.38 (+3.55% 24h) |
| Market cap | $36.44B (rank #7) |
| 24h volume | $4.15B |
| ATH | $293.31 (-79.07% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.15B |
| Stablecoin supply | $12.16B |
| DEX volume (24h) | $1.73B (-22.43% 1d) |
| App fees (24h, all protocols) | $5.91M |
| Chain fees (24h) | $281.89K |
| Jito MEV tips (24h) | $78.92K |
| **REV - Real Economic Value (24h)** | **$360.81K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.20B | -3.27% |
| USDT | $1.84B | -17.45% |
| USDGO | $956.21M | +2.58% |
| PYUSD | $756.91M | +3.03% |
| USD1 | $570.41M | -22.82% |
| USDG | $376.78M | -1.91% |
| SOFID | $304.08M | +6.68% |
| USDe | $268.47M | +9.96% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| BisonFi | $327.56M |
| Meteora DLMM | $219.99M |
| Orca DEX | $200.48M |
| Scorch | $185.75M |
| Raydium AMM | $149.60M |
| PumpSwap | $117.30M |
| SolFi V2 | $87.45M |
| Jupiterz | $73.44M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.05M |
| pump.fun | $907.23K |
| Meteora DLMM | $359.15K |
| Collector Crypt | $340.90K |
| Jupiter Perpetual Exchange | $293.10K |
| Axiom | $267.76K |
| Raydium AMM | $210.82K |
| Orca DEX | $164.06K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 466 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $236.79M |

## Program activity and chain health

Chain tip lag: **+0.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 38,369 | 18.30% | 1.5 s |
| Pump.fun | 19,326 | 12.80% | 3 s |
| Orca Whirlpools | 13,896 | 34.20% | 4.2 s |
| Jupiter v6 | 4,374 | 56.90% | 13.6 s |
| Raydium AMM v4 | 711 | 21.70% | 84.2 s |

Median failure rate across the sampled programs: **21.70%** (range 12.80% to 56.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.56K SOL**.

## Exchange and large-holder balances

9.45M SOL ($580.31M) across 6 publicly-attributed accounts. Net **24K SOL (0.26%) moved off exchanges** over the last 20.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $570.83M | 0.4/h | 14 |
| Bitget | 36.45K | $2.24M | 100.6/h | 0 |
| Kraken | 31.52K | $1.93M | 159/h | 0 |
| Coinbase | 30.43K | $1.87M | 210.4/h | 0 |
| Coinbase (2) | 29.54K | $1.81M | 211.9/h | 0 |
| Bybit | 26.51K | $1.63M | 145.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1199 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.295 | 1158 | 0.0000 |
| SOL price moves with DeFi TVL | +0.277 | 1199 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1126 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1126 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1167 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1167 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.186 | 1148 | 0.0000 |
| Total TPS moves with Program failure rate | +0.185 | 1148 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1126 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1126 | 0.0000 |
| DEX volume moves with REV | +0.127 | 1199 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 61.38 USD | Jupiter (on-chain DEX): 61.35 USD | +0.05% | agree |
| Circulating supply | getSupply (RPC): 593.76M SOL | CoinGecko: 593.76M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
