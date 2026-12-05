# Solana Ecosystem Report

*Generated 2026-12-05 09:29 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **DEX volume (24h)** (critical): DEX volume (24h) is 6.0 robust standard deviations above its 7-day baseline: a 131.0% move to 2,383,109,755.00 USD from a typical 1,031,541,693.00.
- 🔴 **App fees (24h, all protocols)** (critical): App fees (24h, all protocols) is 6.1 robust standard deviations above its 7-day baseline: a 50.5% move to 8,714,680.00 USD from a typical 5,791,181.00.
- 🔴 **SOL price** (critical): SOL price is 6.9 robust standard deviations below its 7-day baseline: a 19.3% move to 56.94 USD from a typical 70.57.
- 🔴 **DeFi TVL** (critical): DeFi TVL is 7.1 robust standard deviations below its 7-day baseline: a 11.9% move to 4,035,504,239.00 USD from a typical 4,580,078,171.00.
- 🟠 **SOL price move** (warning): SOL moved -15.0% in 24h.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.4K |
| TPS (non-vote) | 1.4K |
| Slot time | 212.1 ms |
| Slot | 478M |
| Block height | 456M |
| Epoch | 1105 (84.89% complete, ~3.8h remaining) |
| Lifetime transactions | 569.8B |
| Circulating supply | 593.0M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 643.6K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 639 |
| Delinquent validators | 34 |
| Delinquent stake | 0.07% |
| Total active stake | 420.1M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.29% / 24.69% / 35.83% |
| Commission (stake-weighted, delegatable validators) | 3.79% |
| Stake on private (100% commission) validators | 23.45% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.5M | 3.94% | 0% |
| 2 | `CcaH…oTN1` | 16.0M | 3.80% | 7% |
| 3 | `3N7s…iD5g` | 11.6M | 2.77% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.42% | 0% |
| 5 | `51JB…UNAm` | 10.0M | 2.37% | 10% |
| 6 | `26pV…3dJx` | 9.1M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.11% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.5M | 1.54% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $56.94 (-14.97% 24h) |
| Market cap | $33.73B (rank #7) |
| 24h volume | $9.85B |
| ATH | $293.31 (-80.59% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.04B |
| Stablecoin supply | $12.03B |
| DEX volume (24h) | $2.38B (-5.91% 1d) |
| App fees (24h, all protocols) | $8.71M |
| Chain fees (24h) | $387.22K |
| Jito MEV tips (24h) | $224.03K |
| **REV - Real Economic Value (24h)** | **$611.26K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.15B | -8.46% |
| USDT | $1.80B | -21.35% |
| USDGO | $956.17M | +2.58% |
| PYUSD | $725.51M | -1.53% |
| USD1 | $569.94M | -34.29% |
| USDG | $361.53M | -6.02% |
| SOFID | $307.47M | +8.77% |
| USDe | $268.72M | +11.71% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $609.20M |
| BisonFi | $347.22M |
| Meteora DLMM | $257.80M |
| Raydium AMM | $243.64M |
| PumpSwap | $182.15M |
| Scorch | $155.33M |
| Manifest Trade | $128.54M |
| Deriverse | $113.05M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| Jupiter Perpetual Exchange | $1.92M |
| PumpSwap | $1.16M |
| pump.fun | $929.96K |
| Meteora DLMM | $536.45K |
| Orca DEX | $421.69K |
| Axiom | $383.49K |
| Raydium AMM | $321.48K |
| Sanctum Validator LSTs | $310.27K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $5.00K |
| xStocks holder positions | 484 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $246.94M |

## Program activity and chain health

Chain tip lag: **+1.1 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 30,206 | 15.10% | 1.9 s |
| Orca Whirlpools | 9,364 | 34.70% | 6.4 s |
| Pump.fun | 7,824 | 6.70% | 7.4 s |
| Jupiter v6 | 5,284 | 70.30% | 11.2 s |
| Raydium AMM v4 | 1,099 | 13.60% | 53 s |

Median failure rate across the sampled programs: **15.10%** (range 6.70% to 70.30%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.18K SOL**.

## Exchange and large-holder balances

9.50M SOL ($541.21M) across 6 publicly-attributed accounts. Net **105K SOL (1.10%) moved off exchanges** over the last 23.7 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $529.54M | 0.4/h | 14 |
| Kraken | 61.84K | $3.52M | 205.5/h | 0 |
| Bitget | 51.33K | $2.92M | 181.7/h | 0 |
| Bybit | 32.28K | $1.84M | 35.6/h | 0 |
| Coinbase | 31.66K | $1.80M | 208.2/h | 0 |
| Coinbase (2) | 27.74K | $1.58M | 259.7/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1193 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.289 | 1152 | 0.0000 |
| SOL price moves with DeFi TVL | +0.279 | 1193 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1120 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1120 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.219 | 1161 | 0.0000 |
| Total TPS moves with Slot time | +0.190 | 1161 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.188 | 1142 | 0.0000 |
| Total TPS moves with Program failure rate | +0.187 | 1142 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.145 | 1120 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1120 | 0.0000 |
| DEX volume moves with REV | +0.120 | 1193 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 56.94 USD | Jupiter (on-chain DEX): 56.68 USD | +0.46% | agree |
| Circulating supply | getSupply (RPC): 593.00M SOL | CoinGecko: 593.00M SOL | -0.00% | agree |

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
