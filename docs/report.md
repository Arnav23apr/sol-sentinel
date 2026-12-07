# Solana Ecosystem Report

*Generated 2026-12-07 15:53 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.3K |
| TPS (non-vote) | 2.3K |
| Slot time | 211.3 ms |
| Slot | 479M |
| Block height | 457M |
| Epoch | 1107 (97.36% complete, ~0.7h remaining) |
| Lifetime transactions | 570.2B |
| Circulating supply | 593.8M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 2.7M µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent validators | 35 |
| Delinquent stake | 0.05% |
| Total active stake | 415.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.38% / 24.79% / 35.96% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.68% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 2 | `CcaH…oTN1` | 16.1M | 3.88% | 7% |
| 3 | `3N7s…iD5g` | 11.3M | 2.72% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.44% | 0% |
| 5 | `51JB…UNAm` | 10.0M | 2.41% | 10% |
| 6 | `26pV…3dJx` | 9.0M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.8M | 2.13% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.54% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $61.39 (-0.33% 24h) |
| Market cap | $36.46B (rank #7) |
| 24h volume | $3.93B |
| ATH | $293.31 (-79.07% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.17B |
| Stablecoin supply | $12.49B |
| DEX volume (24h) | $1.20B (-46.12% 1d) |
| App fees (24h, all protocols) | $5.81M |
| Chain fees (24h) | $281.89K |
| Jito MEV tips (24h) | $85.92K |
| **REV - Real Economic Value (24h)** | **$367.82K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.59B | +2.76% |
| USDT | $1.84B | -17.45% |
| USDGO | $963.92M | +3.43% |
| PYUSD | $740.81M | +0.86% |
| USD1 | $565.19M | -23.55% |
| USDG | $339.83M | -11.49% |
| SOFID | $304.10M | +6.68% |
| USDe | $268.36M | +9.79% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $221.32M |
| BisonFi | $171.58M |
| Raydium AMM | $157.08M |
| Meteora DLMM | $122.75M |
| PumpSwap | $117.30M |
| pump.fun | $70.86M |
| Scorch | $67.10M |
| Deriverse | $50.15M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.05M |
| pump.fun | $907.23K |
| Jupiter Perpetual Exchange | $292.96K |
| Collector Crypt | $276.01K |
| Axiom | $256.69K |
| Raydium AMM | $223.35K |
| Meteora DLMM | $210.07K |
| Orca DEX | $166.45K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 467 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $241.57M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 75,248 | 43.80% | 0.6 s |
| Pump.fun | 27,260 | 76.60% | 2.1 s |
| Orca Whirlpools | 7,582 | 20.30% | 7.8 s |
| Jupiter v6 | 3,282 | 52.50% | 18.2 s |
| Raydium AMM v4 | 817 | 18.60% | 73.1 s |

Median failure rate across the sampled programs: **43.80%** (range 18.60% to 76.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **144.74 SOL**.

## Exchange and large-holder balances

9.15M SOL ($561.53M) across 5 publicly-attributed accounts. Net **345K SOL (3.64%) moved off exchanges** over the last 23.2 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $552.51M | 0.4/h | 14 |
| Bitget | 53.85K | $3.31M | 468.1/h | 0 |
| Coinbase (2) | 43.30K | $2.66M | 227.7/h | 0 |
| Kraken | 29.61K | $1.82M | 212.4/h | 0 |
| Coinbase | 20.10K | $1.23M | 444.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1200 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.297 | 1159 | 0.0000 |
| SOL price moves with DeFi TVL | +0.277 | 1200 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1127 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1127 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.216 | 1168 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1168 | 0.0000 |
| Total TPS moves with Program failure rate | +0.187 | 1149 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.187 | 1149 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1127 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1127 | 0.0000 |
| DEX volume moves with REV | +0.125 | 1200 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 61.39 USD | Jupiter (on-chain DEX): 61.51 USD | -0.20% | agree |
| Circulating supply | getSupply (RPC): 593.76M SOL | CoinGecko: 593.76M SOL | -0.00% | agree |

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

- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
