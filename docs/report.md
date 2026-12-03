# Solana Ecosystem Report

*Generated 2026-12-03 18:56 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Delinquent stake** (critical): Delinquent stake is 16.5 robust standard deviations above its 7-day baseline: a 381.2% move to 0.15 % from a typical 0.03.
- 🟠 **SOL price** (warning): SOL price is 4.0 robust standard deviations below its 7-day baseline: a 6.3% move to 67.19 USD from a typical 71.71.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 2.2K |
| TPS (non-vote) | 2.2K |
| Slot time | 216.2 ms |
| Slot | 477M |
| Block height | 455M |
| Epoch | 1104 (35.04% complete, ~16.9h remaining) |
| Lifetime transactions | 569.5B |
| Circulating supply | 592.9M SOL |
| Inflation (annual) | 3.53% |
| AMM write-lock congestion (150-slot window) | 3.30% of slots needed a priority fee (max 906.3K µlam/CU) |
| Node version (RPC) | 4.4.2 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 35 |
| Delinquent stake | 0.15% |
| Total active stake | 421.9M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.36% / 24.96% / 36.19% |
| Commission (stake-weighted, delegatable validators) | 3.81% |
| Stake on private (100% commission) validators | 23.36% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.8M | 3.98% | 0% |
| 2 | `CcaH…oTN1` | 16.3M | 3.87% | 7% |
| 3 | `3N7s…iD5g` | 11.6M | 2.75% | 0% |
| 4 | `8Gbw…F8iD` | 10.1M | 2.40% | 0% |
| 5 | `51JB…UNAm` | 9.9M | 2.36% | 10% |
| 6 | `Catz…Diqb` | 9.6M | 2.28% | 5% |
| 7 | `26pV…3dJx` | 9.1M | 2.16% | 7% |
| 8 | `9QU2…29mF` | 8.1M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.65% | 0% |
| 10 | `CvSb…wycB` | 6.7M | 1.60% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $67.19 (-6.56% 24h) |
| Market cap | $39.84B (rank #7) |
| 24h volume | $7.90B |
| ATH | $293.31 (-77.09% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.44B |
| Stablecoin supply | $11.98B |
| DEX volume (24h) | $1.16B (-11.46% 1d) |
| App fees (24h, all protocols) | $7.21M |
| Chain fees (24h) | $363.58K |
| Jito MEV tips (24h) | $109.49K |
| **REV - Real Economic Value (24h)** | **$473.07K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $5.94B | -15.97% |
| USDT | $1.99B | +5.28% |
| USDGO | $960.22M | +4.01% |
| PYUSD | $714.46M | -3.57% |
| USD1 | $639.04M | -26.22% |
| USDG | $360.82M | -7.00% |
| SOFID | $300.41M | +7.15% |
| USDe | $268.65M | +10.79% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $420.40M |
| Raydium AMM | $232.86M |
| BisonFi | $148.25M |
| Meteora DLMM | $146.28M |
| Manifest Trade | $133.48M |
| Phoenix Spot | $95.98M |
| PumpSwap | $91.45M |
| Deriverse | $84.44M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.45M |
| pump.fun | $1.03M |
| Meteora DLMM | $425.41K |
| Raydium AMM | $396.32K |
| Axiom | $351.88K |
| Orca DEX | $339.06K |
| Jupiter Perpetual Exchange | $225.99K |
| Sanctum Validator LSTs | $198.79K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $7.07K |
| xStocks holder positions | 484 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $584.79M |

## Program activity and chain health

Chain tip lag: **+0.7 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 72,710 | 54.30% | 0.6 s |
| Pump.fun | 62,303 | 77.10% | 0.9 s |
| Orca Whirlpools | 10,083 | 34.30% | 5.8 s |
| Jupiter v6 | 5,618 | 63.80% | 10.6 s |
| Raydium AMM v4 | 1,960 | 42.80% | 30.5 s |

Median failure rate across the sampled programs: **54.30%** (range 34.30% to 77.10%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **859.36 SOL**.

## Exchange and large-holder balances

9.49M SOL ($637.57M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.30M | $624.87M | 0.3/h | 8 |
| Bitget | 77.34K | $5.20M | 192.7/h | 0 |
| Kraken | 38.35K | $2.58M | 430.6/h | 0 |
| Bybit | 32.28K | $2.17M | 39.1/h | 0 |
| Coinbase | 21.84K | $1.47M | 304.3/h | 0 |
| Coinbase (2) | 19.19K | $1.29M | 316.1/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 15 of 117 tested pairs survive, over 1189 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.281 | 1148 | 0.0000 |
| SOL price moves with DeFi TVL | +0.273 | 1189 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1116 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1116 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.217 | 1157 | 0.0000 |
| Total TPS moves with Slot time | +0.188 | 1157 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.185 | 1138 | 0.0000 |
| Total TPS moves with Program failure rate | +0.184 | 1138 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.144 | 1116 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.136 | 1116 | 0.0000 |
| DEX volume moves with REV | +0.126 | 1189 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 67.19 USD | Jupiter (on-chain DEX): 67.04 USD | +0.22% | agree |
| Circulating supply | getSupply (RPC): 592.95M SOL | CoinGecko: 592.95M SOL | -0.00% | agree |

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

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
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

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
