# Solana Ecosystem Report

*Generated 2026-12-09 01:58 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **Stablecoin supply** (warning): Stablecoin supply is 5.6 robust standard deviations above its 7-day baseline: a 9.1% move to 13,121,625,214.00 USD from a typical 12,027,902,655.00.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.3K |
| TPS (non-vote) | 1.3K |
| Slot time | 213.5 ms |
| Slot | 479M |
| Block height | 457M |
| Epoch | 1109 (30.37% complete, ~17.8h remaining) |
| Lifetime transactions | 570.4B |
| Circulating supply | 593.9M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 2.70% of slots needed a priority fee (max 810.2K µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 636 |
| Delinquent validators | 38 |
| Delinquent stake | 0.04% |
| Total active stake | 412.6M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.56% / 25.08% / 35.74% |
| Commission (stake-weighted, delegatable validators) | 3.81% |
| Stake on private (100% commission) validators | 23.85% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.3M | 3.94% | 0% |
| 2 | `CcaH…oTN1` | 16.2M | 3.93% | 7% |
| 3 | `3N7s…iD5g` | 11.3M | 2.75% | 0% |
| 4 | `51JB…UNAm` | 10.2M | 2.48% | 10% |
| 5 | `8Gbw…F8iD` | 10.2M | 2.46% | 0% |
| 6 | `26pV…3dJx` | 9.0M | 2.19% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.15% | 5% |
| 8 | `9QU2…29mF` | 7.9M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 7.0M | 1.70% | 0% |
| 10 | `DdCN…v28m` | 6.4M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $59.96 (+1.59% 24h) |
| Market cap | $35.64B (rank #7) |
| 24h volume | $2.69B |
| ATH | $293.31 (-79.56% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.17B |
| Stablecoin supply | $13.12B |
| DEX volume (24h) | $1.27B (-11.67% 1d) |
| App fees (24h, all protocols) | $6.10M |
| Chain fees (24h) | $326.23K |
| Jito MEV tips (24h) | $82.99K |
| **REV - Real Economic Value (24h)** | **$409.22K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.72B | +6.73% |
| USDT | $2.04B | -7.25% |
| USDGO | $968.01M | +1.04% |
| PYUSD | $686.02M | -6.74% |
| SOFID | $611.67M | +106.21% |
| USD1 | $563.53M | -18.58% |
| USDG | $358.41M | -2.70% |
| USDe | $267.87M | +7.87% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $182.07M |
| BisonFi | $165.22M |
| PumpSwap | $158.09M |
| Meteora DLMM | $143.78M |
| Raydium AMM | $130.42M |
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
| Raydium AMM | $182.08K |
| Collector Crypt | $169.25K |
| Sanctum Validator LSTs | $142.46K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $0.00 |
| xStocks holder positions | 467 (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $268.57M |

## Program activity and chain health

Chain tip lag: **+1.3 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 36,494 | 25.20% | 1.5 s |
| Pump.fun | 7,233 | 35.10% | 8.1 s |
| Orca Whirlpools | 2,972 | 10.90% | 20.1 s |
| Jupiter v6 | 2,153 | 38.20% | 27.8 s |
| Raydium AMM v4 | 656 | 18.70% | 88.8 s |

Median failure rate across the sampled programs: **25.20%** (range 10.90% to 38.20%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **883.89 SOL**.

## Exchange and large-holder balances

9.16M SOL ($549.49M) across 6 publicly-attributed accounts. Net **31K SOL (0.33%) moved off exchanges** over the last 21.3 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $539.64M | 0.4/h | 14 |
| Bitget | 57.28K | $3.43M | 90/h | 0 |
| Kraken | 36.79K | $2.21M | 180/h | 0 |
| Bybit | 36.15K | $2.17M | 100.6/h | 0 |
| Coinbase | 17.49K | $1.05M | 386.3/h | 0 |
| Coinbase (2) | 16.48K | $988.30K | 364.7/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1203 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.303 | 1162 | 0.0000 |
| SOL price moves with DeFi TVL | +0.278 | 1203 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1130 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1130 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1171 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.190 | 1152 | 0.0000 |
| Total TPS moves with Program failure rate | +0.189 | 1152 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1171 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1130 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1130 | 0.0000 |
| DEX volume moves with REV | +0.127 | 1203 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 59.96 USD | Jupiter (on-chain DEX): 59.94 USD | +0.03% | agree |
| Circulating supply | getSupply (RPC): 593.87M SOL | CoinGecko: 593.87M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-09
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

**Latest Agave release:** [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08)

**Latest Firedancer release:** [v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) (2026-12-08)

## Ecosystem news

- **[Solana on track to ‘smash’ its post-quantum security deadlines, Anza CEO says](https://www.theblock.co/news/ecosystems/2026-12-08-solana-track-smash-post-quantum-security-deadlines-anza-ceo-says-451564)** - The Block, 2026-12-08
- **[Solana-based prediction markets platform Proto raises $5 million to offer up to 10x leverage](https://www.theblock.co/news/deals/2026-12-08-solana-prediction-markets-platform-proto-10x-leverage-funding-451576)** - The Block, 2026-12-08
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03
- **[Agave 4.4 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-4)** - Helius, 2026-10-28

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.
