# Solana Ecosystem Report

*Generated 2026-12-10 05:07 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Stablecoin supply** (critical): Stablecoin supply is 6.6 robust standard deviations above its 7-day baseline: a 10.4% move to 13,284,434,238.00 USD from a typical 12,035,880,356.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.5K |
| TPS (non-vote) | 1.5K |
| Slot time | 213.5 ms |
| Slot | 480M |
| Block height | 458M |
| Epoch | 1110 (36.14% complete, ~16.4h remaining) |
| Lifetime transactions | 570.5B |
| Circulating supply | 593.9M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 352.0K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 39 |
| Delinquent stake | 0.05% |
| Total active stake | 413.5M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.55% / 25.04% / 35.69% |
| Commission (stake-weighted, delegatable validators) | 3.81% |
| Stake on private (100% commission) validators | 23.81% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.95% | 0% |
| 2 | `CcaH…oTN1` | 16.2M | 3.92% | 7% |
| 3 | `3N7s…iD5g` | 11.5M | 2.78% | 0% |
| 4 | `51JB…UNAm` | 10.2M | 2.47% | 10% |
| 5 | `8Gbw…F8iD` | 10.1M | 2.44% | 0% |
| 6 | `26pV…3dJx` | 8.9M | 2.16% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.69% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $60.91 (+2.41% 24h) |
| Market cap | $36.17B (rank #7) |
| 24h volume | $3.69B |
| ATH | $293.31 (-79.24% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.37B |
| Stablecoin supply | $13.28B |
| DEX volume (24h) | $1.04B (-27.83% 1d) |
| App fees (24h, all protocols) | $5.86M |
| Chain fees (24h) | $294.45K |
| Jito MEV tips (24h) | $84.13K |
| **REV - Real Economic Value (24h)** | **$378.57K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.84B | +10.72% |
| USDT | $2.08B | -0.47% |
| USDGO | $970.94M | +1.36% |
| PYUSD | $694.84M | -6.77% |
| SOFID | $608.01M | +103.73% |
| USD1 | $556.85M | -18.45% |
| USDG | $363.87M | -10.85% |
| USDe | $268.13M | +7.75% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $231.40M |
| Raydium AMM | $185.80M |
| Meteora DLMM | $140.87M |
| BisonFi | $119.30M |
| PumpSwap | $104.90M |
| pump.fun | $84.59M |
| Deriverse | $41.34M |
| Scorch | $38.37M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.13M |
| pump.fun | $1.09M |
| Axiom | $308.20K |
| Raydium AMM | $269.62K |
| Meteora DLMM | $212.80K |
| Jupiter Perpetual Exchange | $169.36K |
| Collector Crypt | $163.44K |
| Orca DEX | $151.99K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $61.53M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $273.66M |

## Program activity and chain health

Chain tip lag: **+0.5 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 42,155 | 23.60% | 1.3 s |
| Pump.fun | 20,364 | 53.30% | 2.8 s |
| Orca Whirlpools | 5,548 | 32.10% | 10.7 s |
| Jupiter v6 | 3,085 | 63.10% | 19.4 s |
| Raydium AMM v4 | 578 | 17.90% | 103.8 s |

Median failure rate across the sampled programs: **32.10%** (range 17.90% to 63.10%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **951.71 SOL**.

## Exchange and large-holder balances

9.30M SOL ($566.48M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $548.19M | 0.3/h | 14 |
| Coinbase | 161.53K | $9.84M | 219.8/h | 0 |
| Bitget | 57.58K | $3.51M | 109.1/h | 0 |
| Kraken | 45.91K | $2.80M | 193.2/h | 0 |
| Coinbase (2) | 18.29K | $1.11M | 211.3/h | 0 |
| Bybit | 16.95K | $1.03M | 42.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1205 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.305 | 1164 | 0.0000 |
| SOL price moves with DeFi TVL | +0.277 | 1205 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1132 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1132 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1173 | 0.0000 |
| Total TPS moves with Program failure rate | +0.189 | 1154 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.189 | 1154 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1173 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1132 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1132 | 0.0000 |
| DEX volume moves with REV | +0.128 | 1205 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 60.91 USD | Jupiter (on-chain DEX): 60.88 USD | +0.05% | agree |
| Circulating supply | getSupply (RPC): 593.92M SOL | CoinGecko: 593.92M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-09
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
