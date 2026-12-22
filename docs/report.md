# Solana Ecosystem Report

*Generated 2026-12-22 00:52 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.2K |
| TPS (non-vote) | 2.2K |
| Slot time | 215.4 ms |
| Slot | 484M |
| Block height | 462M |
| Epoch | 1121 (31.28% complete, ~17.8h remaining) |
| Lifetime transactions | 572.2B |
| Circulating supply | 596.0M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 5.30% of slots needed a priority fee (max 4.2M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 48 |
| Delinquent stake | 0.04% |
| Total active stake | 413.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.60% / 25.22% / 35.85% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.79% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.04% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.94% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.92 (-1.53% 24h) |
| Market cap | $34.52B (rank #7) |
| 24h volume | $1.83B |
| ATH | $293.31 (-80.25% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.97B |
| Stablecoin supply | $12.47B |
| DEX volume (24h) | $938.01M (+9.01% 1d) |
| App fees (24h, all protocols) | $5.22M |
| Chain fees (24h) | $243.62K |
| Jito MEV tips (24h) | $92.22K |
| **REV - Real Economic Value (24h)** | **$335.84K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.03B | -5.74% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.21B | +7.58% |
| PYUSD | $678.01M | +0.87% |
| SOFID | $613.36M | -0.14% |
| USD1 | $483.17M | -9.55% |
| USDG | $318.53M | -1.96% |
| USDe | $268.55M | +0.22% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Raydium AMM | $135.04M |
| Orca DEX | $131.62M |
| PumpSwap | $130.26M |
| BisonFi | $102.77M |
| Meteora DLMM | $73.64M |
| pump.fun | $72.25M |
| Manifest Trade | $59.54M |
| Scorch | $44.55M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.08M |
| pump.fun | $904.02K |
| Collector Crypt | $245.99K |
| Meteora DLMM | $220.59K |
| Jupiter Perpetual Exchange | $198.40K |
| Axiom | $197.86K |
| Raydium AMM | $151.74K |
| Sanctum Validator LSTs | $125.78K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $29.44M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.60M |

## Program activity and chain health

Chain tip lag: **+1.2 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 68,802 | 46.10% | 0.6 s |
| Pump.fun | 34,580 | 72.50% | 1.5 s |
| Orca Whirlpools | 8,914 | 40.70% | 6.7 s |
| Jupiter v6 | 3,013 | 51.00% | 19.8 s |
| Raydium AMM v4 | 776 | 13.30% | 77.1 s |

Median failure rate across the sampled programs: **46.10%** (range 13.30% to 72.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.91K SOL**.

## Exchange and large-holder balances

9.22M SOL ($534.18M) across 5 publicly-attributed accounts. Net **38K SOL (0.41%) moved off exchanges** over the last 23.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $521.28M | 0.1/h | 0 |
| Kraken | 106.00K | $6.14M | 62.4/h | 0 |
| Coinbase (2) | 46.88K | $2.72M | 259.6/h | 0 |
| Bybit | 40.57K | $2.35M | 36.7/h | 0 |
| Coinbase | 29.30K | $1.70M | 366.2/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1240 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.309 | 1199 | 0.0000 |
| SOL price moves with DeFi TVL | +0.291 | 1240 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1167 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1167 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.209 | 1208 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.204 | 1189 | 0.0000 |
| Total TPS moves with Program failure rate | +0.203 | 1189 | 0.0000 |
| Total TPS moves with Slot time | +0.181 | 1208 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1167 | 0.0000 |
| DEX volume moves with REV | +0.137 | 1240 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1167 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.92 USD | Jupiter (on-chain DEX): 57.78 USD | +0.24% | agree |
| Circulating supply | getSupply (RPC): 595.97M SOL | CoinGecko: 595.97M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - *open*, updated 2026-12-20
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-22
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-21
- [SIMD-0788: SHAKE256 Syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/788) - updated 2026-12-21
- [SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) - updated 2026-12-20
- [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-21
- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-20

**Recently merged SIMDs:**

- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-21
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11

**Latest Agave release:** [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
