# Solana Ecosystem Report

*Generated 2026-12-22 15:09 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.8K |
| TPS (non-vote) | 1.8K |
| Slot time | 217 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1121 (86.21% complete, ~3.6h remaining) |
| Lifetime transactions | 572.3B |
| Circulating supply | 596.0M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 1.2M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 48 |
| Delinquent stake | 0.06% |
| Total active stake | 413.4M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.60% / 25.22% / 35.86% |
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
| SOL price | $57.56 (+0.12% 24h) |
| Market cap | $34.30B (rank #7) |
| 24h volume | $2.09B |
| ATH | $293.31 (-80.38% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.95B |
| Stablecoin supply | $12.51B |
| DEX volume (24h) | $956.14M (+11.12% 1d) |
| App fees (24h, all protocols) | $5.64M |
| Chain fees (24h) | $297.58K |
| Jito MEV tips (24h) | $79.77K |
| **REV - Real Economic Value (24h)** | **$377.34K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.08B | -2.10% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.23B | +7.25% |
| PYUSD | $675.15M | -0.07% |
| SOFID | $613.51M | +0.19% |
| USD1 | $483.64M | -8.25% |
| USDG | $298.84M | -11.81% |
| USDe | $268.42M | +0.22% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $138.59M |
| Raydium AMM | $121.90M |
| PumpSwap | $109.62M |
| BisonFi | $102.19M |
| Meteora DLMM | $89.33M |
| Deriverse | $83.18M |
| pump.fun | $73.43M |
| Manifest Trade | $73.20M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.14M |
| pump.fun | $957.10K |
| Meteora DLMM | $258.40K |
| Axiom | $241.05K |
| Collector Crypt | $191.35K |
| Jupiter Perpetual Exchange | $165.40K |
| Sanctum Validator LSTs | $128.47K |
| Raydium AMM | $125.00K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $27.38M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.62M |

## Program activity and chain health

Chain tip lag: **+0.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 53,198 | 42.10% | 1.1 s |
| Pump.fun | 22,995 | 73.20% | 2.6 s |
| Jupiter v6 | 4,090 | 57.00% | 14.5 s |
| Orca Whirlpools | 3,548 | 44.30% | 15.4 s |
| Raydium AMM v4 | 719 | 10.70% | 83.3 s |

Median failure rate across the sampled programs: **44.30%** (range 10.70% to 73.20%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.54K SOL**.

## Exchange and large-holder balances

9.23M SOL ($531.03M) across 6 publicly-attributed accounts. Net **13K SOL (0.14%) moved off exchanges** over the last 21.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $518.04M | 0.2/h | 7 |
| Kraken | 97.46K | $5.61M | 107.9/h | 0 |
| Bybit | 40.80K | $2.35M | 82.9/h | 0 |
| Coinbase (2) | 38.59K | $2.22M | 228.9/h | 0 |
| Coinbase | 25.57K | $1.47M | 282.6/h | 0 |
| Bitget | 23.22K | $1.34M | 176.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1242 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.307 | 1201 | 0.0000 |
| SOL price moves with DeFi TVL | +0.291 | 1242 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1169 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1169 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.208 | 1210 | 0.0000 |
| Total TPS moves with Program failure rate | +0.205 | 1191 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.205 | 1191 | 0.0000 |
| Total TPS moves with Slot time | +0.180 | 1210 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1169 | 0.0000 |
| DEX volume moves with REV | +0.136 | 1242 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1169 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.56 USD | Jupiter (on-chain DEX): 57.50 USD | +0.10% | agree |
| Circulating supply | getSupply (RPC): 595.97M SOL | CoinGecko: 595.97M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-22
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-21
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-22
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20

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
