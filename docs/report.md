# Solana Ecosystem Report

*Generated 2026-12-24 06:53 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.1K |
| TPS (non-vote) | 1.1K |
| Slot time | 214.7 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1123 (39.21% complete, ~15.7h remaining) |
| Lifetime transactions | 572.6B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 1.8M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 52 |
| Delinquent stake | 0.06% |
| Total active stake | 416.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.50% / 25.08% / 36.04% |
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
| 6 | `26pV…3dJx` | 9.3M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.44 (+1.59% 24h) |
| Market cap | $35.46B (rank #7) |
| 24h volume | $2.73B |
| ATH | $293.31 (-79.73% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.06B |
| Stablecoin supply | $12.46B |
| DEX volume (24h) | $1.33B (-8.17% 1d) |
| App fees (24h, all protocols) | $6.35M |
| Chain fees (24h) | $310.66K |
| Jito MEV tips (24h) | $76.14K |
| **REV - Real Economic Value (24h)** | **$386.80K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.99B | -3.00% |
| USDT | $1.92B | -7.90% |
| USDGO | $1.24B | +2.43% |
| PYUSD | $683.85M | +0.81% |
| SOFID | $649.88M | +7.40% |
| USD1 | $483.16M | -4.54% |
| USDG | $301.24M | -8.30% |
| USDe | $268.18M | +0.02% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $150.84M |
| BisonFi | $143.11M |
| Raydium AMM | $130.44M |
| Deriverse | $129.59M |
| Meteora DLMM | $109.10M |
| PumpSwap | $105.57M |
| Scorch | $88.10M |
| Manifest Trade | $86.70M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.34M |
| pump.fun | $1.03M |
| Meteora DLMM | $322.95K |
| Axiom | $307.02K |
| Collector Crypt | $270.00K |
| Jupiter Perpetual Exchange | $181.59K |
| Raydium AMM | $181.04K |
| Orca DEX | $135.99K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $23.30M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $314.28M |

## Program activity and chain health

Chain tip lag: **+0.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 29,095 | 16.40% | 1.9 s |
| Pump.fun | 10,684 | 27.10% | 5.6 s |
| Jupiter v6 | 2,613 | 46.70% | 22.8 s |
| Orca Whirlpools | 1,566 | 46.60% | 37.8 s |
| Raydium AMM v4 | 801 | 12.10% | 74.7 s |

Median failure rate across the sampled programs: **27.10%** (range 12.10% to 46.70%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.20K SOL**.

## Exchange and large-holder balances

9.33M SOL ($554.53M) across 6 publicly-attributed accounts. Net **133K SOL (1.45%) moved onto exchanges** over the last 16.4 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $534.96M | 0.2/h | 8 |
| Coinbase (2) | 160.88K | $9.56M | 222.9/h | 0 |
| Kraken | 82.52K | $4.90M | 159.8/h | 0 |
| Bybit | 40.79K | $2.42M | 44/h | 0 |
| Coinbase | 26.37K | $1.57M | 229.6/h | 0 |
| Bitget | 18.60K | $1.11M | 183.5/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1249 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.312 | 1208 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.294 | 1249 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1176 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1176 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1217 | 0.0000 |
| Total TPS moves with Program failure rate | +0.208 | 1198 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.208 | 1198 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1217 | 0.0000 |
| DEX volume moves with REV | +0.143 | 1249 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1176 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1176 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.44 USD | Jupiter (on-chain DEX): 59.35 USD | +0.15% | agree |
| Circulating supply | getSupply (RPC): 596.53M SOL | CoinGecko: 596.53M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-23
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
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
