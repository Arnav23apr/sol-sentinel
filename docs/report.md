# Solana Ecosystem Report

*Generated 2026-12-14 11:54 UTC by [sol-sentinel](https://github.com/Arnav23apr/sol-sentinel) - auto-updating, keyless, Python-stdlib-only.*

## Alerts

- 🟠 **Delinquent stake** (warning): Delinquent stake is 4.8 robust standard deviations above its 7-day baseline: a 269.9% move to 0.25 % from a typical 0.07.

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| TPS (total, 10-min median) | 1.2K |
| TPS (non-vote) | 1.2K |
| Slot time | 216.6 ms |
| Slot | 481M |
| Block height | 459M |
| Epoch | 1114 (35.17% complete, ~16.9h remaining) |
| Lifetime transactions | 571.1B |
| Circulating supply | 594.4M SOL |
| Inflation (annual) | 3.51% |
| AMM write-lock congestion (150-slot window) | 2.00% of slots needed a priority fee (max 1.3M µlam/CU) |
| Node version (RPC) | 4.5.0-rc.1 |

## Validators & decentralization

| Metric | Value |
|---|---|
| Active validators | 635 |
| Delinquent validators | 47 |
| Delinquent stake | 0.25% |
| Total active stake | 413.6M SOL |
| Nakamoto coefficient | 18 |
| Top-5 / Top-10 / Top-20 stake share | 15.52% / 25.02% / 35.70% |
| Commission (stake-weighted, delegatable validators) | 3.87% |
| Stake on private (100% commission) validators | 23.80% |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1i…uBtk` | 16.5M | 3.98% | 0% |
| 2 | `CcaH…oTN1` | 16.4M | 3.95% | 7% |
| 3 | `3N7s…iD5g` | 11.1M | 2.69% | 0% |
| 4 | `51JB…UNAm` | 10.3M | 2.49% | 10% |
| 5 | `8Gbw…F8iD` | 10.0M | 2.41% | 0% |
| 6 | `26pV…3dJx` | 9.0M | 2.17% | 7% |
| 7 | `Catz…Diqb` | 8.9M | 2.14% | 5% |
| 8 | `9QU2…29mF` | 8.1M | 1.95% | 7% |
| 9 | `Dumi…Zk4a` | 6.9M | 1.67% | 0% |
| 10 | `DdCN…v28m` | 6.5M | 1.56% | 5% |

## Market

| Metric | Value |
|---|---|
| SOL price | $57.24 (-0.47% 24h) |
| Market cap | $34.02B (rank #7) |
| 24h volume | $1.72B |
| ATH | $293.31 (-80.49% from ATH) |
| Price source | coingecko |

## DeFi & economic indicators

| Metric | Value |
|---|---|
| TVL | $4.02B |
| Stablecoin supply | $13.04B |
| DEX volume (24h) | $660.61M (-3.44% 1d) |
| App fees (24h, all protocols) | $5.00M |
| Chain fees (24h) | $248.28K |
| Jito MEV tips (24h) | $69.58K |
| **REV - Real Economic Value (24h)** | **$317.85K** (chain fees + MEV tips) |

### Top stablecoins on Solana

| Symbol | $ on Solana | 7d Δ |
|---|---|---|
| USDC | $6.44B | +4.38% |
| USDT | $2.14B | +18.57% |
| USDGO | $1.13B | +17.95% |
| PYUSD | $671.71M | -11.24% |
| SOFID | $613.87M | +102.01% |
| USD1 | $532.36M | -6.69% |
| USDG | $335.11M | -7.59% |
| USDe | $268.17M | -0.23% |

### Top DEXs by 24h volume

| DEX | 24h volume |
|---|---|
| PumpSwap | $117.41M |
| Orca DEX | $115.87M |
| Raydium AMM | $78.38M |
| pump.fun | $77.41M |
| BisonFi | $77.10M |
| Meteora DLMM | $57.58M |
| Axiom | $21.42M |
| Deriverse | $20.71M |

### Top apps by 24h fees

| App | 24h fees |
|---|---|
| PumpSwap | $1.24M |
| pump.fun | $1.00M |
| Axiom | $243.23K |
| Meteora DLMM | $201.89K |
| Collector Crypt | $127.85K |
| Jupiter Perpetual Exchange | $123.45K |
| Sanctum Validator LSTs | $121.53K |
| Huma | $103.80K |

## Activity & tokenized assets

| Metric | Value |
|---|---|
| Activity index: unique fee payers per block (24h sampled avg) | - |
| Unique payers across sampled blocks | - (0 blocks over 24h) |
| xStocks tokenized-equity AUM | - |
| xStocks 24h DEX volume | $13.99M |
| xStocks holder positions | 1.0M (summed per ticker, so one wallet holding several is counted more than once) |
| Total RWA TVL on Solana | $284.85M |

## Program activity and chain health

Chain tip lag: **+0.6 s**, the age of the newest confirmed block's own timestamp against wall clock. It sits at a steady offset rather than accumulating; a rise means confirmations are falling behind.

Throughput and failure rate for major programs, from the last 1,000 signatures on each, timed by slot span. The failure rate is a direct read on user experience and is not published by volume-only dashboards.

| Program | Transactions/min | Failed | Sample window |
|---|---|---|---|
| SPL Token | 49,252 | 23.00% | 1.1 s |
| Pump.fun | 11,454 | 27.60% | 5 s |
| Orca Whirlpools | 3,710 | 31.30% | 16 s |
| Jupiter v6 | 1,280 | 42.50% | 46.4 s |
| Raydium AMM v4 | 650 | 20.20% | 92.3 s |

Median failure rate across the sampled programs: **27.60%** (range 20.20% to 42.50%). A median over five programs, not a chain-wide rate, and it varies widely between them.

Unwithdrawn inflation rewards sitting in the top 8 vote accounts: **1.79K SOL**.

## Exchange and large-holder balances

9.19M SOL ($525.88M) across 6 publicly-attributed accounts.

| Account | Balance (SOL) | Value | Activity | Failed |
|---|---|---|---|---|
| Binance | 9.00M | $515.16M | 0.3/h | 14 |
| Kraken | 46.74K | $2.68M | 235.3/h | 0 |
| Coinbase (2) | 43.18K | $2.47M | 111.9/h | 0 |
| Bybit | 39.40K | $2.26M | 83.6/h | 0 |
| Bitget | 36.17K | $2.07M | 138.4/h | 0 |
| Coinbase | 21.75K | $1.24M | 212.4/h | 0 |

*Balances are re-verified on the chain every run and an account is dropped if it no longer holds a meaningful amount, so a stale label cannot become a false claim. Attribution is best-effort from public sources: Sentinel verifies what an account holds, never who controls it.*

## What moves together

Relationships between metrics, rather than each metric on its own. 14 of 117 tested pairs survive, over 1212 observations.

*Method: Spearman rank correlation of period-over-period changes, with Benjamini-Hochberg false-discovery control at q=0.05 across all pairs tested. Changes are correlated rather than levels, because two series that both drift upward correlate near +1 whatever the real relationship. Rank correlation is used so a single outlier cannot manufacture a result.*

| Relationship | rho | n | p |
|---|---|---|---|
| DeFi TVL moves with xStocks AUM | +0.311 | 753 | 0.0000 |
| DEX volume moves with App fees | +0.309 | 1171 | 0.0000 |
| SOL price moves with DeFi TVL | +0.283 | 1212 | 0.0000 |
| Non-vote TPS moves with AMM write-lock congestion | +0.245 | 1139 | 0.0000 |
| Total TPS moves with AMM write-lock congestion | +0.241 | 1139 | 0.0000 |
| Non-vote TPS moves with Slot time | +0.212 | 1180 | 0.0000 |
| Non-vote TPS moves with Program failure rate | +0.192 | 1161 | 0.0000 |
| Total TPS moves with Program failure rate | +0.191 | 1161 | 0.0000 |
| Total TPS moves with Slot time | +0.184 | 1180 | 0.0000 |
| Slot time moves with AMM write-lock congestion | +0.143 | 1139 | 0.0000 |
| DEX volume moves with REV | +0.139 | 1212 | 0.0000 |
| AMM write-lock congestion moves with Program failure rate | +0.134 | 1139 | 0.0000 |

## Cross-source validation

Quantities that two independent sources can both see, compared against each other. 2 of 2 precise checks agree this run.

| Quantity | Source A | Source B | Gap | Verdict |
|---|---|---|---|---|
| SOL price | coingecko: 57.24 USD | Jupiter (on-chain DEX): 57.16 USD | +0.14% | agree |
| Circulating supply | getSupply (RPC): 594.38M SOL | CoinGecko: 594.38M SOL | -0.00% | agree |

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
