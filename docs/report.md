# Solana Ecosystem Report

*Generated 2026-12-20 22:56 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 217.8 ms |
| Slot | 484M |
| Block height | 462M |
| Epoch | 1120 (31.37% complete, ~17.9h remaining) |
| Lifetime transactions | 572.1B |
| Circulating supply | 595.9M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 397.6K µlam/CU) |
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
| SOL price | $58.58 (-2.68% 24h) |
| Market cap | $34.91B (rank #7) |
| 24h volume | $1.78B |
| ATH | $293.31 (-80.03% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.07B |
| Stablecoin supply | $12.47B |
| DEX volume (24h) | $855.19M (-15.71% 1d) |
| App fees (24h, all protocols) | $5.14M |
| Chain fees (24h) | $268.14K |
| Jito MEV tips (24h) | $69.49K |
| **REV - Real Economic Value (24h)** | **$337.64K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.02B | -5.57% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.21B | +7.76% |
| PYUSD | $695.85M | +1.87% |
| SOFID | $614.34M | +0.35% |
| USD1 | $483.39M | -9.59% |
| USDG | $309.13M | -5.15% |
| USDe | $267.82M | -0.09% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $126.23M |
| BisonFi | $106.44M |
| Raydium AMM | $102.53M |
| PumpSwap | $100.89M |
| pump.fun | $74.97M |
| Meteora DLMM | $69.41M |
| Scorch | $44.82M |
| Manifest Trade | $28.88M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.01M |
| pump.fun | $923.57K |
| Collector Crypt | $270.71K |
| Jupiter Perpetual Exchange | $219.87K |
| Axiom | $209.81K |
| Orca DEX | $154.02K |
| Meteora DLMM | $145.94K |
| Sanctum Validator LSTs | $125.35K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $11.61M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.97M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 44,766 | 45.30% | 1.3 s |
| Pump.fun | 22,406 | 56.60% | 2.6 s |
| Raydium AMM v4 | 4,270 | 26.20% | 13.9 s |
| Orca Whirlpools | 4,266 | 26.70% | 13.9 s |
| Jupiter v6 | 2,087 | 42.10% | 28.3 s |

Median failure rate across the sampled programs: **42.10%** (range 26.20% to 56.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.30K SOL**.

## Exchange and large-holder balances

9.26M SOL ($542.44M) across 6 publicly-attributed accounts. Net **19K SOL (0.21%) moved onto exchanges** over the last 22.7 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $527.22M | 0.2/h | 7 |
| Kraken | 109.08K | $6.39M | 95.6/h | 0 |
| Coinbase (2) | 57.65K | $3.38M | 260.9/h | 0 |
| Bybit | 40.57K | $2.38M | 30/h | 0 |
| Coinbase | 29.60K | $1.73M | 247.9/h | 0 |
| Bitget | 22.99K | $1.35M | 105.2/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1236 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.314 | 1195 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.293 | 1236 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1163 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1163 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.209 | 1204 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.203 | 1185 | 0.0000 |
| Total TPS moves with Program failure rate | +0.202 | 1185 | 0.0000 |
| Total TPS moves with Slot time | +0.181 | 1204 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.141 | 1163 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1236 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.132 | 1163 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 58.58 USD | Jupiter (on-chain DEX): 58.64 USD | -0.10% | agree |
| Circulating supply | getSupply (RPC): 595.91M SOL | CoinGecko: 595.91M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - *open*, updated 2026-12-20
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-19
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) - updated 2026-12-20
- [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-20
- [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-20
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-19

**Recently merged SIMDs:**

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02

**Latest Agave release:** [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
