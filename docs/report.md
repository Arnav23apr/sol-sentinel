# Solana Ecosystem Report

*Generated 2026-12-01 03:20 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Delinquent stake** (critical): Delinquent stake is 9.4 robust standard deviations above its 7-day baseline: a 218.7% move to 0.10 % from a typical 0.03.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 213.2 ms |
| Slot | 476M |
| Block height | 454M |
| Epoch | 1101 (87.93% complete, ~3.1h remaining) |
| Lifetime transactions | 569.1B |
| Circulating supply | 592.5M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 1.2M µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 649 |
| Delinquent validators | 24 |
| Delinquent stake | 0.10% |
| Total active stake | 424.2M SOL |
| Nakamoto coefficient | 17 |
| Top-5 / Top-10 / Top-20 stake share | 15.49% / 25.08% / 36.24% |
| Commission (stake-weighted, delegatable validators) | 3.83% |
| Stake on private (100% commission) validators | 23.25% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 17.1M | 4.03% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.76% | 7% |
| 3 | `3N7s…iD5g` | 12.4M | 2.93% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.41% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.34% | 10% |
| 6 | `Catz…Diqb` | 9.7M | 2.28% | 5% |
| 7 | `26pV…3dJx` | 9.2M | 2.18% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.90% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.64% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.59% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $73.58 (+2.12% 24h) |
| Market cap | $43.60B (rank #7) |
| 24h volume | $2.45B |
| ATH | $293.31 (-74.92% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.66B |
| Stablecoin supply | $12.61B |
| DEX volume (24h) | $1.08B (+13.05% 1d) |
| App fees (24h, all protocols) | $6.40M |
| Chain fees (24h) | $304.79K |
| Jito MEV tips (24h) | $96.99K |
| **REV - Real Economic Value (24h)** | **$401.78K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.42B | -13.43% |
| USDT | $2.23B | +12.03% |
| USDGO | $957.19M | +1.59% |
| PYUSD | $720.81M | -0.85% |
| USD1 | $705.33M | -18.55% |
| USDG | $373.33M | -15.75% |
| SOFID | $287.98M | +1.56% |
| USDe | $248.84M | +2.52% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $197.80M |
| PumpSwap | $140.89M |
| Raydium AMM | $137.89M |
| BisonFi | $100.16M |
| Meteora DLMM | $82.18M |
| pump.fun | $81.28M |
| Manifest Trade | $68.13M |
| Deriverse | $49.71M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.38M |
| pump.fun | $1.03M |
| Axiom | $278.12K |
| Jupiter Perpetual Exchange | $254.45K |
| Collector Crypt | $216.22K |
| Sanctum Validator LSTs | $203.01K |
| Meteora DLMM | $191.69K |
| Raydium AMM | $182.60K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $43.88M |
| xStocks holder positions | 978.0K (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $538.42M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 45,732 | 47.60% | 1.3 s |
| Pump.fun | 20,890 | 69.40% | 2.8 s |
| Jupiter v6 | 3,637 | 56.20% | 16.4 s |
| Orca Whirlpools | 3,447 | 34.10% | 17.3 s |
| Raydium AMM v4 | 743 | 14.80% | 80.2 s |

Median failure rate across the sampled programs: **47.60%** (range 14.80% to 69.40%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **231.23 SOL**.

## Exchange and large-holder balances

9.48M SOL ($697.50M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $684.29M | 0.3/h | 8 |
| Bybit | 59.50K | $4.38M | 93.7/h | 0 |
| Bitget | 36.11K | $2.66M | 132.3/h | 0 |
| Kraken | 32.85K | $2.42M | 226.4/h | 0 |
| Coinbase (2) | 30.76K | $2.26M | 252.1/h | 0 |
| Coinbase | 20.20K | $1.49M | 222.1/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1186 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.275 | 1145 | 0.0000 |
| SOL price moves with DeFi TVL | +0.272 | 1186 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1113 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1113 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1154 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1154 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.186 | 1135 | 0.0000 |
| Total TPS moves with Program failure rate | +0.185 | 1135 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1113 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1113 | 0.0000 |
| DEX volume moves with REV | +0.119 | 1186 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 73.58 USD | Jupiter (on-chain DEX): 73.65 USD | -0.10% | agree |
| Circulating supply | getSupply (RPC): 592.54M SOL | CoinGecko: 592.54M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *open*, updated 2026-11-30
- [SIMD-0701: Vote Account v5](https://github.com/solana-foundation/solana-improvement-documents/pull/701) - *merged*, updated 2026-11-09

**Open SIMD proposals:**

- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-01
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-11-30
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-11-04

**Recently merged SIMDs:**

- [SIMD-0743: Increase TxV1 Account Lock Limit to 128](https://github.com/solana-foundation/solana-improvement-documents/pull/743) - updated 2026-11-30
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/742) - updated 2026-11-30
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-11-27
- [Withdraw SIMD-0506](https://github.com/solana-foundation/solana-improvement-documents/pull/738) - updated 2026-11-26
- [SIMD-0706: Reject unknown syscalls and `sol_alloc_free_`](https://github.com/solana-foundation/solana-improvement-documents/pull/706) - updated 2026-11-23
- [SIMD-0701: Vote Account v5](https://github.com/solana-foundation/solana-improvement-documents/pull/701) - updated 2026-11-09

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[DeFi Development adds 4,308 SOL, extends Solana treasury buying streak to 12 weeks](https://www.theblock.co/news/markets/2026-11-30-defi-development-sol-treasury-12-weeks-chad-448106)** - The Block, 2026-11-30
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28
- **[The Price of Cheap Writes: How does RocksDB read?](https://www.helius.dev/blog/rocksdb-read-path)** - Helius, 2026-10-19

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
