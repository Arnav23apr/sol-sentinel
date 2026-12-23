# Solana Ecosystem Report

*Generated 2026-12-23 00:52 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.7K |
| TPS (non-vote) | 1.7K |
| Slot time | 215.4 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1122 (23.52% complete, ~19.8h remaining) |
| Lifetime transactions | 572.4B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 994.2K µlam/CU) |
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
| SOL price | $59.56 (+2.81% 24h) |
| Market cap | $35.52B (rank #7) |
| 24h volume | $3.27B |
| ATH | $293.31 (-79.70% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.11B |
| Stablecoin supply | $12.52B |
| DEX volume (24h) | $1.21B (+26.10% 1d) |
| App fees (24h, all protocols) | $5.79M |
| Chain fees (24h) | $297.58K |
| Jito MEV tips (24h) | $93.94K |
| **REV - Real Economic Value (24h)** | **$391.52K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.07B | -2.16% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.23B | +7.25% |
| PYUSD | $688.87M | +1.99% |
| SOFID | $613.75M | +0.27% |
| USD1 | $483.62M | -8.25% |
| USDG | $299.16M | -11.70% |
| USDe | $268.58M | +0.29% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $214.85M |
| Raydium AMM | $159.23M |
| Deriverse | $135.87M |
| PumpSwap | $109.62M |
| BisonFi | $102.19M |
| Meteora DLMM | $89.33M |
| Manifest Trade | $87.98M |
| pump.fun | $73.43M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.14M |
| pump.fun | $957.10K |
| Meteora DLMM | $258.40K |
| Axiom | $241.05K |
| Raydium AMM | $191.07K |
| Orca DEX | $187.63K |
| Jupiter Perpetual Exchange | $165.40K |
| Collector Crypt | $151.74K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $29.88M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $288.53M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 63,788 | 55.10% | 0.9 s |
| Jupiter v6 | 11,019 | 77.40% | 5.4 s |
| Pump.fun | 7,980 | 47.20% | 7.3 s |
| Orca Whirlpools | 6,586 | 68.30% | 9 s |
| Raydium AMM v4 | 844 | 12.60% | 70.9 s |

Median failure rate across the sampled programs: **55.10%** (range 12.60% to 77.40%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **2.11K SOL**.

## Exchange and large-holder balances

9.20M SOL ($547.84M) across 6 publicly-attributed accounts. Net **75K SOL (0.81%) moved off exchanges** over the last 17.7 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $536.04M | 0.2/h | 7 |
| Kraken | 91.63K | $5.46M | 79.1/h | 0 |
| Bybit | 40.80K | $2.43M | 111.2/h | 0 |
| Bitget | 23.80K | $1.42M | 122.5/h | 0 |
| Coinbase | 21.78K | $1.30M | 279.7/h | 0 |
| Coinbase (2) | 20.11K | $1.20M | 663/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1244 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.309 | 1203 | 0.0000 |
| SOL price moves with DeFi TVL | +0.291 | 1244 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1171 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1171 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.208 | 1212 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.206 | 1193 | 0.0000 |
| Total TPS moves with Program failure rate | +0.205 | 1193 | 0.0000 |
| Total TPS moves with Slot time | +0.181 | 1212 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1171 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1244 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1171 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.56 USD | Jupiter (on-chain DEX): 59.31 USD | +0.42% | agree |
| Circulating supply | getSupply (RPC): 596.47M SOL | CoinGecko: 596.47M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-23
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-22
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-23
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-21
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18

**Latest Agave release:** [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) (2026-12-22)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
