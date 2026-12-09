# Solana Ecosystem Report

*Generated 2026-12-09 14:13 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **Stablecoin supply** (warning): Stablecoin supply is 5.1 robust standard deviations above its 7-day baseline: a 8.0% move to 13,000,331,668.00 USD from a typical 12,035,880,356.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 213.2 ms |
| Slot | 479M |
| Block height | 457M |
| Epoch | 1109 (78.25% complete, ~5.6h remaining) |
| Lifetime transactions | 570.4B |
| Circulating supply | 593.9M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 858.6K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 635 |
| Delinquent validators | 39 |
| Delinquent stake | 0.09% |
| Total active stake | 412.4M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.56% / 25.09% / 35.76% |
| Commission (stake-weighted, delegatable validators) | 3.82% |
| Stake on private (100% commission) validators | 23.86% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.94% | 0% |
| 2 | `CcaH…oTN1` | 16.2M | 3.93% | 7% |
| 3 | `3N7s…iD5g` | 11.3M | 2.75% | 0% |
| 4 | `51JB…UNAm` | 10.2M | 2.48% | 10% |
| 5 | `8Gbw…F8iD` | 10.2M | 2.46% | 0% |
| 6 | `26pV…3dJx` | 9.0M | 2.19% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.93% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.71% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $62.09 (+3.66% 24h) |
| Market cap | $36.87B (rank #7) |
| 24h volume | $3.16B |
| ATH | $293.31 (-78.83% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.24B |
| Stablecoin supply | $13.00B |
| DEX volume (24h) | $1.04B (-27.83% 1d) |
| App fees (24h, all protocols) | $5.86M |
| Chain fees (24h) | $294.45K |
| Jito MEV tips (24h) | $84.66K |
| **REV - Real Economic Value (24h)** | **$379.11K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.56B | +4.14% |
| USDT | $2.08B | -5.44% |
| USDGO | $970.63M | +1.36% |
| PYUSD | $691.15M | -6.11% |
| SOFID | $611.95M | +106.21% |
| USD1 | $557.09M | -19.51% |
| USDG | $357.69M | -2.87% |
| USDe | $267.96M | +7.87% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $188.90M |
| Meteora DLMM | $140.87M |
| Raydium AMM | $125.00M |
| BisonFi | $119.30M |
| PumpSwap | $104.90M |
| pump.fun | $84.59M |
| Deriverse | $42.32M |
| Scorch | $38.37M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.13M |
| pump.fun | $1.09M |
| Axiom | $308.20K |
| Meteora DLMM | $212.80K |
| Collector Crypt | $176.18K |
| Jupiter Perpetual Exchange | $169.36K |
| Lunar Lander | $146.43K |
| Raydium AMM | $140.84K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 467 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $268.94M |

## Program activity and chain health

Chain tip lag: **+0.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 77,861 | 32.50% | 0.6 s |
| Pump.fun | 16,762 | 21.20% | 3.4 s |
| Orca Whirlpools | 2,554 | 13.60% | 22.8 s |
| Jupiter v6 | 2,231 | 51.50% | 26.6 s |
| Raydium AMM v4 | 640 | 11.60% | 93.6 s |

Median failure rate across the sampled programs: **21.20%** (range 11.60% to 51.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **786.49 SOL**.

## Exchange and large-holder balances

9.20M SOL ($570.96M) across 6 publicly-attributed accounts. Net **35K SOL (0.38%) moved onto exchanges** over the last 22.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $558.81M | 0.3/h | 14 |
| Coinbase (2) | 91.84K | $5.70M | 170.7/h | 0 |
| Kraken | 33.53K | $2.08M | 255.3/h | 0 |
| Bybit | 26.68K | $1.66M | 198.7/h | 0 |
| Bitget | 22.64K | $1.41M | 173.9/h | 0 |
| Coinbase | 21.05K | $1.31M | 197.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1204 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.304 | 1163 | 0.0000 |
| SOL price moves with DeFi TVL | +0.280 | 1204 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1131 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1131 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1172 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.190 | 1153 | 0.0000 |
| Total TPS moves with Program failure rate | +0.189 | 1153 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1172 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1131 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1131 | 0.0000 |
| DEX volume moves with REV | +0.129 | 1204 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 62.09 USD | Jupiter (on-chain DEX): 62.07 USD | +0.03% | agree |
| Circulating supply | getSupply (RPC): 593.87M SOL | CoinGecko: 593.87M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-09
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20

**Recently merged SIMDs:**

- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30

**Latest Agave release:** [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08)

**Latest Firedancer release:** [v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) (2026-12-08)

## Ecosystem news

- **[Solana on track to ‘smash’ its post-quantum security deadlines, Anza CEO says](https://www.theblock.co/news/ecosystems/2026-12-08-solana-track-smash-post-quantum-security-deadlines-anza-ceo-says-451564)** - The Block, 2026-12-08
- **[Solana-based prediction markets platform Proto raises $5 million to offer up to 10x leverage](https://www.theblock.co/news/deals/2026-12-08-solana-prediction-markets-platform-proto-10x-leverage-funding-451576)** - The Block, 2026-12-08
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
