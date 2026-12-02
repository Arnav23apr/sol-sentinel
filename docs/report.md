# Solana Ecosystem Report

*Generated 2026-12-02 17:06 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.2K |
| TPS (non-vote) | 2.2K |
| Slot time | 215.1 ms |
| Slot | 477M |
| Block height | 455M |
| Epoch | 1103 (34.79% complete, ~16.8h remaining) |
| Lifetime transactions | 569.3B |
| Circulating supply | 592.7M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 381.1K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 643 |
| Delinquent validators | 30 |
| Delinquent stake | 0.09% |
| Total active stake | 424.1M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.23% / 24.81% / 35.97% |
| Commission (stake-weighted, delegatable validators) | 3.85% |
| Stake on private (100% commission) validators | 23.26% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.97% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.78% | 7% |
| 3 | `3N7s…iD5g` | 11.6M | 2.75% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.39% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.34% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.27% | 5% |
| 7 | `26pV…3dJx` | 9.2M | 2.16% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.90% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $72.27 (-1.23% 24h) |
| Market cap | $42.83B (rank #7) |
| 24h volume | $2.27B |
| ATH | $293.31 (-75.36% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.66B |
| Stablecoin supply | $12.52B |
| DEX volume (24h) | $1.31B (+6.10% 1d) |
| App fees (24h, all protocols) | $7.40M |
| Chain fees (24h) | $402.82K |
| Jito MEV tips (24h) | $105.58K |
| **REV - Real Economic Value (24h)** | **$508.41K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.21B | -13.85% |
| USDT | $2.20B | +17.92% |
| USDGO | $957.45M | +3.79% |
| PYUSD | $736.86M | +1.64% |
| USD1 | $682.77M | -21.16% |
| USDG | $379.95M | -12.00% |
| SOFID | $291.00M | +4.33% |
| USDe | $248.63M | +2.43% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $186.88M |
| PumpSwap | $155.58M |
| Raydium AMM | $149.18M |
| Meteora DLMM | $139.31M |
| BisonFi | $131.44M |
| pump.fun | $95.36M |
| Scorch | $58.03M |
| Phoenix Spot | $55.12M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.52M |
| pump.fun | $1.19M |
| Axiom | $474.27K |
| Meteora DLMM | $347.06K |
| Raydium AMM | $298.85K |
| Collector Crypt | $220.69K |
| Lunar Lander | $210.05K |
| Sanctum Validator LSTs | $206.34K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 517 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $591.19M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 67,132 | 52.80% | 0.6 s |
| Pump.fun | 23,507 | 71.30% | 2.4 s |
| Orca Whirlpools | 4,891 | 31.80% | 12 s |
| Jupiter v6 | 3,519 | 54.90% | 16.8 s |
| Raydium AMM v4 | 1,366 | 14.60% | 43.5 s |

Median failure rate across the sampled programs: **52.80%** (range 14.60% to 71.30%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **598.16 SOL**.

## Exchange and large-holder balances

9.52M SOL ($687.81M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $672.11M | 0.3/h | 8 |
| Coinbase | 68.19K | $4.93M | 319.7/h | 0 |
| Bybit | 59.50K | $4.30M | 164.9/h | 0 |
| Kraken | 34.93K | $2.52M | 280.2/h | 0 |
| Bitget | 33.81K | $2.44M | 156/h | 0 |
| Coinbase (2) | 20.74K | $1.50M | 344.8/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1188 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.279 | 1147 | 0.0000 |
| SOL price moves with DeFi TVL | +0.271 | 1188 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1115 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1115 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1156 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1156 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.185 | 1137 | 0.0000 |
| Total TPS moves with Program failure rate | +0.184 | 1137 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1115 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1115 | 0.0000 |
| DEX volume moves with REV | +0.123 | 1188 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 72.27 USD | Jupiter (on-chain DEX): 72.32 USD | -0.07% | agree |
| Circulating supply | getSupply (RPC): 592.65M SOL | CoinGecko: 592.65M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-01

**Open SIMD proposals:**

- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-01
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-11-27

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28
- **[The Price of Cheap Writes: How does RocksDB read?](https://www.helius.dev/blog/rocksdb-read-path)** - Helius, 2026-10-19

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
