# Solana Ecosystem Report

*Generated 2026-12-04 18:31 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **DEX volume (24h)** (critical): DEX volume (24h) is 7.9 robust standard deviations above its 7-day baseline: a 150.5% move to 2,532,778,956.00 USD from a typical 1,011,052,011.00.
- 🔴 **App fees (24h, all protocols)** (critical): App fees (24h, all protocols) is 10.3 robust standard deviations above its 7-day baseline: a 85.1% move to 10,718,481.00 USD from a typical 5,791,181.00.
- 🔴 **SOL price** (critical): SOL price is 6.7 robust standard deviations below its 7-day baseline: a 11.1% move to 63.21 USD from a typical 71.14.
- 🟠 **DeFi TVL** (warning): DeFi TVL is 5.2 robust standard deviations below its 7-day baseline: a 6.3% move to 4,326,212,055.00 USD from a typical 4,615,275,803.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.8K |
| TPS (non-vote) | 2.8K |
| Slot time | 215.1 ms |
| Slot | 477M |
| Block height | 455M |
| Epoch | 1105 (26.72% complete, ~18.9h remaining) |
| Lifetime transactions | 569.7B |
| Circulating supply | 593.0M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 3.1M µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 36 |
| Delinquent stake | 0.09% |
| Total active stake | 420.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.29% / 24.70% / 35.83% |
| Commission (stake-weighted, delegatable validators) | 3.79% |
| Stake on private (100% commission) validators | 23.45% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.5M | 3.94% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.80% | 7% |
| 3 | `3N7s…iD5g` | 11.6M | 2.77% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.42% | 0% |
| 5 | `51JB…UNAm` | 10.0M | 2.37% | 10% |
| 6 | `26pV…3dJx` | 9.1M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.11% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.5M | 1.54% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $63.21 (-5.30% 24h) |
| Market cap | $37.50B (rank #7) |
| 24h volume | $6.44B |
| ATH | $293.31 (-78.45% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.33B |
| Stablecoin supply | $12.17B |
| DEX volume (24h) | $2.53B (+117.63% 1d) |
| App fees (24h, all protocols) | $10.72M |
| Chain fees (24h) | $440.98K |
| Jito MEV tips (24h) | $107.80K |
| **REV - Real Economic Value (24h)** | **$548.77K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.22B | -3.36% |
| USDT | $1.91B | +1.06% |
| USDGO | $955.87M | +3.58% |
| PYUSD | $699.83M | -4.80% |
| USD1 | $577.17M | -33.48% |
| USDG | $354.39M | -5.43% |
| SOFID | $302.81M | +8.22% |
| USDe | $268.33M | +11.19% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $457.74M |
| BisonFi | $347.22M |
| Meteora DLMM | $257.80M |
| Raydium AMM | $206.69M |
| PumpSwap | $160.89M |
| Scorch | $155.33M |
| pump.fun | $83.95M |
| Deriverse | $83.00M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.67M |
| Jupiter Perpetual Exchange | $1.54M |
| Pyth Pro | $1.22M |
| pump.fun | $1.11M |
| Meteora DLMM | $536.45K |
| Axiom | $383.49K |
| Orca DEX | $326.29K |
| Raydium AMM | $297.68K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $6.47K |
| xStocks holder positions | 484 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $247.21M |

## Program activity and chain health

Chain tip lag: **+0.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 52,273 | 48.70% | 1.1 s |
| Pump.fun | 20,985 | 59.90% | 2.8 s |
| Jupiter v6 | 8,560 | 73.80% | 6.9 s |
| Orca Whirlpools | 6,862 | 72.20% | 8.6 s |
| Raydium AMM v4 | 1,333 | 34.60% | 44.7 s |

Median failure rate across the sampled programs: **59.90%** (range 34.60% to 73.80%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.05K SOL**.

## Exchange and large-holder balances

9.54M SOL ($602.86M) across 6 publicly-attributed accounts. Net **48K SOL (0.51%) moved onto exchanges** over the last 23.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $587.85M | 0.3/h | 12 |
| Coinbase | 85.53K | $5.41M | 369.2/h | 0 |
| Bitget | 56.67K | $3.58M | 174.2/h | 0 |
| Kraken | 44.50K | $2.81M | 375/h | 0 |
| Bybit | 32.28K | $2.04M | 43.5/h | 0 |
| Coinbase (2) | 18.46K | $1.17M | 404.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1191 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.285 | 1150 | 0.0000 |
| SOL price moves with DeFi TVL | +0.276 | 1191 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.247 | 1118 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1118 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.218 | 1159 | 0.0000 |
| Total TPS moves with Slot time | +0.189 | 1159 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.187 | 1140 | 0.0000 |
| Total TPS moves with Program failure rate | +0.186 | 1140 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.145 | 1118 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1118 | 0.0000 |
| DEX volume moves with REV | +0.126 | 1191 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 63.21 USD | Jupiter (on-chain DEX): 63.40 USD | -0.30% | agree |
| Circulating supply | getSupply (RPC): 593.00M SOL | CoinGecko: 593.00M SOL | -0.00% | agree |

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

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
