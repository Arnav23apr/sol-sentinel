# Solana Ecosystem Report

*Generated 2026-12-27 00:13 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.9K |
| TPS (non-vote) | 1.9K |
| Slot time | 215.4 ms |
| Slot | 486M |
| Block height | 464M |
| Epoch | 1125 (90.90% complete, ~2.4h remaining) |
| Lifetime transactions | 573.0B |
| Circulating supply | 596.6M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 63.4K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 54 |
| Delinquent stake | 0.07% |
| Total active stake | 416.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.60% / 25.13% / 36.11% |
| Commission (stake-weighted, delegatable validators) | 3.89% |
| Stake on private (100% commission) validators | 23.63% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.2M | 4.13% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.91% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.1M | 2.18% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.93 (-2.12% 24h) |
| Market cap | $35.75B (rank #7) |
| 24h volume | $1.17B |
| ATH | $293.31 (-79.57% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.08B |
| Stablecoin supply | $12.49B |
| DEX volume (24h) | $1.25B (-11.98% 1d) |
| App fees (24h, all protocols) | $4.58M |
| Chain fees (24h) | $238.34K |
| Jito MEV tips (24h) | $69.90K |
| **REV - Real Economic Value (24h)** | **$308.24K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.07B | -1.51% |
| USDT | $1.84B | -6.12% |
| USDGO | $1.24B | +2.47% |
| PYUSD | $701.77M | +0.13% |
| SOFID | $644.23M | +5.44% |
| USD1 | $483.44M | +0.04% |
| USDG | $331.48M | +8.38% |
| USDe | $267.98M | 0.00% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $229.47M |
| BisonFi | $107.91M |
| Orca DEX | $100.87M |
| Raydium AMM | $99.58M |
| pump.fun | $74.35M |
| Manifest Trade | $68.84M |
| Meteora DLMM | $66.88M |
| Deriverse | $62.73M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.15M |
| pump.fun | $908.72K |
| Axiom | $202.63K |
| Jupiter Perpetual Exchange | $176.10K |
| Collector Crypt | $173.09K |
| Jupiter Lend | $150.73K |
| Orca DEX | $109.31K |
| Phantom Wallet | $95.48K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $8.13M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $323.63M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 47,799 | 34.30% | 1.1 s |
| Pump.fun | 31,407 | 39.20% | 1.7 s |
| Jupiter v6 | 1,966 | 35.20% | 29.9 s |
| Orca Whirlpools | 1,461 | 31.60% | 37.9 s |
| Raydium AMM v4 | 891 | 5.30% | 67 s |

Median failure rate across the sampled programs: **34.30%** (range 5.30% to 39.20%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.63K SOL**.

## Exchange and large-holder balances

9.23M SOL ($553.43M) across 6 publicly-attributed accounts. Net **47K SOL (0.51%) moved off exchanges** over the last 20.5 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $539.37M | 0.2/h | 8 |
| Coinbase (2) | 98.63K | $5.91M | 272.9/h | 0 |
| Kraken | 57.06K | $3.42M | 51.5/h | 0 |
| Coinbase | 32.60K | $1.95M | 232.9/h | 0 |
| Bybit | 30.86K | $1.85M | 72.7/h | 0 |
| Bitget | 15.47K | $927.33K | 93.8/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1261 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.300 | 1261 | 0.0000 |
| DEX volume moves with App fees | +0.300 | 1220 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1188 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1188 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.212 | 1229 | 0.0000 |
| Total TPS moves with Program failure rate | +0.210 | 1210 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.210 | 1210 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1229 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.140 | 1188 | 0.0000 |
| DEX volume moves with REV | +0.136 | 1261 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.132 | 1188 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.93 USD | Jupiter (on-chain DEX): 59.97 USD | -0.07% | agree |
| Circulating supply | getSupply (RPC): 596.64M SOL | CoinGecko: 596.64M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-24
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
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

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
