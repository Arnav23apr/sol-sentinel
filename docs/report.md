# Solana Ecosystem Report

*Generated 2026-12-19 02:58 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 217 ms |
| Slot | 483M |
| Block height | 461M |
| Epoch | 1118 (62.12% complete, ~9.9h remaining) |
| Lifetime transactions | 571.9B |
| Circulating supply | 595.7M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 1.0M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 44 |
| Delinquent stake | 0.01% |
| Total active stake | 413.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.55% / 25.15% / 35.83% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.83% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.5M | 4.01% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.95% | 0% |
| 3 | `3N7s…iD5g` | 11.0M | 2.67% | 0% |
| 4 | `51JB…UNAm` | 10.3M | 2.50% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.30 (+7.24% 24h) |
| Market cap | $35.32B (rank #7) |
| 24h volume | $3.31B |
| ATH | $293.31 (-79.78% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.08B |
| Stablecoin supply | $12.62B |
| DEX volume (24h) | $1.07B (+0.40% 1d) |
| App fees (24h, all protocols) | $6.36M |
| Chain fees (24h) | $305.72K |
| Jito MEV tips (24h) | $83.03K |
| **REV - Real Economic Value (24h)** | **$388.74K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.17B | -3.03% |
| USDT | $1.96B | -7.11% |
| USDGO | $1.21B | +7.76% |
| PYUSD | $701.00M | +2.56% |
| SOFID | $611.31M | -0.14% |
| USD1 | $483.07M | -9.59% |
| USDG | $305.91M | -5.92% |
| USDe | $267.96M | -0.11% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $162.57M |
| Raydium AMM | $143.25M |
| BisonFi | $121.03M |
| Meteora DLMM | $112.10M |
| PumpSwap | $102.09M |
| pump.fun | $84.39M |
| Scorch | $48.57M |
| Deriverse | $42.32M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.21M |
| pump.fun | $1.08M |
| Collector Crypt | $340.15K |
| Axiom | $305.27K |
| Jupiter Perpetual Exchange | $261.78K |
| Meteora DLMM | $253.20K |
| Orca DEX | $185.99K |
| Raydium AMM | $166.32K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $33.05M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.61M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 57,235 | 23.00% | 0.9 s |
| Pump.fun | 18,175 | 33.80% | 3.3 s |
| Jupiter v6 | 3,029 | 67.60% | 19.5 s |
| Orca Whirlpools | 1,315 | 42.30% | 45.6 s |
| Raydium AMM v4 | 615 | 20.70% | 97.4 s |

Median failure rate across the sampled programs: **33.80%** (range 20.70% to 67.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.01K SOL**.

## Exchange and large-holder balances

9.24M SOL ($547.86M) across 6 publicly-attributed accounts. Net **22K SOL (0.24%) moved off exchanges** over the last 24.0 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $533.70M | 0.2/h | 13 |
| Kraken | 113.81K | $6.75M | 86.2/h | 0 |
| Coinbase | 43.73K | $2.59M | 245.6/h | 0 |
| Bybit | 40.57K | $2.41M | 49.2/h | 0 |
| Bitget | 27.85K | $1.65M | 128.8/h | 0 |
| Coinbase (2) | 12.73K | $755.12K | 576.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1226 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.315 | 1185 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.290 | 1226 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.242 | 1153 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.238 | 1153 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1194 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.200 | 1175 | 0.0000 |
| Total TPS moves with Program failure rate | +0.199 | 1175 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1194 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.142 | 1153 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1153 | 0.0000 |
| DEX volume moves with REV | +0.133 | 1226 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.30 USD | Jupiter (on-chain DEX): 59.25 USD | +0.08% | agree |
| Circulating supply | getSupply (RPC): 595.70M SOL | CoinGecko: 595.70M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-18
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-18
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-18
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09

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

- **[Ethereum earns top score in S&P Global blockchain risk report, Base ranks last](https://www.theblock.co/news/ecosystems/2026-12-17-ethereum-earns-top-score-sp-global-blockchain-risk-report-base-ranks-last-455943)** - The Block, 2026-12-17
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
