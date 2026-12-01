# Solana Ecosystem Report

*Generated 2026-12-01 21:40 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Delinquent stake** (critical): Delinquent stake is 8.9 robust standard deviations above its 7-day baseline: a 206.2% move to 0.10 % from a typical 0.03.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 215.4 ms |
| Slot | 476M |
| Block height | 454M |
| Epoch | 1102 (59.30% complete, ~10.5h remaining) |
| Lifetime transactions | 569.2B |
| Circulating supply | 592.6M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 764.7K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 648 |
| Delinquent validators | 25 |
| Delinquent stake | 0.10% |
| Total active stake | 422.7M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.30% / 24.90% / 36.10% |
| Commission (stake-weighted, delegatable validators) | 3.85% |
| Stake on private (100% commission) validators | 23.33% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.98% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.79% | 7% |
| 3 | `3N7s…iD5g` | 11.7M | 2.77% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.40% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.35% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.28% | 5% |
| 7 | `26pV…3dJx` | 9.2M | 2.17% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.60% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $73.18 (+2.97% 24h) |
| Market cap | $43.36B (rank #7) |
| 24h volume | $2.59B |
| ATH | $293.31 (-75.05% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.73B |
| Stablecoin supply | $12.45B |
| DEX volume (24h) | $1.24B (+29.73% 1d) |
| App fees (24h, all protocols) | $7.02M |
| Chain fees (24h) | $394.52K |
| Jito MEV tips (24h) | $102.91K |
| **REV - Real Economic Value (24h)** | **$497.43K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.32B | -14.79% |
| USDT | $2.20B | +10.53% |
| USDGO | $957.17M | +1.59% |
| PYUSD | $711.41M | -2.13% |
| USD1 | $691.90M | -20.12% |
| USDG | $368.05M | -16.95% |
| SOFID | $296.29M | +4.64% |
| USDe | $248.48M | +2.34% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $214.52M |
| Raydium AMM | $150.01M |
| PumpSwap | $140.89M |
| BisonFi | $126.27M |
| Meteora DLMM | $121.64M |
| pump.fun | $100.18M |
| Manifest Trade | $55.08M |
| Deriverse | $49.28M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.38M |
| pump.fun | $1.26M |
| Axiom | $368.03K |
| Meteora DLMM | $265.64K |
| Jupiter Perpetual Exchange | $262.50K |
| Collector Crypt | $216.22K |
| Sanctum Validator LSTs | $210.99K |
| Raydium AMM | $190.95K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $50.62M |
| xStocks holder positions | 983.5K (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $582.90M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 85,330 | 48.40% | 0.6 s |
| Pump.fun | 43,565 | 68.20% | 1.1 s |
| Jupiter v6 | 4,204 | 60.60% | 14.2 s |
| Orca Whirlpools | 2,467 | 57.80% | 24.1 s |
| Raydium AMM v4 | 1,050 | 23.50% | 56.7 s |

Median failure rate across the sampled programs: **57.80%** (range 23.50% to 68.20%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **560.30 SOL**.

## Exchange and large-holder balances

9.50M SOL ($695.53M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $680.57M | 0.3/h | 8 |
| Bitget | 60.36K | $4.42M | 146.8/h | 0 |
| Bybit | 59.50K | $4.35M | 130/h | 0 |
| Kraken | 40.63K | $2.97M | 232.1/h | 0 |
| Coinbase | 23.22K | $1.70M | 281.7/h | 0 |
| Coinbase (2) | 20.63K | $1.51M | 281.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1187 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.277 | 1146 | 0.0000 |
| SOL price moves with DeFi TVL | +0.270 | 1187 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1114 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1114 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1155 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1155 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.186 | 1136 | 0.0000 |
| Total TPS moves with Program failure rate | +0.185 | 1136 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1114 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1114 | 0.0000 |
| DEX volume moves with REV | +0.121 | 1187 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 73.18 USD | Jupiter (on-chain DEX): 73.08 USD | +0.14% | agree |
| Circulating supply | getSupply (RPC): 592.60M SOL | CoinGecko: 592.60M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-01

**Open SIMD proposals:**

- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-11-04
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-01
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-01
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-11-27

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[MoonPay’s DFlow launches API to expand tokenized stock trading on Solana](https://www.theblock.co/news/web3/2026-12-01-moonpays-dflow-api-tokenized-stock-trading-solana-448231)** - The Block, 2026-12-01
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28
- **[The Price of Cheap Writes: How does RocksDB read?](https://www.helius.dev/blog/rocksdb-read-path)** - Helius, 2026-10-19

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
