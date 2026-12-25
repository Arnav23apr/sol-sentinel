# Solana Ecosystem Report

*Generated 2026-12-25 14:23 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.5K |
| TPS (non-vote) | 1.5K |
| Slot time | 214.3 ms |
| Slot | 486M |
| Block height | 464M |
| Epoch | 1124 (60.49% complete, ~10.2h remaining) |
| Lifetime transactions | 572.8B |
| Circulating supply | 596.6M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 1.4M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 50 |
| Delinquent stake | 0.11% |
| Total active stake | 416.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.61% / 25.18% / 36.16% |
| Commission (stake-weighted, delegatable validators) | 3.89% |
| Stake on private (100% commission) validators | 23.64% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.2M | 4.13% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.91% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.67% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $61.71 (+2.04% 24h) |
| Market cap | $36.81B (rank #7) |
| 24h volume | $3.02B |
| ATH | $293.31 (-78.96% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.16B |
| Stablecoin supply | $12.45B |
| DEX volume (24h) | $1.42B (+13.75% 1d) |
| App fees (24h, all protocols) | $5.68M |
| Chain fees (24h) | $294.26K |
| Jito MEV tips (24h) | $58.07K |
| **REV - Real Economic Value (24h)** | **$352.33K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.95B | -3.87% |
| USDT | $1.92B | -7.90% |
| USDGO | $1.24B | +2.59% |
| PYUSD | $703.09M | +2.75% |
| SOFID | $643.74M | +5.81% |
| USD1 | $483.71M | -2.08% |
| USDG | $331.35M | +5.29% |
| USDe | $268.11M | 0.00% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Manifest Trade | $182.63M |
| Orca DEX | $178.43M |
| PumpSwap | $170.37M |
| BisonFi | $127.72M |
| Raydium AMM | $122.34M |
| Meteora DLMM | $112.94M |
| Deriverse | $102.80M |
| pump.fun | $83.90M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.23M |
| pump.fun | $999.29K |
| Meteora DLMM | $281.85K |
| Collector Crypt | $279.08K |
| Axiom | $230.48K |
| Jupiter Perpetual Exchange | $165.81K |
| Orca DEX | $152.86K |
| Sanctum Validator LSTs | $140.58K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $20.08M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $313.94M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 44,797 | 22.90% | 1.3 s |
| Pump.fun | 19,719 | 29.00% | 3 s |
| Jupiter v6 | 3,264 | 64.10% | 15 s |
| Orca Whirlpools | 1,966 | 34.90% | 30.2 s |
| Raydium AMM v4 | 651 | 4.30% | 91.9 s |

Median failure rate across the sampled programs: **29.00%** (range 4.30% to 64.10%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.70K SOL**.

## Exchange and large-holder balances

9.31M SOL ($574.51M) across 6 publicly-attributed accounts. Net **13K SOL (0.14%) moved off exchanges** over the last 23.9 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $555.39M | 0.2/h | 8 |
| Coinbase (2) | 121.63K | $7.51M | 168.1/h | 0 |
| Kraken | 66.61K | $4.11M | 108.1/h | 0 |
| Bybit | 59.59K | $3.68M | 54.9/h | 0 |
| Coinbase | 41.95K | $2.59M | 191.7/h | 0 |
| Bitget | 20.00K | $1.23M | 152.2/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1254 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.301 | 1213 | 0.0000 |
| SOL price moves with DeFi TVL | +0.295 | 1254 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1181 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1181 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1222 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.209 | 1203 | 0.0000 |
| Total TPS moves with Program failure rate | +0.208 | 1203 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1222 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1181 | 0.0000 |
| DEX volume moves with REV | +0.135 | 1254 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1181 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 61.71 USD | Jupiter (on-chain DEX): 61.49 USD | +0.36% | agree |
| Circulating supply | getSupply (RPC): 596.58M SOL | CoinGecko: 596.58M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-24
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-25
- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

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

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
