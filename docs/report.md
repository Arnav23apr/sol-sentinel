# Solana Ecosystem Report

*Generated 2027-01-01 18:38 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 3.1K |
| TPS (non-vote) | 3.1K |
| Slot time | 216.6 ms |
| Slot | 489M |
| Block height | 467M |
| Epoch | 1131 (24.07% complete, ~19.7h remaining) |
| Lifetime transactions | 574.1B |
| Circulating supply | 597.0M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 7.30% of slots needed a priority fee (max 15.6M µlam/CU) |
| Node version (RPC) | 4.5.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 58 |
| Delinquent stake | 0.02% |
| Total active stake | 416.5M SOL |
| Nakamoto coefficient | 17 |
| Top-5 / Top-10 / Top-20 stake share | 15.73% / 25.35% / 36.30% |
| Commission (stake-weighted, delegatable validators) | 3.91% |
| Stake on private (100% commission) validators | 23.64% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.3M | 4.16% | 7% |
| 2 | `he1i…uBtk` | 16.2M | 3.88% | 0% |
| 3 | `3N7s…iD5g` | 11.6M | 2.79% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.38% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 9.0M | 2.17% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.97% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $60.76 (+2.78% 24h) |
| Market cap | $36.27B (rank #7) |
| 24h volume | $1.46B |
| ATH | $293.31 (-79.28% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.14B |
| Stablecoin supply | $12.40B |
| DEX volume (24h) | $1.38B (+10.13% 1d) |
| App fees (24h, all protocols) | $6.58M |
| Chain fees (24h) | $363.74K |
| Jito MEV tips (24h) | $78.03K |
| **REV - Real Economic Value (24h)** | **$441.77K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.98B | -1.26% |
| USDT | $1.84B | -4.16% |
| USDGO | $1.23B | -0.96% |
| PYUSD | $687.77M | -1.23% |
| SOFID | $649.55M | +0.92% |
| USD1 | $480.00M | -0.72% |
| USDG | $330.83M | -0.04% |
| USDe | $268.66M | +0.29% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| BisonFi | $150.90M |
| Raydium AMM | $138.58M |
| PumpSwap | $121.00M |
| Meteora DLMM | $113.59M |
| Orca DEX | $105.65M |
| Manifest Trade | $97.95M |
| pump.fun | $93.07M |
| Jupiterz | $84.46M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.22M |
| pump.fun | $1.07M |
| Axiom | $375.94K |
| Meteora DLMM | $263.51K |
| Jupiter Perpetual Exchange | $240.96K |
| Huma | $189.37K |
| Sat Rush | $145.13K |
| Orca DEX | $143.11K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $17.55M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $315.80M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 65,374 | 67.90% | 0.9 s |
| Pump.fun | 61,911 (approx.) | 65.30% | 0.4 s |
| Orca Whirlpools | 4,298 | 53.20% | 13.9 s |
| Jupiter v6 | 3,580 | 50.00% | 16.7 s |
| Raydium AMM v4 | 1,243 | 15.50% | 47.2 s |

Median failure rate across the sampled programs: **53.20%** (range 15.50% to 67.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **910.02 SOL**.

## Exchange and large-holder balances

8.77M SOL ($532.99M) across 4 publicly-attributed accounts. Net **1K SOL (0.01%) moved onto exchanges** over the last 20.3 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 8.69M | $528.00M | 0.2/h | 3 |
| Coinbase | 36.37K | $2.21M | 248.4/h | 0 |
| Coinbase (2) | 32.82K | $1.99M | 326.4/h | 0 |
| Bitget | 12.87K | $782.13K | 131.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1282 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.296 | 1280 | 0.0000 |
| DEX volume moves with App fees | +0.292 | 1239 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.242 | 1209 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.238 | 1209 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.215 | 1250 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.212 | 1231 | 0.0000 |
| Total TPS moves with Program failure rate | +0.211 | 1231 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1250 | 0.0000 |
| DEX volume moves with REV | +0.140 | 1280 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.136 | 1209 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.130 | 1209 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 60.76 USD | Jupiter (on-chain DEX): 60.67 USD | +0.15% | agree |
| Circulating supply | getSupply (RPC): 597.00M SOL | CoinGecko: 597.00M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-28

**Open SIMD proposals:**

- [Amend SIMD-0706: clarify that ExtendProgram and core program migrations are unaffected](https://github.com/solana-foundation/solana-improvement-documents/pull/800) - updated 2026-12-31
- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25

**Recently merged SIMDs:**

- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2027-01-01
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-30
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-28
- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-23
- [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-23
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22

**Latest Agave release:** [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23)

**Latest Firedancer release:** [v26.12.2](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.2) (2026-12-29)

## Ecosystem news

- **[21Shares Is Closing Its Dogecoin, Ethereum and Solana ETFs](https://decrypt.co/385812/21shares-closing-dogecoin-ethereum-solana-etfs)** - Decrypt, 2026-12-30
- **[Coinbase Confirms Christmas Day Hack Cost It $87.5 Million, Blames It on Solana Deposit Bug in Its Software](https://decrypt.co/385809/coinbase-hack-cost-87-5-million-solana-bug)** - Decrypt, 2026-12-30
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
