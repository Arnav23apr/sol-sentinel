# Solana Ecosystem Report

*Generated 2026-12-08 16:03 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🔴 **Stablecoin supply** (critical): Stablecoin supply is 6.3 robust standard deviations above its 7-day baseline: a 10.2% move to 13,250,933,732.00 USD from a typical 12,027,902,655.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.9K |
| TPS (non-vote) | 1.9K |
| Slot time | 212.8 ms |
| Slot | 479M |
| Block height | 457M |
| Epoch | 1108 (91.74% complete, ~2.1h remaining) |
| Lifetime transactions | 570.3B |
| Circulating supply | 593.8M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 4.00% of slots needed a priority fee (max 2.8M µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 635 |
| Delinquent validators | 39 |
| Delinquent stake | 0.08% |
| Total active stake | 414.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.39% / 24.84% / 35.90% |
| Commission (stake-weighted, delegatable validators) | 3.84% |
| Stake on private (100% commission) validators | 23.76% |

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
| SOL price | $58.72 (-4.25% 24h) |
| Market cap | $34.89B (rank #7) |
| 24h volume | $3.04B |
| ATH | $293.31 (-79.98% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.16B |
| Stablecoin supply | $13.25B |
| DEX volume (24h) | $1.44B (+19.61% 1d) |
| App fees (24h, all protocols) | $6.40M |
| Chain fees (24h) | $326.23K |
| Jito MEV tips (24h) | $84.99K |
| **REV - Real Economic Value (24h)** | **$411.22K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.84B | +6.16% |
| USDT | $2.04B | -8.50% |
| USDGO | $967.99M | +3.86% |
| PYUSD | $704.78M | -3.58% |
| SOFID | $610.39M | +112.78% |
| USD1 | $565.29M | -19.90% |
| USDG | $356.20M | -4.70% |
| USDe | $267.59M | +7.54% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $209.65M |
| BisonFi | $165.22M |
| PumpSwap | $158.09M |
| Raydium AMM | $145.12M |
| Meteora DLMM | $143.78M |
| pump.fun | $84.34M |
| Scorch | $64.14M |
| SolFi V2 | $57.70M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.31M |
| pump.fun | $1.08M |
| Axiom | $314.69K |
| Jupiter Perpetual Exchange | $257.16K |
| Meteora DLMM | $243.48K |
| Collector Crypt | $190.84K |
| Orca DEX | $173.05K |
| Raydium AMM | $167.70K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 467 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $268.50M |

## Program activity and chain health

Chain tip lag: **+1.0 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 43,938 | 40.90% | 1.3 s |
| Pump.fun | 25,427 | 65.50% | 2.3 s |
| Orca Whirlpools | 13,831 | 67.00% | 4 s |
| Jupiter v6 | 8,356 | 74.90% | 7 s |
| Raydium AMM v4 | 1,851 | 53.50% | 32.3 s |

Median failure rate across the sampled programs: **65.50%** (range 40.90% to 74.90%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **330.07 SOL**.

## Exchange and large-holder balances

9.16M SOL ($537.93M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $528.48M | 0.4/h | 14 |
| Bitget | 37.60K | $2.21M | 163.9/h | 0 |
| Bybit | 37.18K | $2.18M | 140.4/h | 0 |
| Kraken | 36.80K | $2.16M | 297.8/h | 0 |
| Coinbase (2) | 32.49K | $1.91M | 272.5/h | 0 |
| Coinbase | 16.93K | $994.14K | 180.3/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1202 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.301 | 1161 | 0.0000 |
| SOL price moves with DeFi TVL | +0.277 | 1202 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1129 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1129 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.214 | 1170 | 0.0000 |
| Total TPS moves with Program failure rate | +0.188 | 1151 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.188 | 1151 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1170 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1129 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1129 | 0.0000 |
| DEX volume moves with REV | +0.125 | 1202 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 58.72 USD | Jupiter (on-chain DEX): 58.62 USD | +0.17% | agree |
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

**Latest Agave release:** [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) (2026-12-08)

**Latest Firedancer release:** [v26.11.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.1) (2026-11-25)

## Ecosystem news

- **[DeFi Development extends Solana buying streak to 13 weeks as DFDV shares fall](https://www.theblock.co/news/business/2026-12-07-defi-development-extends-solana-buying-streak-13-weeks-dfdv-shares-fall-451134)** - The Block, 2026-12-07
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
