# Solana Ecosystem Report

*Generated 2026-12-24 20:09 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Delinquent stake** (critical): Delinquent stake is 8.6 robust standard deviations above its 7-day baseline: a 654.1% move to 0.28 % from a typical 0.04.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 214.7 ms |
| Slot | 486M |
| Block height | 464M |
| Epoch | 1123 (90.15% complete, ~2.5h remaining) |
| Lifetime transactions | 572.7B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 12.8K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 50 |
| Delinquent stake | 0.28% |
| Total active stake | 415.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.54% / 25.14% / 36.12% |
| Commission (stake-weighted, delegatable validators) | 3.95% |
| Stake on private (100% commission) validators | 23.70% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.03% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.93% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.67% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.38% | 0% |
| 6 | `26pV…3dJx` | 9.3M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.76 (+0.63% 24h) |
| Market cap | $35.65B (rank #7) |
| 24h volume | $2.99B |
| ATH | $293.31 (-79.63% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.10B |
| Stablecoin supply | $12.50B |
| DEX volume (24h) | $1.24B (-14.10% 1d) |
| App fees (24h, all protocols) | $6.40M |
| Chain fees (24h) | $310.66K |
| Jito MEV tips (24h) | $76.71K |
| **REV - Real Economic Value (24h)** | **$387.38K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.04B | -2.30% |
| USDT | $1.92B | -7.90% |
| USDGO | $1.24B | +2.59% |
| PYUSD | $674.18M | -0.68% |
| SOFID | $642.04M | +6.01% |
| USD1 | $483.44M | -4.54% |
| USDG | $330.79M | +0.68% |
| USDe | $268.17M | -0.02% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Manifest Trade | $155.83M |
| Orca DEX | $153.30M |
| Raydium AMM | $142.57M |
| BisonFi | $127.23M |
| Deriverse | $127.15M |
| PumpSwap | $105.57M |
| pump.fun | $86.84M |
| Meteora DLMM | $85.38M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.34M |
| pump.fun | $1.03M |
| Axiom | $283.25K |
| Meteora DLMM | $281.85K |
| Jupiter Lend | $211.54K |
| Jupiter Perpetual Exchange | $181.59K |
| Raydium AMM | $169.85K |
| Orca DEX | $152.09K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $20.49M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $312.89M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 64,905 | 31.80% | 0.9 s |
| Pump.fun | 47,564 | 45.40% | 1.1 s |
| Orca Whirlpools | 3,552 | 22.30% | 16.3 s |
| Jupiter v6 | 2,644 | 48.90% | 22.3 s |
| Raydium AMM v4 | 872 | 7.50% | 68.7 s |

Median failure rate across the sampled programs: **31.80%** (range 7.50% to 48.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.31K SOL**.

## Exchange and large-holder balances

9.37M SOL ($559.69M) across 6 publicly-attributed accounts. Net **33K SOL (0.36%) moved onto exchanges** over the last 19.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $537.84M | 0.2/h | 8 |
| Coinbase (2) | 153.15K | $9.15M | 278/h | 0 |
| Bybit | 92.28K | $5.51M | 352.6/h | 0 |
| Kraken | 77.00K | $4.60M | 86.1/h | 0 |
| Bitget | 21.82K | $1.30M | 122.2/h | 0 |
| Coinbase | 21.31K | $1.27M | 346.2/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1251 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.310 | 1210 | 0.0000 |
| SOL price moves with DeFi TVL | +0.296 | 1251 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1178 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1178 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.212 | 1219 | 0.0000 |
| Total TPS moves with Program failure rate | +0.209 | 1200 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.209 | 1200 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1219 | 0.0000 |
| DEX volume moves with REV | +0.141 | 1251 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1178 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1178 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.76 USD | Jupiter (on-chain DEX): 59.73 USD | +0.05% | agree |
| Circulating supply | getSupply (RPC): 596.53M SOL | CoinGecko: 596.53M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-24
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26
- [amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) - updated 2026-11-30

**Recently merged SIMDs:**

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-24
- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-23
- [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-23
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21

**Latest Agave release:** [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[The Year in Solana 2026: Faster Than Ever, Despite a Brutal Market](https://decrypt.co/385516/year-in-solana-2026-faster-than-ever-brutal-market)** - Decrypt, 2026-12-24
- **[Welcome to The Trenches: Decrypt and Phantom's New Meme Coin Situation Room](https://decrypt.co/385612/welcome-to-the-trenches-decrypt-and-phantoms-new-meme-coin-situation-room)** - Decrypt, 2026-12-23
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
