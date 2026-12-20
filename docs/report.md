# Solana Ecosystem Report

*Generated 2026-12-20 05:25 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.2K |
| TPS (non-vote) | 1.2K |
| Slot time | 214.7 ms |
| Slot | 484M |
| Block height | 462M |
| Epoch | 1119 (63.92% complete, ~9.3h remaining) |
| Lifetime transactions | 572.0B |
| Circulating supply | 595.9M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 1.1M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 48 |
| Delinquent stake | 0.10% |
| Total active stake | 413.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.59% / 25.21% / 35.88% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.81% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.04% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.95% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 9.0M | 2.17% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.08 (-1.39% 24h) |
| Market cap | $35.21B (rank #7) |
| 24h volume | $1.86B |
| ATH | $293.31 (-79.86% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.07B |
| Stablecoin supply | $12.55B |
| DEX volume (24h) | $915.50M (-9.76% 1d) |
| App fees (24h, all protocols) | $5.39M |
| Chain fees (24h) | $268.14K |
| Jito MEV tips (24h) | $66.02K |
| **REV - Real Economic Value (24h)** | **$334.16K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.10B | -4.22% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.21B | +7.76% |
| PYUSD | $695.55M | +1.84% |
| SOFID | $611.27M | -0.14% |
| USD1 | $482.94M | -9.59% |
| USDG | $307.45M | -5.63% |
| USDe | $267.86M | -0.07% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| BisonFi | $113.79M |
| Orca DEX | $111.28M |
| Raydium AMM | $102.57M |
| PumpSwap | $100.89M |
| pump.fun | $88.66M |
| Meteora DLMM | $84.99M |
| Scorch | $46.11M |
| Jupiterz | $34.38M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.01M |
| pump.fun | $923.57K |
| Collector Crypt | $338.80K |
| Axiom | $257.73K |
| Jupiter Lend | $237.50K |
| Jupiter Perpetual Exchange | $219.87K |
| Meteora DLMM | $189.05K |
| Phantom Wallet | $128.03K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $12.99M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.87M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 44,061 | 53.10% | 1.3 s |
| Pump.fun | 34,269 | 75.80% | 1.7 s |
| Jupiter v6 | 1,856 | 48.20% | 32.2 s |
| Orca Whirlpools | 1,650 | 41.40% | 36.1 s |
| Raydium AMM v4 | 936 | 23.80% | 64 s |

Median failure rate across the sampled programs: **48.20%** (range 23.80% to 75.80%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.17K SOL**.

## Exchange and large-holder balances

9.27M SOL ($547.69M) across 6 publicly-attributed accounts. Net **19K SOL (0.21%) moved onto exchanges** over the last 20.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $531.72M | 0.2/h | 7 |
| Kraken | 111.04K | $6.56M | 52/h | 0 |
| Coinbase (2) | 63.23K | $3.74M | 200.1/h | 0 |
| Bybit | 40.57K | $2.40M | 41.2/h | 0 |
| Coinbase | 33.71K | $1.99M | 177.7/h | 0 |
| Bitget | 21.74K | $1.28M | 85.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1232 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.313 | 1191 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.291 | 1232 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1159 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1159 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.210 | 1200 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.202 | 1181 | 0.0000 |
| Total TPS moves with Program failure rate | +0.201 | 1181 | 0.0000 |
| Total TPS moves with Slot time | +0.182 | 1200 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.141 | 1159 | 0.0000 |
| DEX volume moves with REV | +0.137 | 1232 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.133 | 1159 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.08 USD | Jupiter (on-chain DEX): 59.13 USD | -0.08% | agree |
| Circulating supply | getSupply (RPC): 595.86M SOL | CoinGecko: 595.86M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - *open*, updated 2026-12-20
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-19
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-18
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-20
- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-19
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18

**Recently merged SIMDs:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02

**Latest Agave release:** [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
