# Solana Ecosystem Report

*Generated 2026-12-22 20:54 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.5K |
| TPS (non-vote) | 2.5K |
| Slot time | 217 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1122 (8.33% complete, ~23.9h remaining) |
| Lifetime transactions | 572.4B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 4.2M µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 641 |
| Delinquent validators | 49 |
| Delinquent stake | 0.03% |
| Total active stake | 416.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.48% / 25.03% / 35.99% |
| Commission (stake-weighted, delegatable validators) | 3.88% |
| Stake on private (100% commission) validators | 23.63% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.02% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.66% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.3M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.57% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.61 (+4.66% 24h) |
| Market cap | $35.55B (rank #7) |
| 24h volume | $2.46B |
| ATH | $293.31 (-79.68% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.97B |
| Stablecoin supply | $12.52B |
| DEX volume (24h) | $956.14M (+11.12% 1d) |
| App fees (24h, all protocols) | $5.64M |
| Chain fees (24h) | $297.58K |
| Jito MEV tips (24h) | $82.14K |
| **REV - Real Economic Value (24h)** | **$379.72K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.08B | -1.94% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.23B | +7.25% |
| PYUSD | $675.06M | -0.09% |
| SOFID | $613.30M | +0.19% |
| USD1 | $483.51M | -8.25% |
| USDG | $299.10M | -11.72% |
| USDe | $268.56M | +0.28% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Raydium AMM | $147.59M |
| Orca DEX | $137.43M |
| Deriverse | $111.86M |
| PumpSwap | $109.62M |
| BisonFi | $102.19M |
| Meteora DLMM | $89.33M |
| Manifest Trade | $76.24M |
| pump.fun | $73.43M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.14M |
| pump.fun | $957.10K |
| Meteora DLMM | $258.40K |
| Axiom | $241.05K |
| Jupiter Perpetual Exchange | $165.40K |
| Collector Crypt | $153.62K |
| Raydium AMM | $136.94K |
| Sanctum Validator LSTs | $128.47K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $26.96M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $286.84M |

## Program activity and chain health

Chain tip lag: **+0.8 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 102,166 (approx.) | 52.60% | 0.4 s |
| Pump.fun | 58,272 | 76.30% | 0.9 s |
| Orca Whirlpools | 22,995 | 46.20% | 2.6 s |
| Jupiter v6 | 12,354 | 78.90% | 4.8 s |
| Raydium AMM v4 | 1,435 | 27.70% | 35.2 s |

Median failure rate across the sampled programs: **52.60%** (range 27.70% to 78.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.17K SOL**.

## Exchange and large-holder balances

9.21M SOL ($549.26M) across 6 publicly-attributed accounts. Net **9K SOL (0.09%) moved off exchanges** over the last 20.1 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $536.49M | 0.2/h | 7 |
| Kraken | 96.03K | $5.72M | 115.7/h | 0 |
| Bybit | 40.80K | $2.43M | 221.9/h | 0 |
| Coinbase (2) | 30.92K | $1.84M | 318.6/h | 0 |
| Bitget | 23.54K | $1.40M | 180.4/h | 1 |
| Coinbase | 22.97K | $1.37M | 325.8/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1243 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.307 | 1202 | 0.0000 |
| SOL price moves with DeFi TVL | +0.292 | 1243 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1170 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.237 | 1170 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.207 | 1211 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.206 | 1192 | 0.0000 |
| Total TPS moves with Program failure rate | +0.205 | 1192 | 0.0000 |
| Total TPS moves with Slot time | +0.180 | 1211 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1170 | 0.0000 |
| DEX volume moves with REV | +0.136 | 1243 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1170 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.61 USD | Jupiter (on-chain DEX): 59.68 USD | -0.12% | agree |
| Circulating supply | getSupply (RPC): 596.47M SOL | CoinGecko: 596.47M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-22
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-22
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-22
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-21
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18
- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11

**Latest Agave release:** [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) (2026-12-22)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
