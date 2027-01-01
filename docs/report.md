# Solana Ecosystem Report

*Generated 2027-01-01 10:38 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 215.1 ms |
| Slot | 489M |
| Block height | 467M |
| Epoch | 1130 (93.25% complete, ~1.7h remaining) |
| Lifetime transactions | 574.0B |
| Circulating supply | 596.9M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 274.0K µlam/CU) |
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
| Stake on private (100% commission) validators | 23.64% |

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
| SOL price | $60.67 (+0.11% 24h) |
| Market cap | $36.22B (rank #7) |
| 24h volume | $2.47B |
| ATH | $293.31 (-79.32% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.11B |
| Stablecoin supply | $12.38B |
| DEX volume (24h) | $1.33B (+6.33% 1d) |
| App fees (24h, all protocols) | $6.21M |
| Chain fees (24h) | $363.74K |
| Jito MEV tips (24h) | $72.34K |
| **REV - Real Economic Value (24h)** | **$436.09K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.97B | -1.42% |
| USDT | $1.84B | -4.16% |
| USDGO | $1.23B | -0.96% |
| PYUSD | $684.65M | -1.71% |
| SOFID | $649.33M | +0.92% |
| USD1 | $480.07M | -0.72% |
| USDG | $330.32M | -0.11% |
| USDe | $268.86M | +0.35% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $158.27M |
| Raydium AMM | $143.35M |
| BisonFi | $131.80M |
| PumpSwap | $121.00M |
| Manifest Trade | $120.99M |
| pump.fun | $101.11M |
| Meteora DLMM | $99.23M |
| Scorch | $74.45M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.22M |
| pump.fun | $1.07M |
| Axiom | $283.22K |
| Collector Crypt | $268.27K |
| Jupiter Perpetual Exchange | $240.96K |
| Meteora DLMM | $232.85K |
| Orca DEX | $168.28K |
| Sat Rush | $145.13K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $25.41M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $316.10M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 56,206 | 25.30% | 0.9 s |
| Pump.fun | 46,471 | 21.50% | 1.1 s |
| Jupiter v6 | 2,461 | 46.10% | 24.3 s |
| Orca Whirlpools | 2,308 | 43.90% | 25.2 s |
| Raydium AMM v4 | 683 | 8.40% | 87.5 s |

Median failure rate across the sampled programs: **25.30%** (range 8.40% to 46.10%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **793.87 SOL**.

## Exchange and large-holder balances

8.76M SOL ($531.72M) across 3 publicly-attributed accounts. Net **5K SOL (0.05%) moved off exchanges** over the last 18.1 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 8.69M | $527.22M | 0.2/h | 4 |
| Coinbase | 38.92K | $2.36M | 537.3/h | 0 |
| Coinbase (2) | 35.20K | $2.14M | 151.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1281 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.296 | 1279 | 0.0000 |
| DEX volume moves with App fees | +0.290 | 1238 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1208 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1208 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.214 | 1249 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.210 | 1230 | 0.0000 |
| Total TPS moves with Program failure rate | +0.209 | 1230 | 0.0000 |
| Total TPS moves with Slot time | +0.187 | 1249 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1279 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.135 | 1208 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.128 | 1208 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 60.67 USD | Jupiter (on-chain DEX): 60.71 USD | -0.07% | agree |
| Circulating supply | getSupply (RPC): 596.95M SOL | CoinGecko: 596.95M SOL | -0.00% | agree |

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
