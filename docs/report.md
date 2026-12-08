# Solana Ecosystem Report

*Generated 2026-12-08 04:42 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **Stablecoin supply** (warning): Stablecoin supply is 5.7 robust standard deviations above its 7-day baseline: a 8.2% move to 13,001,028,712.00 USD from a typical 12,017,285,112.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.4K |
| TPS (non-vote) | 1.4K |
| Slot time | 213.5 ms |
| Slot | 479M |
| Block height | 457M |
| Epoch | 1108 (47.42% complete, ~13.5h remaining) |
| Lifetime transactions | 570.3B |
| Circulating supply | 593.8M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 629.2K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 637 |
| Delinquent validators | 37 |
| Delinquent stake | 0.04% |
| Total active stake | 414.4M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.38% / 24.83% / 35.88% |
| Commission (stake-weighted, delegatable validators) | 3.84% |
| Stake on private (100% commission) validators | 23.75% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.93% | 0% |
| 2 | `CcaH…oTN1` | 16.2M | 3.91% | 7% |
| 3 | `3N7s…iD5g` | 11.1M | 2.67% | 0% |
| 4 | `8Gbw…F8iD` | 10.2M | 2.45% | 0% |
| 5 | `51JB…UNAm` | 10.1M | 2.43% | 10% |
| 6 | `26pV…3dJx` | 9.0M | 2.18% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.91% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.55% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.55 (-3.05% 24h) |
| Market cap | $35.36B (rank #7) |
| 24h volume | $4.01B |
| ATH | $293.31 (-79.70% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.14B |
| Stablecoin supply | $13.00B |
| DEX volume (24h) | $1.38B (+14.57% 1d) |
| App fees (24h, all protocols) | $6.29M |
| Chain fees (24h) | $326.23K |
| Jito MEV tips (24h) | $88.03K |
| **REV - Real Economic Value (24h)** | **$414.26K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.79B | +5.31% |
| USDT | $1.84B | -17.45% |
| USDGO | $963.97M | +3.43% |
| PYUSD | $715.29M | -2.13% |
| SOFID | $609.24M | +112.35% |
| USD1 | $565.02M | -19.90% |
| USDG | $357.27M | -4.41% |
| USDe | $268.31M | +7.84% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $241.34M |
| BisonFi | $171.58M |
| Raydium AMM | $160.87M |
| PumpSwap | $158.09M |
| Meteora DLMM | $122.75M |
| pump.fun | $70.86M |
| Scorch | $67.10M |
| Deriverse | $59.77M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.31M |
| pump.fun | $1.08M |
| Jupiter Perpetual Exchange | $257.16K |
| Axiom | $256.69K |
| Collector Crypt | $214.97K |
| Raydium AMM | $212.61K |
| Meteora DLMM | $210.07K |
| Orca DEX | $175.71K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 467 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $240.83M |

## Program activity and chain health

Chain tip lag: **+1.6 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 30,101 | 35.10% | 1.9 s |
| Pump.fun | 19,231 | 59.80% | 3 s |
| Jupiter v6 | 1,435 | 54.80% | 38 s |
| Orca Whirlpools | 1,024 | 44.50% | 58.5 s |
| Raydium AMM v4 | 526 | 9.00% | 114 s |

Median failure rate across the sampled programs: **44.50%** (range 9.00% to 59.80%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **557.62 SOL**.

## Exchange and large-holder balances

9.19M SOL ($547.56M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $535.95M | 0.4/h | 14 |
| Bitget | 60.10K | $3.58M | 128.8/h | 0 |
| Kraken | 48.95K | $2.91M | 131/h | 0 |
| Bybit | 42.25K | $2.52M | 46/h | 0 |
| Coinbase | 22.16K | $1.32M | 203.3/h | 0 |
| Coinbase (2) | 21.43K | $1.28M | 221.9/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1201 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.299 | 1160 | 0.0000 |
| SOL price moves with DeFi TVL | +0.279 | 1201 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1128 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1128 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.215 | 1169 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.187 | 1150 | 0.0000 |
| Total TPS moves with Slot time | +0.186 | 1169 | 0.0000 |
| Total TPS moves with Program failure rate | +0.186 | 1150 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1128 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1128 | 0.0000 |
| DEX volume moves with REV | +0.127 | 1201 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.55 USD | Jupiter (on-chain DEX): 59.51 USD | +0.07% | agree |
| Circulating supply | getSupply (RPC): 593.81M SOL | CoinGecko: 593.81M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-08
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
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

**Latest Agave release:** [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[DeFi Development extends Solana buying streak to 13 weeks as DFDV shares fall](https://www.theblock.co/news/business/2026-12-07-defi-development-extends-solana-buying-streak-13-weeks-dfdv-shares-fall-451134)** - The Block, 2026-12-07
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
