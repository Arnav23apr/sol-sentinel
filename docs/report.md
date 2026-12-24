# Solana Ecosystem Report

*Generated 2026-12-24 00:32 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 215.4 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1123 (14.75% complete, ~22.0h remaining) |
| Lifetime transactions | 572.5B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 380.7K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 50 |
| Delinquent stake | 0.04% |
| Total active stake | 416.1M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.50% / 25.07% / 36.03% |
| Commission (stake-weighted, delegatable validators) | 3.94% |
| Stake on private (100% commission) validators | 23.64% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.02% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.67% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.52% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.3M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.14 (-0.89% 24h) |
| Market cap | $35.28B (rank #7) |
| 24h volume | $3.00B |
| ATH | $293.31 (-79.84% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.04B |
| Stablecoin supply | $12.40B |
| DEX volume (24h) | $1.38B (-4.42% 1d) |
| App fees (24h, all protocols) | $6.48M |
| Chain fees (24h) | $345.06K |
| Jito MEV tips (24h) | $79.30K |
| **REV - Real Economic Value (24h)** | **$424.36K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.95B | -3.65% |
| USDT | $1.92B | -10.05% |
| USDGO | $1.24B | +5.71% |
| PYUSD | $666.56M | -1.93% |
| SOFID | $650.12M | +6.58% |
| USD1 | $483.22M | -6.38% |
| USDG | $300.85M | -11.88% |
| USDe | $268.21M | +0.01% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $174.00M |
| PumpSwap | $148.71M |
| BisonFi | $143.11M |
| Deriverse | $142.96M |
| Raydium AMM | $136.77M |
| Meteora DLMM | $109.10M |
| Scorch | $88.10M |
| Manifest Trade | $86.42M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.28M |
| pump.fun | $1.00M |
| Jupiter Perpetual Exchange | $339.27K |
| Meteora DLMM | $322.95K |
| Collector Crypt | $315.99K |
| Axiom | $307.02K |
| Raydium AMM | $192.75K |
| Orca DEX | $170.22K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $25.29M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $314.37M |

## Program activity and chain health

Chain tip lag: **+0.6 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 64,415 | 41.10% | 0.9 s |
| Pump.fun | 28,969 | 44.70% | 1.9 s |
| Jupiter v6 | 2,634 | 47.50% | 22.6 s |
| Orca Whirlpools | 1,775 | 33.70% | 33.6 s |
| Raydium AMM v4 | 1,146 | 4.90% | 52.1 s |

Median failure rate across the sampled programs: **41.10%** (range 4.90% to 47.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.32K SOL**.

## Exchange and large-holder balances

9.33M SOL ($551.90M) across 6 publicly-attributed accounts. Net **134K SOL (1.46%) moved onto exchanges** over the last 23.8 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $532.26M | 0.2/h | 8 |
| Coinbase (2) | 163.60K | $9.68M | 299/h | 0 |
| Kraken | 82.88K | $4.90M | 48.5/h | 0 |
| Bybit | 40.79K | $2.41M | 89.5/h | 0 |
| Coinbase | 29.08K | $1.72M | 271.5/h | 0 |
| Bitget | 15.71K | $929.15K | 80.8/h | 1 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1248 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.310 | 1207 | 0.0000 |
| SOL price moves with DeFi TVL | +0.293 | 1248 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1175 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1175 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1216 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.208 | 1197 | 0.0000 |
| Total TPS moves with Program failure rate | +0.207 | 1197 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1216 | 0.0000 |
| DEX volume moves with REV | +0.141 | 1248 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1175 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1175 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.14 USD | Jupiter (on-chain DEX): 59.07 USD | +0.12% | agree |
| Circulating supply | getSupply (RPC): 596.53M SOL | CoinGecko: 596.53M SOL | -0.00% | agree |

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
