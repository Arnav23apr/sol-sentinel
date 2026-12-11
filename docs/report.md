# Solana Ecosystem Report

*Generated 2026-12-11 10:58 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.3K |
| TPS (non-vote) | 1.3K |
| Slot time | 215.1 ms |
| Slot | 480M |
| Block height | 458M |
| Epoch | 1111 (52.12% complete, ~12.4h remaining) |
| Lifetime transactions | 570.7B |
| Circulating supply | 594.2M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 3.1M µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 42 |
| Delinquent stake | 0.02% |
| Total active stake | 412.1M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.58% / 25.11% / 35.80% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.89% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.96% | 0% |
| 2 | `CcaH…oTN1` | 16.3M | 3.96% | 7% |
| 3 | `3N7s…iD5g` | 11.4M | 2.77% | 0% |
| 4 | `51JB…UNAm` | 10.2M | 2.47% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.42% | 0% |
| 6 | `26pV…3dJx` | 9.0M | 2.18% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.17% | 5% |
| 8 | `9QU2…29mF` | 8.0M | 1.94% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.68% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.57% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.41 (-3.88% 24h) |
| Market cap | $34.11B (rank #7) |
| 24h volume | $2.48B |
| ATH | $293.31 (-80.43% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.02B |
| Stablecoin supply | $12.87B |
| DEX volume (24h) | $1.17B (-11.41% 1d) |
| App fees (24h, all protocols) | $5.89M |
| Chain fees (24h) | $311.63K |
| Jito MEV tips (24h) | $107.07K |
| **REV - Real Economic Value (24h)** | **$418.70K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.31B | +9.32% |
| USDT | $2.11B | +5.77% |
| USDGO | $1.13B | +17.46% |
| PYUSD | $670.07M | -6.14% |
| SOFID | $611.19M | +101.68% |
| USD1 | $544.94M | -12.74% |
| USDG | $321.55M | -9.01% |
| USDe | $268.13M | -0.24% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $186.49M |
| Meteora DLMM | $154.71M |
| BisonFi | $135.29M |
| PumpSwap | $125.18M |
| Raydium AMM | $121.44M |
| pump.fun | $81.28M |
| Scorch | $49.51M |
| Deriverse | $36.40M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| pump.fun | $1.17M |
| PumpSwap | $1.16M |
| Axiom | $285.06K |
| Meteora DLMM | $235.67K |
| Jupiter Perpetual Exchange | $179.35K |
| Raydium AMM | $164.68K |
| Collector Crypt | $157.70K |
| Lunar Lander | $133.11K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $49.85M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $248.34M |

## Program activity and chain health

Chain tip lag: **+1.2 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 32,357 | 27.60% | 1.7 s |
| Pump.fun | 4,951 | 35.60% | 12 s |
| Orca Whirlpools | 1,568 | 20.80% | 37.6 s |
| Jupiter v6 | 1,097 | 33.20% | 54.6 s |
| Raydium AMM v4 | 805 | 22.80% | 74.4 s |

Median failure rate across the sampled programs: **27.60%** (range 20.80% to 35.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.21K SOL**.

## Exchange and large-holder balances

9.34M SOL ($536.29M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $516.69M | 0.3/h | 14 |
| Coinbase (2) | 161.68K | $9.28M | 172.2/h | 0 |
| Bitget | 52.15K | $2.99M | 176.5/h | 0 |
| Coinbase | 48.14K | $2.76M | 198.3/h | 0 |
| Bybit | 43.79K | $2.51M | 217.9/h | 0 |
| Kraken | 35.70K | $2.05M | 299.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1207 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.309 | 1166 | 0.0000 |
| SOL price moves with DeFi TVL | +0.280 | 1207 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1134 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1134 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.214 | 1175 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.190 | 1156 | 0.0000 |
| Total TPS moves with Program failure rate | +0.189 | 1156 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1175 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1134 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1134 | 0.0000 |
| DEX volume moves with REV | +0.133 | 1207 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.41 USD | Jupiter (on-chain DEX): 57.32 USD | +0.16% | agree |
| Circulating supply | getSupply (RPC): 594.18M SOL | CoinGecko: 594.18M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-11
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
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

- **[Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense Squad](https://decrypt.co/384921/solana-coinbase-mastercard-stripe-quantum-defense-squad)** - Decrypt, 2026-12-09
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
