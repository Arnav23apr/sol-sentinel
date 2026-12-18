# Solana Ecosystem Report

*Generated 2026-12-18 20:19 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.8K |
| TPS (non-vote) | 1.8K |
| Slot time | 216.6 ms |
| Slot | 483M |
| Block height | 461M |
| Epoch | 1118 (36.63% complete, ~16.5h remaining) |
| Lifetime transactions | 571.8B |
| Circulating supply | 595.7M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 349.2K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent validators | 45 |
| Delinquent stake | 0.01% |
| Total active stake | 413.0M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.55% / 25.15% / 35.83% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.83% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.5M | 4.01% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.95% | 0% |
| 3 | `3N7s…iD5g` | 11.0M | 2.67% | 0% |
| 4 | `51JB…UNAm` | 10.3M | 2.50% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.23% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.96% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.58% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.55 (-0.67% 24h) |
| Market cap | $34.28B (rank #7) |
| 24h volume | $2.84B |
| ATH | $293.31 (-80.38% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.96B |
| Stablecoin supply | $12.50B |
| DEX volume (24h) | $1.07B (-7.21% 1d) |
| App fees (24h, all protocols) | $6.13M |
| Chain fees (24h) | $321.06K |
| Jito MEV tips (24h) | $82.39K |
| **REV - Real Economic Value (24h)** | **$403.45K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.09B | -4.03% |
| USDT | $1.96B | -6.00% |
| USDGO | $1.21B | +14.57% |
| PYUSD | $655.84M | -3.69% |
| SOFID | $609.93M | -0.17% |
| USD1 | $483.06M | -11.36% |
| USDG | $307.47M | -6.26% |
| USDe | $267.90M | -0.11% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $144.22M |
| Raydium AMM | $135.45M |
| BisonFi | $121.03M |
| Meteora DLMM | $112.10M |
| PumpSwap | $111.13M |
| pump.fun | $84.39M |
| Scorch | $48.57M |
| Deriverse | $41.92M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.25M |
| pump.fun | $1.08M |
| Collector Crypt | $354.79K |
| Axiom | $305.27K |
| Meteora DLMM | $253.20K |
| Jupiter Perpetual Exchange | $232.20K |
| Raydium AMM | $152.62K |
| Sanctum Validator LSTs | $117.35K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $36.20M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.38M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 67,036 | 39.30% | 0.9 s |
| Pump.fun | 20,690 | 60.70% | 2.8 s |
| Orca Whirlpools | 7,625 | 31.60% | 7.8 s |
| Jupiter v6 | 5,877 | 80.60% | 10 s |
| Raydium AMM v4 | 751 | 20.80% | 79.5 s |

Median failure rate across the sampled programs: **39.30%** (range 20.80% to 80.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **967.04 SOL**.

## Exchange and large-holder balances

9.27M SOL ($533.24M) across 6 publicly-attributed accounts. Net **255 SOL (0.00%) moved off exchanges** over the last 20.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $517.95M | 0.2/h | 13 |
| Kraken | 116.62K | $6.71M | 133.9/h | 0 |
| Coinbase (2) | 42.14K | $2.43M | 277.3/h | 0 |
| Bybit | 40.57K | $2.34M | 73.9/h | 0 |
| Bitget | 34.13K | $1.96M | 155.8/h | 0 |
| Coinbase | 32.15K | $1.85M | 357.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1224 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.314 | 1183 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.288 | 1224 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.242 | 1151 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.238 | 1151 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1192 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.200 | 1173 | 0.0000 |
| Total TPS moves with Program failure rate | +0.199 | 1173 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1192 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.141 | 1151 | 0.0000 |
| DEX volume moves with REV | +0.136 | 1224 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1151 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.55 USD | Jupiter (on-chain DEX): 57.49 USD | +0.10% | agree |
| Circulating supply | getSupply (RPC): 595.70M SOL | CoinGecko: 595.70M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-18
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-18
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-18
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12

**Recently merged SIMDs:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02

**Latest Agave release:** [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[Ethereum earns top score in S&P Global blockchain risk report, Base ranks last](https://www.theblock.co/news/ecosystems/2026-12-17-ethereum-earns-top-score-sp-global-blockchain-risk-report-base-ranks-last-455943)** - The Block, 2026-12-17
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
