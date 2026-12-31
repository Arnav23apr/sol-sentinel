# Solana Ecosystem Report

*Generated 2026-12-31 16:35 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 3.2K |
| TPS (non-vote) | 3.2K |
| Slot time | 215.1 ms |
| Slot | 488M |
| Block height | 466M |
| Epoch | 1130 (23.67% complete, ~19.7h remaining) |
| Lifetime transactions | 573.9B |
| Circulating supply | 596.9M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 14.00% of slots needed a priority fee (max 1.2M µlam/CU) |
| Node version (RPC) | 4.5.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 56 |
| Delinquent stake | 0.03% |
| Total active stake | 416.4M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.69% / 25.27% / 36.19% |
| Commission (stake-weighted, delegatable validators) | 3.91% |
| Stake on private (100% commission) validators | 23.63% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.3M | 4.15% | 7% |
| 2 | `he1i…uBtk` | 16.2M | 3.88% | 0% |
| 3 | `3N7s…iD5g` | 11.5M | 2.77% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.38% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.21% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.97% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.32 (-0.63% 24h) |
| Market cap | $35.39B (rank #7) |
| 24h volume | $3.16B |
| ATH | $293.31 (-79.77% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.16B |
| Stablecoin supply | $12.12B |
| DEX volume (24h) | $1.25B (+9.65% 1d) |
| App fees (24h, all protocols) | $6.16M |
| Chain fees (24h) | $350.55K |
| Jito MEV tips (24h) | $88.38K |
| **REV - Real Economic Value (24h)** | **$438.93K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.74B | -3.53% |
| USDT | $1.82B | -5.20% |
| USDGO | $1.23B | -0.80% |
| PYUSD | $682.99M | -0.95% |
| SOFID | $648.11M | -0.33% |
| USD1 | $479.92M | -0.72% |
| USDG | $331.31M | +10.09% |
| USDe | $268.70M | +0.27% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $184.92M |
| Raydium AMM | $154.38M |
| PumpSwap | $150.84M |
| BisonFi | $131.80M |
| Manifest Trade | $115.92M |
| pump.fun | $101.11M |
| Meteora DLMM | $99.23M |
| Deriverse | $75.57M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.23M |
| pump.fun | $1.13M |
| Axiom | $283.22K |
| Meteora DLMM | $232.85K |
| Jupiter Perpetual Exchange | $190.83K |
| Orca DEX | $163.68K |
| Raydium AMM | $157.58K |
| Sat Rush | $143.16K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $22.83M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $325.85M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 93,166 (approx.) | 20.00% | 0.4 s |
| Pump.fun | 58,298 | 12.70% | 0.9 s |
| Jupiter v6 | 13,389 | 72.00% | 3.9 s |
| Orca Whirlpools | 10,968 | 53.10% | 5.4 s |
| Raydium AMM v4 | 2,212 | 23.90% | 27.1 s |

Median failure rate across the sampled programs: **23.90%** (range 12.70% to 72.00%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **720.09 SOL**.

## Exchange and large-holder balances

8.77M SOL ($520.16M) across 3 publicly-attributed accounts. Net **68K SOL (0.76%) moved off exchanges** over the last 19.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 8.69M | $515.49M | 0.2/h | 5 |
| Coinbase | 52.75K | $3.13M | 296.5/h | 0 |
| Coinbase (2) | 26.02K | $1.54M | 288.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1278 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.298 | 1276 | 0.0000 |
| DEX volume moves with App fees | +0.289 | 1235 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1205 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1205 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.215 | 1246 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.212 | 1227 | 0.0000 |
| Total TPS moves with Program failure rate | +0.211 | 1227 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1246 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.137 | 1205 | 0.0000 |
| DEX volume moves with REV | +0.137 | 1276 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.129 | 1205 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.32 USD | Jupiter (on-chain DEX): 58.98 USD | +0.57% | agree |
| Circulating supply | getSupply (RPC): 596.91M SOL | CoinGecko: 596.91M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-28

**Open SIMD proposals:**

- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24

**Recently merged SIMDs:**

- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-30
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-28
- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-23
- [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-23
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22

**Latest Agave release:** [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23)

**Latest Firedancer release:** [v26.12.2](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.2) (2026-12-29)

## Ecosystem news

- **[21Shares Is Closing Its Dogecoin, Ethereum and Solana ETFs](https://decrypt.co/385812/21shares-closing-dogecoin-ethereum-solana-etfs)** - Decrypt, 2026-12-30
- **[Coinbase Confirms Christmas Day Hack Cost It $87.5 Million, Blames It on Solana Deposit Bug in Its Software](https://decrypt.co/385809/coinbase-hack-cost-87-5-million-solana-bug)** - Decrypt, 2026-12-30
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
