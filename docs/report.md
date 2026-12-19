# Solana Ecosystem Report

*Generated 2026-12-19 18:57 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.8K |
| TPS (non-vote) | 1.8K |
| Slot time | 215.1 ms |
| Slot | 484M |
| Block height | 462M |
| Epoch | 1119 (23.59% complete, ~19.7h remaining) |
| Lifetime transactions | 571.9B |
| Circulating supply | 595.8M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 620.3K µlam/CU) |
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
| SOL price | $59.64 (+3.28% 24h) |
| Market cap | $35.53B (rank #7) |
| 24h volume | $2.97B |
| ATH | $293.31 (-79.67% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.09B |
| Stablecoin supply | $12.63B |
| DEX volume (24h) | $1.01B (-4.94% 1d) |
| App fees (24h, all protocols) | $6.47M |
| Chain fees (24h) | $305.72K |
| Jito MEV tips (24h) | $78.54K |
| **REV - Real Economic Value (24h)** | **$384.26K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.18B | -2.87% |
| USDT | $1.96B | -7.11% |
| USDGO | $1.21B | +7.76% |
| PYUSD | $696.12M | +1.81% |
| SOFID | $611.14M | -0.14% |
| USD1 | $483.04M | -9.59% |
| USDG | $307.12M | -5.55% |
| USDe | $267.81M | -0.17% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $155.83M |
| BisonFi | $113.79M |
| Raydium AMM | $106.43M |
| PumpSwap | $102.09M |
| pump.fun | $88.66M |
| Meteora DLMM | $84.99M |
| Scorch | $46.11M |
| Deriverse | $41.24M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.21M |
| pump.fun | $1.08M |
| Jupiter Perpetual Exchange | $261.78K |
| Axiom | $257.73K |
| Jupiter Lend | $237.50K |
| Orca DEX | $191.49K |
| Meteora DLMM | $189.05K |
| Collector Crypt | $172.33K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $17.44M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.89M |

## Program activity and chain health

Chain tip lag: **+0.5 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 109,344 (approx.) | 48.30% | 0.4 s |
| Pump.fun | 34,519 | 68.80% | 1.7 s |
| Jupiter v6 | 2,049 | 41.90% | 29.3 s |
| Raydium AMM v4 | 1,609 | 46.70% | 35.3 s |
| Orca Whirlpools | 1,039 | 40.40% | 57.6 s |

Median failure rate across the sampled programs: **46.70%** (range 40.40% to 68.80%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.12K SOL**.

## Exchange and large-holder balances

9.24M SOL ($551.37M) across 6 publicly-attributed accounts. Net **21K SOL (0.22%) moved off exchanges** over the last 22.7 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $536.76M | 0.2/h | 7 |
| Kraken | 112.29K | $6.70M | 177.8/h | 0 |
| Bybit | 40.57K | $2.42M | 74/h | 0 |
| Coinbase | 39.45K | $2.35M | 455.1/h | 0 |
| Coinbase (2) | 28.81K | $1.72M | 27.9/h | 0 |
| Bitget | 23.87K | $1.42M | 157.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1229 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.311 | 1188 | 0.0000 |
| SOL price moves with DeFi TVL | +0.292 | 1229 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1156 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1156 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.210 | 1197 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.202 | 1178 | 0.0000 |
| Total TPS moves with Program failure rate | +0.201 | 1178 | 0.0000 |
| Total TPS moves with Slot time | +0.182 | 1197 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.141 | 1156 | 0.0000 |
| DEX volume moves with REV | +0.135 | 1229 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.133 | 1156 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.64 USD | Jupiter (on-chain DEX): 59.67 USD | -0.05% | agree |
| Circulating supply | getSupply (RPC): 595.76M SOL | CoinGecko: 595.76M SOL | -0.00% | agree |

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

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
