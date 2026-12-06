# Solana Ecosystem Report

*Generated 2026-12-06 00:20 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 213.2 ms |
| Slot | 478M |
| Block height | 456M |
| Epoch | 1106 (42.82% complete, ~14.6h remaining) |
| Lifetime transactions | 569.9B |
| Circulating supply | 593.1M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 4.00% of slots needed a priority fee (max 734.1K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 38 |
| Delinquent stake | 0.11% |
| Total active stake | 415.6M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.38% / 24.79% / 35.98% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.67% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.93% | 0% |
| 2 | `CcaH…oTN1` | 16.1M | 3.88% | 7% |
| 3 | `3N7s…iD5g` | 11.3M | 2.72% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.44% | 0% |
| 5 | `51JB…UNAm` | 10.0M | 2.41% | 10% |
| 6 | `26pV…3dJx` | 9.0M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.13% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.53% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $56.94 (+0.33% 24h) |
| Market cap | $33.77B (rank #7) |
| 24h volume | $7.00B |
| ATH | $293.31 (-80.59% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.00B |
| Stablecoin supply | $11.95B |
| DEX volume (24h) | $2.36B (-6.95% 1d) |
| App fees (24h, all protocols) | $8.63M |
| Chain fees (24h) | $387.22K |
| Jito MEV tips (24h) | $216.36K |
| **REV - Real Economic Value (24h)** | **$603.59K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.08B | -9.61% |
| USDT | $1.80B | -21.35% |
| USDGO | $956.42M | +2.58% |
| PYUSD | $727.03M | -1.32% |
| USD1 | $570.14M | -34.29% |
| USDG | $362.74M | -5.71% |
| SOFID | $310.61M | +9.83% |
| USDe | $268.80M | +11.75% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $569.08M |
| BisonFi | $289.16M |
| Meteora DLMM | $258.09M |
| Raydium AMM | $215.18M |
| Scorch | $204.91M |
| PumpSwap | $182.15M |
| Manifest Trade | $125.65M |
| Deriverse | $112.19M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| Jupiter Perpetual Exchange | $1.92M |
| PumpSwap | $1.16M |
| pump.fun | $929.96K |
| Meteora DLMM | $446.98K |
| Orca DEX | $441.34K |
| Sanctum Validator LSTs | $310.27K |
| Axiom | $257.85K |
| Raydium AMM | $250.86K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 484 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $239.44M |

## Program activity and chain health

Chain tip lag: **+1.2 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 31,062 | 16.10% | 1.7 s |
| Pump.fun | 25,807 | 31.00% | 2.1 s |
| Jupiter v6 | 4,364 | 69.60% | 13.4 s |
| Orca Whirlpools | 4,234 | 61.70% | 13.9 s |
| Raydium AMM v4 | 1,204 | 29.80% | 49.7 s |

Median failure rate across the sampled programs: **31.00%** (range 16.10% to 69.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.36K SOL**.

## Exchange and large-holder balances

9.43M SOL ($536.71M) across 6 publicly-attributed accounts. Net **154K SOL (1.61%) moved off exchanges** over the last 22.9 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $529.54M | 0.4/h | 15 |
| Kraken | 40.03K | $2.28M | 176/h | 0 |
| Bybit | 32.28K | $1.84M | 23.4/h | 0 |
| Coinbase (2) | 21.25K | $1.21M | 213.1/h | 0 |
| Coinbase | 16.62K | $946.41K | 266.9/h | 0 |
| Bitget | 15.75K | $896.72K | 102.1/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1195 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.289 | 1154 | 0.0000 |
| SOL price moves with DeFi TVL | +0.279 | 1195 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1122 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1122 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.219 | 1163 | 0.0000 |
| Total TPS moves with Slot time | +0.190 | 1163 | 0.0000 |
| Total TPS moves with Program failure rate | +0.189 | 1144 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.189 | 1144 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.145 | 1122 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1122 | 0.0000 |
| DEX volume moves with REV | +0.120 | 1195 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 56.94 USD | Jupiter (on-chain DEX): 56.95 USD | -0.02% | agree |
| Circulating supply | getSupply (RPC): 593.06M SOL | CoinGecko: 593.06M SOL | -0.00% | agree |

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
