# Solana Ecosystem Report

*Generated 2026-12-18 15:58 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.8K |
| TPS (non-vote) | 1.8K |
| Slot time | 215.8 ms |
| Slot | 483M |
| Block height | 461M |
| Epoch | 1118 (19.95% complete, ~20.7h remaining) |
| Lifetime transactions | 571.8B |
| Circulating supply | 595.7M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 5.30% of slots needed a priority fee (max 3.3M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 640 |
| Delinquent validators | 44 |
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
| SOL price | $56.03 (-1.83% 24h) |
| Market cap | $33.38B (rank #7) |
| 24h volume | $2.48B |
| ATH | $293.31 (-80.90% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.89B |
| Stablecoin supply | $12.89B |
| DEX volume (24h) | $1.07B (-7.21% 1d) |
| App fees (24h, all protocols) | $6.13M |
| Chain fees (24h) | $321.06K |
| Jito MEV tips (24h) | $85.78K |
| **REV - Real Economic Value (24h)** | **$406.84K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.35B | -0.00% |
| USDT | $2.09B | +0.24% |
| USDGO | $1.21B | +14.57% |
| PYUSD | $653.54M | -4.00% |
| SOFID | $608.10M | -0.50% |
| USD1 | $493.37M | -9.44% |
| USDG | $307.54M | -6.22% |
| USDe | $268.02M | -0.06% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $139.55M |
| Raydium AMM | $136.10M |
| BisonFi | $121.03M |
| Meteora DLMM | $112.10M |
| PumpSwap | $111.13M |
| pump.fun | $84.39M |
| Scorch | $48.57M |
| Deriverse | $45.09M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.25M |
| pump.fun | $1.08M |
| Collector Crypt | $354.79K |
| Axiom | $305.27K |
| Meteora DLMM | $253.20K |
| Jupiter Perpetual Exchange | $232.20K |
| Raydium AMM | $146.84K |
| Sanctum Validator LSTs | $117.35K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $39.14M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $285.09M |

## Program activity and chain health

Chain tip lag: **+0.6 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 54,981 | 28.40% | 0.9 s |
| Pump.fun | 16,273 | 54.10% | 3.7 s |
| Jupiter v6 | 6,653 | 67.70% | 8.8 s |
| Orca Whirlpools | 5,629 | 38.10% | 10.6 s |
| Raydium AMM v4 | 2,436 | 45.80% | 24.6 s |

Median failure rate across the sampled programs: **45.80%** (range 28.40% to 67.70%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.09K SOL**.

## Exchange and large-holder balances

9.30M SOL ($521.01M) across 6 publicly-attributed accounts. Net **33K SOL (0.35%) moved onto exchanges** over the last 16.3 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $504.27M | 0.2/h | 14 |
| Kraken | 118.18K | $6.62M | 168.5/h | 0 |
| Coinbase (2) | 62.32K | $3.49M | 300/h | 0 |
| Bybit | 58.99K | $3.31M | 347.5/h | 0 |
| Bitget | 32.05K | $1.80M | 190.6/h | 0 |
| Coinbase | 27.16K | $1.52M | 315.5/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1223 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.313 | 1182 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.286 | 1223 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.242 | 1150 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.238 | 1150 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.211 | 1191 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.200 | 1172 | 0.0000 |
| Total TPS moves with Program failure rate | +0.199 | 1172 | 0.0000 |
| Total TPS moves with Slot time | +0.183 | 1191 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.142 | 1150 | 0.0000 |
| DEX volume moves with REV | +0.137 | 1223 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1150 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 56.03 USD | Jupiter (on-chain DEX): 56.21 USD | -0.32% | agree |
| Circulating supply | getSupply (RPC): 595.71M SOL | CoinGecko: 595.71M SOL | -0.00% | agree |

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
