# Solana Ecosystem Report

*Generated 2026-12-16 22:49 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.8K |
| TPS (non-vote) | 1.8K |
| Slot time | 215.8 ms |
| Slot | 482M |
| Block height | 460M |
| Epoch | 1116 (61.22% complete, ~10.0h remaining) |
| Lifetime transactions | 571.5B |
| Circulating supply | 595.6M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 462.3K µlam/CU) |
| Node version (RPC) | 4.5.0 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 46 |
| Delinquent stake | 0.04% |
| Total active stake | 415.7M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.46% / 24.96% / 35.60% |
| Commission (stake-weighted, delegatable validators) | 3.86% |
| Stake on private (100% commission) validators | 23.72% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.5M | 3.97% | 7% |
| 2 | `he1i…uBtk` | 16.4M | 3.94% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.66% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.49% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.40% | 0% |
| 6 | `26pV…3dJx` | 9.1M | 2.20% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.94% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.66% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $54.40 (-2.32% 24h) |
| Market cap | $32.40B (rank #7) |
| 24h volume | $2.16B |
| ATH | $293.31 (-81.45% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.82B |
| Stablecoin supply | $14.11B |
| DEX volume (24h) | $1.07B (+9.96% 1d) |
| App fees (24h, all protocols) | $5.86M |
| Chain fees (24h) | $296.66K |
| Jito MEV tips (24h) | $87.95K |
| **REV - Real Economic Value (24h)** | **$384.61K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.10B | -9.25% |
| USDT | $3.83B | +87.77% |
| USDGO | $1.21B | +25.37% |
| PYUSD | $667.98M | -2.66% |
| SOFID | $604.71M | -1.15% |
| USD1 | $506.09M | -10.12% |
| USDG | $328.58M | -8.30% |
| OUSD | $205.71M | -3.83% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $169.33M |
| Raydium AMM | $161.16M |
| BisonFi | $118.28M |
| Meteora DLMM | $112.31M |
| PumpSwap | $88.48M |
| pump.fun | $81.31M |
| Scorch | $60.10M |
| Deriverse | $52.21M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.31M |
| pump.fun | $1.03M |
| Axiom | $284.47K |
| Meteora DLMM | $273.01K |
| Jupiter Perpetual Exchange | $196.16K |
| Raydium AMM | $192.02K |
| Orca DEX | $137.82K |
| Collector Crypt | $120.01K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $45.43M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $283.31M |

## Program activity and chain health

Chain tip lag: **+0.9 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 64,365 | 46.40% | 0.9 s |
| Pump.fun | 39,640 | 75.30% | 1.5 s |
| Orca Whirlpools | 10,153 | 45.70% | 5.8 s |
| Jupiter v6 | 5,416 | 65.50% | 10.8 s |
| Raydium AMM v4 | 1,314 | 36.20% | 45.5 s |

Median failure rate across the sampled programs: **46.40%** (range 36.20% to 75.30%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **591.21 SOL**.

## Exchange and large-holder balances

9.18M SOL ($499.29M) across 6 publicly-attributed accounts. Net **6K SOL (0.06%) moved off exchanges** over the last 18.4 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $489.60M | 0.2/h | 14 |
| Kraken | 42.35K | $2.30M | 284.1/h | 0 |
| Bybit | 39.40K | $2.14M | 27.8/h | 0 |
| Bitget | 36.43K | $1.98M | 150/h | 0 |
| Coinbase | 30.04K | $1.63M | 397.4/h | 0 |
| Coinbase (2) | 29.97K | $1.63M | 397.8/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1216 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.313 | 1175 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.284 | 1216 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.245 | 1143 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.241 | 1143 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1184 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.195 | 1165 | 0.0000 |
| Total TPS moves with Program failure rate | +0.194 | 1165 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1184 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1143 | 0.0000 |
| DEX volume moves with REV | +0.140 | 1216 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1143 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 54.40 USD | Jupiter (on-chain DEX): 54.38 USD | +0.04% | agree |
| Circulating supply | getSupply (RPC): 595.60M SOL | CoinGecko: 595.60M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-15
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-15
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-15
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

**Recently merged SIMDs:**

- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01

**Latest Agave release:** [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08)

**Latest Firedancer release:** [v26.12.0](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.0) (2026-12-15)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
