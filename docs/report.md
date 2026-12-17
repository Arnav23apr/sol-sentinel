# Solana Ecosystem Report

*Generated 2026-12-17 02:55 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 214.7 ms |
| Slot | 482M |
| Block height | 460M |
| Epoch | 1116 (77.10% complete, ~5.9h remaining) |
| Lifetime transactions | 571.6B |
| Circulating supply | 595.6M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 750.7K µlam/CU) |
| Node version (RPC) | 4.5.0 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 45 |
| Delinquent stake | 0.03% |
| Total active stake | 415.8M SOL |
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
| SOL price | $55.14 (-0.80% 24h) |
| Market cap | $32.84B (rank #7) |
| 24h volume | $2.11B |
| ATH | $293.31 (-81.20% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.84B |
| Stablecoin supply | $12.71B |
| DEX volume (24h) | $1.08B (+0.98% 1d) |
| App fees (24h, all protocols) | $5.97M |
| Chain fees (24h) | $296.66K |
| Jito MEV tips (24h) | $81.30K |
| **REV - Real Economic Value (24h)** | **$377.96K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.13B | -11.06% |
| USDT | $2.08B | +0.24% |
| USDGO | $1.21B | +24.98% |
| PYUSD | $678.76M | -2.37% |
| SOFID | $605.40M | -0.48% |
| USD1 | $506.15M | -9.09% |
| USDG | $328.57M | -9.85% |
| USDe | $268.06M | +0.05% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $167.15M |
| Raydium AMM | $160.21M |
| BisonFi | $118.28M |
| Meteora DLMM | $112.31M |
| PumpSwap | $88.48M |
| pump.fun | $81.31M |
| Scorch | $60.10M |
| Deriverse | $52.49M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.31M |
| pump.fun | $1.03M |
| Axiom | $284.47K |
| Meteora DLMM | $273.01K |
| Jupiter Perpetual Exchange | $196.16K |
| Raydium AMM | $188.74K |
| Orca DEX | $138.54K |
| Sanctum Validator LSTs | $116.28K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $42.41M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $283.36M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 70,610 | 41.80% | 0.6 s |
| Pump.fun | 25,654 | 78.90% | 2.1 s |
| Orca Whirlpools | 12,665 | 42.90% | 4.7 s |
| Jupiter v6 | 2,114 | 55.70% | 28.1 s |
| Raydium AMM v4 | 1,789 | 38.90% | 33.3 s |

Median failure rate across the sampled programs: **42.90%** (range 38.90% to 78.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **613.76 SOL**.

## Exchange and large-holder balances

9.19M SOL ($506.72M) across 6 publicly-attributed accounts. Net **6K SOL (0.06%) moved onto exchanges** over the last 22.5 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $496.26M | 0.2/h | 14 |
| Bitget | 46.38K | $2.56M | 112.1/h | 0 |
| Kraken | 42.15K | $2.32M | 181.8/h | 0 |
| Bybit | 39.40K | $2.17M | 54.8/h | 0 |
| Coinbase | 31.17K | $1.72M | 280.2/h | 0 |
| Coinbase (2) | 30.60K | $1.69M | 286.2/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1217 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DEX volume moves with App fees | +0.314 | 1176 | 0.0000 |
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| SOL price moves with DeFi TVL | +0.285 | 1217 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.245 | 1144 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.241 | 1144 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1185 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.195 | 1166 | 0.0000 |
| Total TPS moves with Program failure rate | +0.194 | 1166 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1185 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1144 | 0.0000 |
| DEX volume moves with REV | +0.138 | 1217 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1144 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 55.14 USD | Jupiter (on-chain DEX): 55.15 USD | -0.02% | agree |
| Circulating supply | getSupply (RPC): 595.60M SOL | CoinGecko: 595.60M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-16
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-16
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-16
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-16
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

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
