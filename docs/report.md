# Solana Ecosystem Report

*Generated 2026-12-23 20:05 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **DEX volume (24h)** (warning): DEX volume (24h) is 4.1 robust standard deviations above its 7-day baseline: a 42.7% move to 1,448,221,498.00 USD from a typical 1,014,526,171.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.3K |
| TPS (non-vote) | 2.3K |
| Slot time | 217.8 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1122 (97.58% complete, ~0.6h remaining) |
| Lifetime transactions | 572.5B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 653.1K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 641 |
| Delinquent validators | 49 |
| Delinquent stake | 0.03% |
| Total active stake | 416.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.48% / 25.03% / 35.99% |
| Commission (stake-weighted, delegatable validators) | 3.96% |
| Stake on private (100% commission) validators | 23.64% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.02% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.66% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.3M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.57% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.32 (+2.34% 24h) |
| Market cap | $35.38B (rank #7) |
| 24h volume | $3.80B |
| ATH | $293.31 (-79.78% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.04B |
| Stablecoin supply | $12.45B |
| DEX volume (24h) | $1.45B (+51.47% 1d) |
| App fees (24h, all protocols) | $6.39M |
| Chain fees (24h) | $345.06K |
| Jito MEV tips (24h) | $97.01K |
| **REV - Real Economic Value (24h)** | **$442.07K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.00B | -2.77% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.24B | +5.71% |
| PYUSD | $667.96M | -1.71% |
| SOFID | $613.85M | +0.59% |
| USD1 | $483.12M | -6.38% |
| USDG | $300.40M | -12.01% |
| USDe | $268.19M | +0.01% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $243.73M |
| Deriverse | $152.55M |
| PumpSwap | $148.71M |
| BisonFi | $143.11M |
| Raydium AMM | $137.13M |
| Meteora DLMM | $109.10M |
| Scorch | $88.10M |
| Manifest Trade | $85.46M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.28M |
| pump.fun | $1.00M |
| Jupiter Perpetual Exchange | $339.27K |
| Meteora DLMM | $322.95K |
| Axiom | $307.02K |
| Collector Crypt | $264.80K |
| Orca DEX | $211.49K |
| Raydium AMM | $177.60K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $29.58M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $314.36M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 122,452 (approx.) | 63.40% | 0.4 s |
| Pump.fun | 23,040 | 61.70% | 2.4 s |
| Jupiter v6 | 4,909 | 62.30% | 12.2 s |
| Orca Whirlpools | 3,908 | 53.80% | 15.2 s |
| Raydium AMM v4 | 2,077 | 21.30% | 28.7 s |

Median failure rate across the sampled programs: **61.70%** (range 21.30% to 63.40%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.79K SOL**.

## Exchange and large-holder balances

9.18M SOL ($544.30M) across 5 publicly-attributed accounts. Net **39K SOL (0.42%) moved off exchanges** over the last 23.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $533.88M | 0.2/h | 7 |
| Kraken | 83.23K | $4.94M | 97.1/h | 0 |
| Bybit | 40.79K | $2.42M | 194.6/h | 0 |
| Coinbase | 34.61K | $2.05M | 436.4/h | 0 |
| Coinbase (2) | 17.09K | $1.01M | 430.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1247 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.313 | 1206 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.293 | 1247 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1174 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1174 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.210 | 1215 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.206 | 1196 | 0.0000 |
| Total TPS moves with Program failure rate | +0.205 | 1196 | 0.0000 |
| Total TPS moves with Slot time | +0.182 | 1215 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1174 | 0.0000 |
| DEX volume moves with REV | +0.139 | 1247 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1174 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.32 USD | Jupiter (on-chain DEX): 59.34 USD | -0.03% | agree |
| Circulating supply | getSupply (RPC): 596.47M SOL | CoinGecko: 596.47M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-23
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26
- [amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) - updated 2026-11-30

**Recently merged SIMDs:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-23
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-23
- [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-23
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21

**Latest Agave release:** [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[Welcome to The Trenches: Decrypt and Phantom's New Meme Coin Situation Room](https://decrypt.co/385612/welcome-to-the-trenches-decrypt-and-phantoms-new-meme-coin-situation-room)** - Decrypt, 2026-12-23
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
