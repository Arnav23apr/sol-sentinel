# Solana Ecosystem Report

*Generated 2026-12-29 11:24 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 215.8 ms |
| Slot | 487M |
| Block height | 465M |
| Epoch | 1128 (18.81% complete, ~21.0h remaining) |
| Lifetime transactions | 573.4B |
| Circulating supply | 596.8M SOL |
| Inflation (annual) | 3.49% |
| AMM write-lock congestion (150-slot window) | 4.70% of slots needed a priority fee (max 538.3K µlam/CU) |
| Node version (RPC) | 4.5.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 57 |
| Delinquent stake | 0.03% |
| Total active stake | 416.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.74% / 25.34% / 36.22% |
| Commission (stake-weighted, delegatable validators) | 3.90% |
| Stake on private (100% commission) validators | 23.63% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 17.2M | 4.14% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.91% | 0% |
| 3 | `3N7s…iD5g` | 11.6M | 2.79% | 0% |
| 4 | `51JB…UNAm` | 10.5M | 2.53% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.38% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.20% | 7% |
| 7 | `Catz…Diqb` | 9.1M | 2.17% | 5% |
| 8 | `9QU2…29mF` | 8.2M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.6M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.32 (+0.93% 24h) |
| Market cap | $35.40B (rank #7) |
| 24h volume | $1.30B |
| ATH | $293.31 (-79.78% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.09B |
| Stablecoin supply | $12.45B |
| DEX volume (24h) | $1.21B (+49.84% 1d) |
| App fees (24h, all protocols) | $5.89M |
| Chain fees (24h) | $292.79K |
| Jito MEV tips (24h) | $72.56K |
| **REV - Real Economic Value (24h)** | **$365.36K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.03B | +0.04% |
| USDT | $1.85B | -5.61% |
| USDGO | $1.24B | +2.64% |
| PYUSD | $696.76M | +1.61% |
| SOFID | $651.62M | +6.30% |
| USD1 | $480.23M | -0.72% |
| USDG | $334.98M | +5.19% |
| USDe | $267.99M | -0.24% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $175.58M |
| Raydium AMM | $142.54M |
| Orca DEX | $127.37M |
| Deriverse | $113.48M |
| BisonFi | $106.67M |
| Manifest Trade | $90.17M |
| pump.fun | $79.38M |
| Meteora DLMM | $78.07M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.16M |
| pump.fun | $968.46K |
| Axiom | $259.94K |
| Jupiter Perpetual Exchange | $215.27K |
| Securitize Tokenized AAA CLO Fund | $201.95K |
| Sat Rush | $200.66K |
| Collector Crypt | $187.14K |
| Raydium AMM | $178.42K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $19.41M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $324.32M |

## Program activity and chain health

Chain tip lag: **+1.2 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 50,825 | 22.80% | 1.1 s |
| Pump.fun | 32,927 | 26.50% | 1.5 s |
| Jupiter v6 | 8,983 | 76.40% | 6.3 s |
| Orca Whirlpools | 7,985 | 57.40% | 6.9 s |
| Raydium AMM v4 | 901 | 26.00% | 66.5 s |

Median failure rate across the sampled programs: **26.50%** (range 22.80% to 76.40%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.60K SOL**.

## Exchange and large-holder balances

8.92M SOL ($529.18M) across 5 publicly-attributed accounts. Net **88K SOL (0.97%) moved off exchanges** over the last 14.5 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 8.69M | $515.49M | 0.2/h | 5 |
| Kraken | 73.77K | $4.38M | 135.3/h | 0 |
| Coinbase (2) | 59.71K | $3.54M | 154.5/h | 0 |
| Bybit | 58.80K | $3.49M | 543.8/h | 0 |
| Coinbase | 38.46K | $2.28M | 139.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1270 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.304 | 1268 | 0.0000 |
| DEX volume moves with App fees | +0.298 | 1227 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.241 | 1197 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1197 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.214 | 1238 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.214 | 1219 | 0.0000 |
| Total TPS moves with Program failure rate | +0.213 | 1219 | 0.0000 |
| Total TPS moves with Slot time | +0.187 | 1238 | 0.0000 |
| DEX volume moves with REV | +0.139 | 1268 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.138 | 1197 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1197 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.32 USD | Jupiter (on-chain DEX): 59.45 USD | -0.22% | agree |
| Circulating supply | getSupply (RPC): 596.80M SOL | CoinGecko: 596.80M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *merged*, updated 2026-12-28
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

**Recently merged SIMDs:**

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-28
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
