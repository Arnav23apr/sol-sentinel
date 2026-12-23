# Solana Ecosystem Report

*Generated 2026-12-23 06:43 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟢 No anomalies detected. All watched metrics are within their 7-day baselines and absolute health thresholds.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.5K |
| TPS (non-vote) | 1.5K |
| Slot time | 214.3 ms |
| Slot | 485M |
| Block height | 463M |
| Epoch | 1122 (46.08% complete, ~13.9h remaining) |
| Lifetime transactions | 572.4B |
| Circulating supply | 596.5M SOL |
| Inflation (annual) | 3.50% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 820.4K µlam/CU) |
| Node version (RPC) | 4.5.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 641 |
| Delinquent validators | 49 |
| Delinquent stake | 0.03% |
| Total active stake | 416.2M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.48% / 25.03% / 35.99% |
| Commission (stake-weighted, delegatable validators) | 3.88% |
| Stake on private (100% commission) validators | 23.63% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaH…oTN1` | 16.7M | 4.02% | 7% |
| 2 | `he1i…uBtk` | 16.3M | 3.92% | 0% |
| 3 | `3N7s…iD5g` | 11.1M | 2.66% | 0% |
| 4 | `51JB…UNAm` | 10.4M | 2.51% | 10% |
| 5 | `8Gbw…F8iD` | 9.9M | 2.37% | 0% |
| 6 | `26pV…3dJx` | 9.3M | 2.22% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.57% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $58.43 (+3.09% 24h) |
| Market cap | $34.85B (rank #7) |
| 24h volume | $3.47B |
| ATH | $293.31 (-80.08% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.03B |
| Stablecoin supply | $12.43B |
| DEX volume (24h) | $1.26B (+31.36% 1d) |
| App fees (24h, all protocols) | $6.14M |
| Chain fees (24h) | $345.06K |
| Jito MEV tips (24h) | $97.41K |
| **REV - Real Economic Value (24h)** | **$442.46K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.00B | -2.87% |
| USDT | $1.96B | -8.41% |
| USDGO | $1.24B | +5.29% |
| PYUSD | $668.80M | -1.60% |
| SOFID | $613.80M | +0.59% |
| USD1 | $483.24M | -6.38% |
| USDG | $299.09M | -12.37% |
| USDe | $268.49M | +0.23% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| Orca DEX | $232.18M |
| Deriverse | $168.98M |
| Raydium AMM | $154.03M |
| PumpSwap | $148.71M |
| BisonFi | $102.19M |
| Manifest Trade | $96.62M |
| Meteora DLMM | $89.33M |
| pump.fun | $73.43M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.28M |
| pump.fun | $1.00M |
| Jupiter Perpetual Exchange | $339.27K |
| Meteora DLMM | $258.40K |
| Axiom | $241.05K |
| Orca DEX | $208.91K |
| Raydium AMM | $183.03K |
| LaunchLab | $144.99K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $29.85M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $288.56M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 70,929 | 52.20% | 0.6 s |
| Pump.fun | 13,943 | 56.90% | 4.3 s |
| Jupiter v6 | 1,938 | 68.60% | 30.9 s |
| Raydium AMM v4 | 1,221 | 32.00% | 48.9 s |
| Orca Whirlpools | 961 | 39.50% | 62.1 s |

Median failure rate across the sampled programs: **52.20%** (range 32.00% to 68.60%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.98K SOL**.

## Exchange and large-holder balances

9.20M SOL ($537.74M) across 5 publicly-attributed accounts. Net **70K SOL (0.76%) moved off exchanges** over the last 23.6 h.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $525.87M | 0.2/h | 7 |
| Kraken | 91.39K | $5.34M | 40.3/h | 0 |
| Coinbase | 53.42K | $3.12M | 194.6/h | 0 |
| Bybit | 40.80K | $2.38M | 128.6/h | 0 |
| Coinbase (2) | 17.50K | $1.02M | 371.5/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1245 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.311 | 1204 | 0.0000 |
| SOL price moves with DeFi TVL | +0.292 | 1245 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.240 | 1172 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.236 | 1172 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.209 | 1213 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.206 | 1194 | 0.0000 |
| Total TPS moves with Program failure rate | +0.205 | 1194 | 0.0000 |
| Total TPS moves with Slot time | +0.181 | 1213 | 0.0000 |
| DEX volume moves with REV | +0.140 | 1245 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.139 | 1172 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.131 | 1172 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 58.43 USD | Jupiter (on-chain DEX): 58.38 USD | +0.09% | agree |
| Circulating supply | getSupply (RPC): 596.47M SOL | CoinGecko: 596.47M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - *open*, updated 2026-12-23
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *merged*, updated 2026-12-20

**Open SIMD proposals:**

- [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-22
- [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-23
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Add missing feature gate keys to SIMD front matter](https://github.com/solana-foundation/solana-improvement-documents/pull/713) - updated 2026-11-20
- [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26

**Recently merged SIMDs:**

- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-22
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-21
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-21
- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-20
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-18

**Latest Agave release:** [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) (2026-12-22)

**Latest Firedancer release:** [v26.12.1](https://github.com/firedancer-io/firedancer/releases/tag/v26.12.1) (2026-12-22)

## Ecosystem news

- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
