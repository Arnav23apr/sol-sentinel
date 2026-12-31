# Solana Ecosystem Report

*Generated 2026-12-31 01:28 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.7K |
| TPS (non-vote) | 2.7K |
| Slot time | 215.4 ms |
| Slot | 488M |
| Block height | 466M |
| Epoch | 1129 (65.43% complete, ~8.9h remaining) |
| Lifetime transactions | 573.7B |
| Circulating supply | 596.9M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 274.0K µlam/CU) |
| Node version (RPC) | 4.5.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 56 |
| Delinquent stake | 0.04% |
| Total active stake | 417.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.73% / 25.28% / 36.18% |
| Commission (stake-weighted, delegatable validators) | 3.90% |
| Stake on private (100% commission) validators | 23.60% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.3M | 4.14% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.91% | 0% |
| 3 | `3N7s…iD5g` | 11.6M | 2.79% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.20% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $61.82 (+3.83% 24h) |
| Market cap | $36.89B (rank #7) |
| 24h volume | $2.25B |
| ATH | $293.31 (-78.92% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.90B |
| Stablecoin supply | $12.33B |
| DEX volume (24h) | $1.18B (+3.26% 1d) |
| App fees (24h, all protocols) | $6.06M |
| Chain fees (24h) | $350.55K |
| Jito MEV tips (24h) | $81.85K |
| **REV - Real Economic Value (24h)** | **$432.40K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.95B | -0.00% |
| USDT | $1.82B | -5.20% |
| USDGO | $1.23B | -0.80% |
| PYUSD | $700.83M | +1.65% |
| SOFID | $647.89M | -0.33% |
| USD1 | $480.11M | -0.72% |
| USDG | $326.25M | +8.42% |
| USDe | $268.49M | +0.18% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $179.29M |
| PumpSwap | $150.84M |
| Raydium AMM | $145.91M |
| BisonFi | $112.66M |
| Meteora DLMM | $87.04M |
| pump.fun | $84.87M |
| Manifest Trade | $80.92M |
| Deriverse | $65.20M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.23M |
| pump.fun | $1.00M |
| Axiom | $290.83K |
| Meteora DLMM | $246.29K |
| Jupiter Perpetual Exchange | $190.83K |
| Collector Crypt | $171.98K |
| Raydium AMM | $151.26K |
| Orca DEX | $143.69K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $23.53M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $319.07M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 225,348 (approx.) | 42.10% | 0.2 s |
| Pump.fun | 143,175 (approx.) | 39.00% | 0.2 s |
| Jupiter v6 | 11,893 | 84.30% | 5 s |
| Orca Whirlpools | 6,706 | 61.80% | 8.8 s |
| Raydium AMM v4 | 2,149 | 33.40% | 27.8 s |

Median failure rate across the sampled programs: **42.10%** (range 33.40% to 84.30%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **595.16 SOL**.

## Exchange and large-holder balances

8.84M SOL ($546.34M) across 4 publicly-attributed accounts. Net **52K SOL (0.58%) moved off exchanges** over the last 18.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 8.69M | $537.22M | 0.2/h | 5 |
| Coinbase (2) | 71.38K | $4.41M | 385/h | 0 |
| Bybit | 52.29K | $3.23M | 211.5/h | 0 |
| Coinbase | 23.95K | $1.48M | 322.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1276 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.303 | 1274 | 0.0000 |
| DEX volume moves with App fees | +0.294 | 1233 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.239 | 1203 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.235 | 1203 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.216 | 1244 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.212 | 1225 | 0.0000 |
| Total TPS moves with Program failure rate | +0.211 | 1225 | 0.0000 |
| Total TPS moves with Slot time | +0.189 | 1244 | 0.0000 |
| DEX volume moves with REV | +0.139 | 1274 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.138 | 1203 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.130 | 1203 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 61.82 USD | Jupiter (on-chain DEX): 61.50 USD | +0.52% | agree |
| Circulating supply | getSupply (RPC): 596.85M SOL | CoinGecko: 596.85M SOL | -0.00% | agree |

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
- **[The Year in Solana 2026: Faster Than Ever, Despite a Brutal Market](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market)** - Decrypt, 2026-12-24
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
