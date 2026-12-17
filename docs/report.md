# Solana Ecosystem Report

*Generated 2026-12-17 15:55 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **Median program failure rate** (warning): Median program failure rate is 4.3 robust standard deviations above its 7-day baseline: a 121.8% move to 72.30 % from a typical 32.60.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.7K |
| TPS (non-vote) | 2.7K |
| Slot time | 214.7 ms |
| Slot | 483M |
| Block height | 461M |
| Epoch | 1117 (27.64% complete, ~18.6h remaining) |
| Lifetime transactions | 571.6B |
| Circulating supply | 595.7M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 1.4M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 45 |
| Delinquent stake | 0.01% |
| Total active stake | 413.1M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.57% / 25.14% / 35.82% |
| Commission (stake-weighted, delegatable validators) | 3.88% |
| Stake on private (100% commission) validators | 23.80% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.5M | 4.00% | 7% |
| 2 | `he1i…uBtk` | 16.4M | 3.96% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.68% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.57% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.15 (+6.52% 24h) |
| Market cap | $34.03B (rank #7) |
| 24h volume | $2.29B |
| ATH | $293.31 (-80.51% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.01B |
| Stablecoin supply | $12.76B |
| DEX volume (24h) | $1.14B (+6.26% 1d) |
| App fees (24h, all protocols) | $6.02M |
| Chain fees (24h) | $301.34K |
| Jito MEV tips (24h) | $78.05K |
| **REV - Real Economic Value (24h)** | **$379.39K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.19B | -10.04% |
| USDT | $2.09B | +0.24% |
| USDGO | $1.21B | +24.98% |
| PYUSD | $667.22M | -3.99% |
| SOFID | $605.16M | -0.48% |
| USD1 | $498.87M | -10.46% |
| USDG | $327.47M | -10.15% |
| USDe | $268.18M | +0.10% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $169.23M |
| BisonFi | $130.05M |
| PumpSwap | $127.50M |
| Raydium AMM | $127.25M |
| Meteora DLMM | $110.31M |
| pump.fun | $82.88M |
| Scorch | $53.69M |
| Deriverse | $48.81M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.29M |
| pump.fun | $988.46K |
| Meteora DLMM | $372.04K |
| Axiom | $291.70K |
| Collector Crypt | $228.94K |
| Jupiter Perpetual Exchange | $209.69K |
| Raydium AMM | $166.22K |
| Orca DEX | $124.62K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $44.06M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $283.10M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 134,979 (approx.) | 44.60% | 0.4 s |
| Pump.fun | 33,151 | 72.30% | 1.7 s |
| Jupiter v6 | 14,694 | 86.70% | 4.1 s |
| Orca Whirlpools | 9,608 | 82.90% | 6.2 s |
| Raydium AMM v4 | 1,419 | 21.20% | 42.1 s |

Median failure rate across the sampled programs: **72.30%** (range 21.20% to 86.70%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **892.60 SOL**.

## Exchange and large-holder balances

9.27M SOL ($529.73M) across 6 publicly-attributed accounts. Net **91K SOL (0.99%) moved onto exchanges** over the last 17.1 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $514.35M | 0.2/h | 14 |
| Kraken | 120.36K | $6.88M | 298.8/h | 0 |
| Bitget | 50.67K | $2.90M | 160.6/h | 0 |
| Bybit | 39.40K | $2.25M | 108.2/h | 0 |
| Coinbase (2) | 29.90K | $1.71M | 281.5/h | 0 |
| Coinbase | 28.78K | $1.64M | 236.5/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1219 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.313 | 1178 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.288 | 1219 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.243 | 1146 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.239 | 1146 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.215 | 1187 | 0.0000 |
| Total TPS moves with Program failure rate | +0.197 | 1168 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.197 | 1168 | 0.0000 |
| Total TPS moves with Slot time | +0.187 | 1187 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.142 | 1146 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1219 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.133 | 1146 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.15 USD | Jupiter (on-chain DEX): 57.01 USD | +0.25% | agree |
| Circulating supply | getSupply (RPC): 595.65M SOL | CoinGecko: 595.65M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-17
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-16
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-17
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-17
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12

**Recently merged SIMDs:**

- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01

**Latest Agave release:** [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[Solana’s Anatoly Yakovenko says Q1 target for post-quantum finality ‘pretty easy’](https://www.theblock.co/news/defi/2026-12-17-solana-anatoly-yakovenko-q1-post-quantum-finality-pretty-easy-455887)** - The Block, 2026-12-17
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
