# Solana Ecosystem Report

*Generated 2026-12-28 10:09 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.5K |
| TPS (non-vote) | 1.5K |
| Slot time | 214.3 ms |
| Slot | 487M |
| Block height | 465M |
| Epoch | 1127 (21.72% complete, ~20.1h remaining) |
| Lifetime transactions | 573.2B |
| Circulating supply | 596.7M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 86.1K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 55 |
| Delinquent stake | 0.01% |
| Total active stake | 416.8M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.65% / 25.21% / 36.19% |
| Commission (stake-weighted, delegatable validators) | 3.90% |
| Stake on private (100% commission) validators | 23.61% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.2M | 4.13% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.91% | 0% |
| 3 | `3N7s…iD5g` | 11.3M | 2.72% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.20% | 7% |
| 7 | `Catz…Diqb` | 9.0M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $58.71 (-2.54% 24h) |
| Market cap | $35.03B (rank #7) |
| 24h volume | $1.63B |
| ATH | $293.31 (-79.98% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.03B |
| Stablecoin supply | $12.37B |
| DEX volume (24h) | $767.68M (-15.46% 1d) |
| App fees (24h, all protocols) | $5.04M |
| Chain fees (24h) | $256.56K |
| Jito MEV tips (24h) | $72.15K |
| **REV - Real Economic Value (24h)** | **$328.72K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.97B | -1.27% |
| USDT | $1.84B | -6.12% |
| USDGO | $1.24B | +2.47% |
| PYUSD | $690.86M | -0.69% |
| SOFID | $647.38M | +5.42% |
| USD1 | $483.43M | +0.04% |
| USDG | $331.78M | +7.35% |
| USDe | $267.94M | +0.07% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $128.44M |
| Raydium AMM | $105.56M |
| PumpSwap | $99.53M |
| pump.fun | $82.95M |
| BisonFi | $80.89M |
| Deriverse | $62.67M |
| Manifest Trade | $60.12M |
| Meteora DLMM | $43.68M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| pump.fun | $903.57K |
| PumpSwap | $837.24K |
| Axiom | $238.92K |
| Jupiter Perpetual Exchange | $199.87K |
| LaunchLab | $144.99K |
| Meteora DLMM | $129.66K |
| Sat Rush | $128.06K |
| Orca DEX | $126.74K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $17.82M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $324.47M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 46,617 | 28.00% | 1.3 s |
| Pump.fun | 24,791 | 38.30% | 2.4 s |
| Jupiter v6 | 2,057 | 48.60% | 29.1 s |
| Raydium AMM v4 | 730 | 14.20% | 82.1 s |
| Orca Whirlpools | 706 | 38.90% | 84.4 s |

Median failure rate across the sampled programs: **38.30%** (range 14.20% to 48.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.32K SOL**.

## Exchange and large-holder balances

9.24M SOL ($542.24M) across 6 publicly-attributed accounts. Net **65K SOL (0.70%) moved off exchanges** over the last 20.4 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $528.39M | 0.2/h | 7 |
| Coinbase (2) | 74.95K | $4.40M | 131.5/h | 0 |
| Kraken | 55.30K | $3.25M | 100.7/h | 0 |
| Coinbase | 50.19K | $2.95M | 126.5/h | 0 |
| Bybit | 39.51K | $2.32M | 158.4/h | 0 |
| Bitget | 16.00K | $939.07K | 146/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1267 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.301 | 1265 | 0.0000 |
| DEX volume moves with App fees | +0.294 | 1224 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1194 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1194 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1235 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.213 | 1216 | 0.0000 |
| Total TPS moves with Program failure rate | +0.212 | 1216 | 0.0000 |
| Total TPS moves with Slot time | +0.186 | 1235 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1194 | 0.0000 |
| DEX volume moves with REV | +0.134 | 1265 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1194 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 58.71 USD | Jupiter (on-chain DEX): 58.66 USD | +0.09% | agree |
| Circulating supply | getSupply (RPC): 596.75M SOL | CoinGecko: 596.75M SOL | -0.00% | agree |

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
