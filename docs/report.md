# Solana Ecosystem Report

*Generated 2026-12-15 09:04 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.2K |
| TPS (non-vote) | 1.2K |
| Slot time | 215.4 ms |
| Slot | 482M |
| Block height | 460M |
| Epoch | 1115 (16.42% complete, ~21.6h remaining) |
| Lifetime transactions | 571.3B |
| Circulating supply | 595.5M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 1.30% of slots needed a priority fee (max 1.2M µlam/CU) |
| Node version (RPC) | 4.5.0 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 46 |
| Delinquent stake | 0.22% |
| Total active stake | 413.9M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.54% / 25.08% / 35.75% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.77% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.5M | 3.98% | 7% |
| 2 | `he1i…uBtk` | 16.4M | 3.96% | 0% |
| 3 | `3N7s…iD5g` | 11.2M | 2.70% | 0% |
| 4 | `51JB…UNAm` | 10.3M | 2.50% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.41% | 0% |
| 6 | `26pV…3dJx` | 9.2M | 2.21% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $55.54 (-3.09% 24h) |
| Market cap | $33.08B (rank #7) |
| 24h volume | $2.64B |
| ATH | $293.31 (-81.06% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $3.90B |
| Stablecoin supply | $12.82B |
| DEX volume (24h) | $822.91M (+23.95% 1d) |
| App fees (24h, all protocols) | $5.77M |
| Chain fees (24h) | $302.80K |
| Jito MEV tips (24h) | $89.95K |
| **REV - Real Economic Value (24h)** | **$392.75K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.21B | -8.75% |
| USDT | $2.14B | +15.99% |
| USDGO | $1.15B | +19.07% |
| PYUSD | $677.49M | -5.34% |
| SOFID | $609.46M | -0.05% |
| USD1 | $526.77M | -6.79% |
| USDG | $339.17M | -5.07% |
| USDe | $268.00M | -0.27% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $169.86M |
| Raydium AMM | $119.51M |
| PumpSwap | $109.61M |
| BisonFi | $80.42M |
| pump.fun | $77.41M |
| Meteora DLMM | $57.58M |
| Manifest Trade | $38.23M |
| Deriverse | $31.17M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.32M |
| pump.fun | $1.07M |
| Axiom | $243.23K |
| Jupiter Perpetual Exchange | $205.39K |
| Meteora DLMM | $201.89K |
| Collector Crypt | $185.92K |
| Raydium AMM | $142.26K |
| Sanctum Validator LSTs | $130.96K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $29.21M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $283.47M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 39,117 | 17.60% | 1.5 s |
| Pump.fun | 5,850 | 33.90% | 10.1 s |
| Jupiter v6 | 2,730 | 61.70% | 21.5 s |
| Orca Whirlpools | 2,601 | 46.90% | 23 s |
| Raydium AMM v4 | 892 | 28.80% | 67.2 s |

Median failure rate across the sampled programs: **33.90%** (range 17.60% to 61.70%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **701.92 SOL**.

## Exchange and large-holder balances

9.18M SOL ($509.98M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $499.86M | 0.2/h | 14 |
| Kraken | 42.75K | $2.37M | 280.8/h | 0 |
| Bitget | 39.87K | $2.21M | 236.2/h | 0 |
| Bybit | 39.40K | $2.19M | 55.3/h | 0 |
| Coinbase (2) | 30.33K | $1.68M | 220.6/h | 0 |
| Coinbase | 29.79K | $1.65M | 174.6/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1213 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.311 | 1172 | 0.0000 |
| SOL price moves with DeFi TVL | +0.284 | 1213 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.245 | 1140 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.241 | 1140 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.212 | 1181 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.192 | 1162 | 0.0000 |
| Total TPS moves with Program failure rate | +0.191 | 1162 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1181 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1140 | 0.0000 |
| DEX volume moves with REV | +0.141 | 1213 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1140 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 55.54 USD | Jupiter (on-chain DEX): 55.58 USD | -0.07% | agree |
| Circulating supply | getSupply (RPC): 595.54M SOL | CoinGecko: 595.54M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-14
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-14
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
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

**Latest Firedancer release:** [v26.11.4](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.4) (2026-12-14)

## Ecosystem news

- **[Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense Squad](https://decrypt.co/384921/solana-coinbase-mastercard-stripe-quantum-defense-squad)** - Decrypt, 2026-12-09
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
