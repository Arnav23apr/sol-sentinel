# Solana Ecosystem Report

*Generated 2026-12-22 07:08 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.4K |
| TPS (non-vote) | 1.4K |
| Slot time | 216.6 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1121 (55.41% complete, ~11.6h remaining) |
| Lifetime transactions | 572.3B |
| Circulating supply | 596.0M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 583.2K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 641 |
| Delinquent validators | 47 |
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
| SOL price | $56.51 (-4.52% 24h) |
| Market cap | $33.68B (rank #7) |
| 24h volume | $1.90B |
| ATH | $293.31 (-80.73% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.96B |
| Stablecoin supply | $12.51B |
| DEX volume (24h) | $919.17M (+6.82% 1d) |
| App fees (24h, all protocols) | $5.50M |
| Chain fees (24h) | $297.58K |
| Jito MEV tips (24h) | $78.67K |
| **REV - Real Economic Value (24h)** | **$376.25K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.06B | -2.29% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.22B | +6.29% |
| PYUSD | $676.05M | +0.02% |
| SOFID | $613.48M | +0.19% |
| USD1 | $483.31M | -8.25% |
| USDG | $317.51M | -6.29% |
| USDe | $268.55M | +0.22% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Raydium AMM | $130.98M |
| Orca DEX | $129.37M |
| PumpSwap | $109.62M |
| BisonFi | $102.77M |
| Meteora DLMM | $73.64M |
| pump.fun | $72.25M |
| Manifest Trade | $64.85M |
| Scorch | $44.55M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.14M |
| pump.fun | $957.10K |
| Collector Crypt | $233.71K |
| Meteora DLMM | $220.59K |
| Axiom | $197.86K |
| Jupiter Perpetual Exchange | $165.40K |
| Raydium AMM | $139.00K |
| Sanctum Validator LSTs | $128.47K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $28.50M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.61M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 51,247 | 35.60% | 1.1 s |
| Pump.fun | 12,756 | 46.40% | 4.5 s |
| Orca Whirlpools | 3,291 | 30.30% | 18 s |
| Jupiter v6 | 2,524 | 51.50% | 23.6 s |
| Raydium AMM v4 | 654 | 27.70% | 91.6 s |

Median failure rate across the sampled programs: **35.60%** (range 27.70% to 51.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.79K SOL**.

## Exchange and large-holder balances

9.27M SOL ($524.03M) across 6 publicly-attributed accounts. Net **18K SOL (0.20%) moved onto exchanges** over the last 23.1 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $508.59M | 0.2/h | 7 |
| Kraken | 105.26K | $5.95M | 62.8/h | 0 |
| Bitget | 55.76K | $3.15M | 151.8/h | 0 |
| Coinbase (2) | 42.61K | $2.41M | 159.9/h | 0 |
| Bybit | 40.57K | $2.29M | 59.5/h | 0 |
| Coinbase | 29.08K | $1.64M | 220.7/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1241 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.306 | 1200 | 0.0000 |
| SOL price moves with DeFi TVL | +0.292 | 1241 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1168 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1168 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.207 | 1209 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.205 | 1190 | 0.0000 |
| Total TPS moves with Program failure rate | +0.204 | 1190 | 0.0000 |
| Total TPS moves with Slot time | +0.180 | 1209 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1168 | 0.0000 |
| DEX volume moves with REV | +0.135 | 1241 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1168 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 56.51 USD | Jupiter (on-chain DEX): 56.57 USD | -0.11% | agree |
| Circulating supply | getSupply (RPC): 595.97M SOL | CoinGecko: 595.97M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-22
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-21
- [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-20
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-22
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

**Recently merged SIMDs:**

- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-21
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11

**Latest Agave release:** [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) (2026-12-22)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
