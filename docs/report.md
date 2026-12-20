# Solana Ecosystem Report

*Generated 2026-12-20 15:56 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 216.2 ms |
| Slot | 484M |
| Block height | 462M |
| Epoch | 1120 (4.46% complete, ~24.8h remaining) |
| Lifetime transactions | 572.0B |
| Circulating supply | 595.9M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 4.00% of slots needed a priority fee (max 1.2M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 641 |
| Delinquent validators | 46 |
| Delinquent stake | 0.06% |
| Total active stake | 413.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.60% / 25.22% / 35.90% |
| Commission (stake-weighted, delegatable validators) | 3.88% |
| Stake on private (100% commission) validators | 23.81% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.04% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.94% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 9.0M | 2.17% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $60.03 (-0.53% 24h) |
| Market cap | $35.77B (rank #7) |
| 24h volume | $1.84B |
| ATH | $293.31 (-79.53% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.09B |
| Stablecoin supply | $12.45B |
| DEX volume (24h) | $855.19M (-15.71% 1d) |
| App fees (24h, all protocols) | $5.14M |
| Chain fees (24h) | $268.14K |
| Jito MEV tips (24h) | $61.67K |
| **REV - Real Economic Value (24h)** | **$329.81K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.00B | -5.92% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.21B | +7.76% |
| PYUSD | $695.78M | +1.85% |
| SOFID | $614.29M | +0.35% |
| USD1 | $483.27M | -9.59% |
| USDG | $308.48M | -5.33% |
| USDe | $267.75M | -0.09% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| BisonFi | $106.44M |
| PumpSwap | $100.89M |
| Raydium AMM | $91.57M |
| Orca DEX | $80.27M |
| pump.fun | $74.97M |
| Meteora DLMM | $69.41M |
| Scorch | $44.82M |
| Manifest Trade | $27.19M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.01M |
| pump.fun | $923.57K |
| Collector Crypt | $326.79K |
| Jupiter Perpetual Exchange | $219.87K |
| Axiom | $209.81K |
| Meteora DLMM | $145.94K |
| Orca DEX | $132.10K |
| Sanctum Validator LSTs | $125.35K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $13.64M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.84M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 30,770 | 21.60% | 1.7 s |
| Pump.fun | 14,256 | 38.70% | 4.1 s |
| Orca Whirlpools | 4,396 | 50.80% | 13.6 s |
| Jupiter v6 | 2,218 | 54.60% | 27 s |
| Raydium AMM v4 | 634 | 13.60% | 94.5 s |

Median failure rate across the sampled programs: **38.70%** (range 13.60% to 54.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.50K SOL**.

## Exchange and large-holder balances

9.27M SOL ($556.37M) across 6 publicly-attributed accounts. Net **23K SOL (0.25%) moved onto exchanges** over the last 21.0 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $540.27M | 0.2/h | 7 |
| Kraken | 110.27K | $6.62M | 131.6/h | 0 |
| Coinbase (2) | 59.61K | $3.58M | 227.7/h | 0 |
| Bybit | 40.57K | $2.44M | 104.5/h | 0 |
| Coinbase | 31.08K | $1.87M | 181.1/h | 0 |
| Bitget | 26.63K | $1.60M | 365.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1234 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.314 | 1193 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.292 | 1234 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1161 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1161 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.209 | 1202 | 0.0000 |
| Total TPS moves with Program failure rate | +0.203 | 1183 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.203 | 1183 | 0.0000 |
| Total TPS moves with Slot time | +0.181 | 1202 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.141 | 1161 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1234 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.133 | 1161 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 60.03 USD | Jupiter (on-chain DEX): 59.95 USD | +0.13% | agree |
| Circulating supply | getSupply (RPC): 595.91M SOL | CoinGecko: 595.91M SOL | -0.00% | agree |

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
