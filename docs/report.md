# Solana Ecosystem Report

*Generated 2026-12-04 09:50 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **DEX volume (24h)** (critical): DEX volume (24h) is 6.2 robust standard deviations above its 7-day baseline: a 93.2% move to 1,887,547,924.00 USD from a typical 977,025,911.00.
- 🔴 **App fees (24h, all protocols)** (critical): App fees (24h, all protocols) is 10.3 robust standard deviations above its 7-day baseline: a 82.7% move to 10,575,879.00 USD from a typical 5,789,423.00.
- 🟠 **SOL price** (warning): SOL price is 3.8 robust standard deviations below its 7-day baseline: a 6.8% move to 66.60 USD from a typical 71.42.
- 🟠 **Stablecoin supply** (warning): Stablecoin supply is 3.8 robust standard deviations below its 7-day baseline: a 8.5% move to 11,595,714,493.00 USD from a typical 12,672,771,675.50.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.1K |
| TPS (non-vote) | 1.1K |
| Slot time | 214.3 ms |
| Slot | 477M |
| Block height | 455M |
| Epoch | 1104 (93.00% complete, ~1.8h remaining) |
| Lifetime transactions | 569.6B |
| Circulating supply | 592.9M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 744.0K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent validators | 34 |
| Delinquent stake | 0.09% |
| Total active stake | 422.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.35% / 24.95% / 36.17% |
| Commission (stake-weighted, delegatable validators) | 3.81% |
| Stake on private (100% commission) validators | 23.34% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.98% | 0% |
| 2 | `CcaH…oTN1` | 16.3M | 3.87% | 7% |
| 3 | `3N7s…iD5g` | 11.6M | 2.75% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.40% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.35% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.28% | 5% |
| 7 | `26pV…3dJx` | 9.1M | 2.16% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.60% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $66.60 (+1.86% 24h) |
| Market cap | $39.49B (rank #7) |
| 24h volume | $8.18B |
| ATH | $293.31 (-77.29% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.40B |
| Stablecoin supply | $11.60B |
| DEX volume (24h) | $1.89B (+62.19% 1d) |
| App fees (24h, all protocols) | $10.58M |
| Chain fees (24h) | $440.98K |
| Jito MEV tips (24h) | $118.99K |
| **REV - Real Economic Value (24h)** | **$559.97K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.68B | -11.68% |
| USDT | $1.91B | +1.06% |
| USDGO | $959.92M | +4.01% |
| PYUSD | $711.53M | -3.22% |
| USD1 | $598.78M | -30.94% |
| USDG | $353.88M | -5.60% |
| SOFID | $302.99M | +8.22% |
| USDe | $268.30M | +11.20% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $568.61M |
| Raydium AMM | $217.88M |
| PumpSwap | $160.89M |
| BisonFi | $148.25M |
| Meteora DLMM | $146.28M |
| Manifest Trade | $135.05M |
| Deriverse | $97.82M |
| pump.fun | $76.29M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.67M |
| Jupiter Perpetual Exchange | $1.54M |
| Pyth Pro | $1.22M |
| pump.fun | $1.11M |
| Orca DEX | $437.24K |
| Meteora DLMM | $425.41K |
| Axiom | $351.88K |
| Raydium AMM | $333.02K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $7.47K |
| xStocks holder positions | 480 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $575.40M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 28,931 | 33.90% | 1.9 s |
| Pump.fun | 8,433 | 58.60% | 7.1 s |
| Orca Whirlpools | 3,857 | 48.60% | 14.4 s |
| Jupiter v6 | 2,992 | 56.90% | 19.7 s |
| Raydium AMM v4 | 577 | 27.50% | 103.7 s |

Median failure rate across the sampled programs: **48.60%** (range 27.50% to 58.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **934.32 SOL**.

## Exchange and large-holder balances

9.61M SOL ($640.04M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $619.38M | 0.3/h | 12 |
| Bitget | 118.70K | $7.91M | 172.4/h | 0 |
| Coinbase | 107.25K | $7.14M | 264.1/h | 0 |
| Kraken | 39.96K | $2.66M | 224.3/h | 0 |
| Bybit | 32.28K | $2.15M | 66.5/h | 0 |
| Coinbase (2) | 11.99K | $798.39K | 171.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1190 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.283 | 1149 | 0.0000 |
| SOL price moves with DeFi TVL | +0.274 | 1190 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1117 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1117 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.218 | 1158 | 0.0000 |
| Total TPS moves with Slot time | +0.189 | 1158 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.186 | 1139 | 0.0000 |
| Total TPS moves with Program failure rate | +0.185 | 1139 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.145 | 1117 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1117 | 0.0000 |
| DEX volume moves with REV | +0.128 | 1190 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 66.60 USD | Jupiter (on-chain DEX): 66.61 USD | -0.02% | agree |
| Circulating supply | getSupply (RPC): 592.95M SOL | CoinGecko: 592.95M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[Solana, Ethereum and other major blockchains advance post-quantum roadmaps amid fresh cryptography scares](https://www.theblock.co/news/ecosystems/2026-12-03-solana-ethereum-major-blockchains-advance-post-quantum-roadmaps-fresh-cryptography-scares-449707)** - The Block, 2026-12-03
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
