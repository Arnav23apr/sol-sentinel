# Solana Ecosystem Report

*Generated 2026-12-13 23:56 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **App fees (24h, all protocols)** (warning): App fees (24h, all protocols) is 5.8 robust standard deviations above its 7-day baseline: a 28.7% move to 7,802,955.00 USD from a typical 6,064,034.50.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.6K |
| TPS (non-vote) | 1.6K |
| Slot time | 214.3 ms |
| Slot | 481M |
| Block height | 459M |
| Epoch | 1113 (88.92% complete, ~2.8h remaining) |
| Lifetime transactions | 571.1B |
| Circulating supply | 594.3M SOL |
| Inflation (annual) | 3.52% |
| AMM write-lock congestion (150-slot window) | 0.70% of slots needed a priority fee (max 453.6K µlam/CU) |
| Node version (RPC) | 4.5.0 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 638 |
| Delinquent validators | 44 |
| Delinquent stake | 0.09% |
| Total active stake | 414.3M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.53% / 25.01% / 35.65% |
| Commission (stake-weighted, delegatable validators) | 3.88% |
| Stake on private (100% commission) validators | 23.76% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.4M | 3.95% | 0% |
| 2 | `CcaH…oTN1` | 16.3M | 3.95% | 7% |
| 3 | `3N7s…iD5g` | 11.4M | 2.75% | 0% |
| 4 | `51JB…UNAm` | 10.3M | 2.48% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.41% | 0% |
| 6 | `26pV…3dJx` | 9.0M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.16% | 5% |
| 8 | `9QU2…29mF` | 8.0M | 1.92% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.46 (+0.64% 24h) |
| Market cap | $34.15B (rank #7) |
| 24h volume | $1.66B |
| ATH | $293.31 (-80.41% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.04B |
| Stablecoin supply | $12.98B |
| DEX volume (24h) | $684.14M (-38.24% 1d) |
| App fees (24h, all protocols) | $7.80M |
| Chain fees (24h) | $256.28K |
| Jito MEV tips (24h) | $72.45K |
| **REV - Real Economic Value (24h)** | **$328.73K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.40B | +5.32% |
| USDT | $2.14B | +18.57% |
| USDGO | $1.13B | +17.95% |
| PYUSD | $672.19M | -7.53% |
| SOFID | $614.11M | +97.61% |
| USD1 | $534.15M | -6.34% |
| USDG | $324.87M | -10.47% |
| USDe | $268.18M | -0.41% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $109.95M |
| Orca DEX | $95.68M |
| Raydium AMM | $87.98M |
| pump.fun | $82.77M |
| BisonFi | $77.10M |
| Meteora DLMM | $57.29M |
| Axiom | $23.94M |
| Scorch | $19.79M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| Hylo Protocol | $2.68M |
| PumpSwap | $1.30M |
| pump.fun | $1.06M |
| Axiom | $284.92K |
| Meteora DLMM | $202.85K |
| Jupiter Lend | $133.93K |
| Kamino Lend | $126.53K |
| Huma | $107.80K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $10.53M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $284.71M |

## Program activity and chain health

Chain tip lag: **+1.4 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 41,764 | 32.90% | 1.3 s |
| Pump.fun | 18,479 | 55.60% | 3.2 s |
| Jupiter v6 | 3,726 | 68.30% | 16.1 s |
| Orca Whirlpools | 2,995 | 37.20% | 19.9 s |
| Raydium AMM v4 | 2,356 | 42.60% | 25.3 s |

Median failure rate across the sampled programs: **42.60%** (range 32.90% to 68.30%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.43K SOL**.

## Exchange and large-holder balances

9.18M SOL ($527.40M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $517.14M | 0.3/h | 14 |
| Coinbase (2) | 47.65K | $2.74M | 249.3/h | 0 |
| Kraken | 40.49K | $2.33M | 192/h | 0 |
| Bybit | 39.40K | $2.26M | 125.7/h | 0 |
| Bitget | 32.49K | $1.87M | 85.1/h | 0 |
| Coinbase | 18.50K | $1.06M | 462.1/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1211 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.307 | 1170 | 0.0000 |
| SOL price moves with DeFi TVL | +0.282 | 1211 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.246 | 1138 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.242 | 1138 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.213 | 1179 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.191 | 1160 | 0.0000 |
| Total TPS moves with Program failure rate | +0.190 | 1160 | 0.0000 |
| Total TPS moves with Slot time | +0.185 | 1179 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1138 | 0.0000 |
| DEX volume moves with REV | +0.137 | 1211 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.135 | 1138 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.46 USD | Jupiter (on-chain DEX): 57.46 USD | 0.00% | agree |
| Circulating supply | getSupply (RPC): 594.33M SOL | CoinGecko: 594.33M SOL | -0.00% | agree |

## Protocol development

**Upgrade watchlist** (consensus/fees/Alpenglow-related SIMDs):

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - *open*, updated 2026-12-13
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - *merged*, updated 2026-12-02

**Open SIMD proposals:**

- [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-13
- [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

**Recently merged SIMDs:**

- [Amend SIMD-0701: remove epoch-keyed fields](https://github.com/solana-foundation/solana-improvement-documents/pull/766) - updated 2026-12-11
- [SIMD-0579: Keccak-p1600 syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/579) - updated 2026-12-11
- [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-04
- [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-02
- [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-02
- [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-12-01

**Latest Agave release:** [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08)

**Latest Firedancer release:** [v26.11.3](https://github.com/firedancer-io/firedancer/releases/tag/v26.11.3) (2026-12-08)

## Ecosystem news

- **[‘gg no re’: Hacker nets $5.2 million from Solana protocol Hylo in 12 seconds](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033)** - The Block, 2026-12-12
- **[Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense Squad](https://decrypt.co/384921/solana-coinbase-mastercard-stripe-quantum-defense-squad)** - Decrypt, 2026-12-09
- **[How Solana Is Going Post-Quantum: A Technical Overview](https://www.helius.dev/blog/solana-quantum-readiness)** - Helius, 2026-12-09
- **[Agave 4.5 Update: All You Need to Know](https://www.helius.dev/blog/agave-v4-5)** - Helius, 2026-12-02
- **[Introducing Solana Privacy Rings](https://www.helius.dev/blog/solana-privacy-rings)** - Helius, 2026-11-10
- **[Introducing the Parsed Events Scan API](https://www.helius.dev/blog/parsed-events-scan)** - Helius, 2026-11-03

---

**Data sources (all keyless):** Solana JSON-RPC (mainnet-beta + publicnode fallback), DeFiLlama, CoinGecko (Jupiter/Binance/Coinbase fallbacks), GitHub REST, solana.com & Helius RSS.

⚠️ *Sections served from the previous snapshot due to source errors this run: dev.*

<details><summary>Collection errors this run</summary>

- `dev`: `FetchError('https://api.github.com/repos/solana-foundation/solana-improvement-documents/pulls?state=open&per_page=30 -> HTTP 403')`

</details>
