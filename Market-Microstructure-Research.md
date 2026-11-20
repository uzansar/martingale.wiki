# Market Microstructure Research

This wiki page documents the quantitative models, synthetic agent designs, microstructure metrics, and empirical findings produced in **Milestones 5 & 6**.

---

## Planned Microstructure Metrics

1. **Bid-Ask Spread:** Best Ask minus Best Bid (in discrete ticks and basis points relative to mid-price).
2. **Order Book Imbalance (OBI):**
   $$\text{OBI} = \frac{Q_{\text{bid}} - Q_{\text{ask}}}{Q_{\text{bid}} + Q_{\text{ask}}} \in [-1, 1]$$
   measured at L1 (top-of-book) and aggregated across top-$N$ price levels.
3. **Volume-Weighted Average Price (VWAP):**
   $$\text{VWAP} = \frac{\sum_i p_i \cdot q_i}{\sum_i q_i}$$
4. **Realized Volatility:** Sum of squared log mid-price returns across configurable sampling intervals.
5. **Execution Slippage & Market Impact:** Implementation shortfall relative to arrival mid-price for sliced institutional parent orders, decomposed into temporary and permanent price impact.
6. **Trade Intensity & Liquidity Distribution:** Order/trade arrival rates and resting depth profile across price levels away from BBO.

---

## Planned Synthetic Participants (Milestone 5)

- **Market Makers:** Two-sided quoting with inventory skew and periodic quote cancellation/replacement.
- **Random / Noise Traders:** Poisson-arriving limit and market orders with randomized offsets and sizes.
- **Momentum Traders:** Short-horizon trend followers reacting to recent mid-price/trade imbalance.
- **Institutional Liquidity Takers:** Sliced execution schedules (TWAP/VWAP-style child orders) to study liquidity depletion and price impact.

*Experimental datasets and `Polars` + `Plotly` analyses will be logged here upon completion of Milestone 5.*

---

## Empirical Sweep Findings (Milestone 5 — Issue #21)

Verified deterministic benchmark runs (`seed = 2026`, `total_steps = 500`, `1 ms/step`) from `martingale_experiments` (`src/run_experiments.cpp`) using `MicrostructureAnalyzer` (`include/martingale/research/microstructure_metrics.hpp`):

1. **Institutional Order Size Sweep (`100 -> 300 -> 750 -> 1500` shares, Buy parent order):**
   - Execution slippage increases monotonically across parent size: **15.93 bps -> 22.13 bps -> 25.20 bps -> 27.65 bps** (+73.6% cost increase from 100 to 1,500 shares), driven by deeper book consumption and market maker inventory skew.
   - Instantaneous/temporary price pressure jumps to **35.67 bps** at `1,500` shares (`1,200` executed), while single-seed terminal mid-price (`step 500`) shows sensitivity to late-session fundamental drift (`-8.02 bps`).

2. **Market Maker Half-Spread Sweep (`1 -> 2 -> 4` ticks):**
   - Time-averaged BBO spread widens monotonically from **2.56 bps -> 3.31 bps -> 4.27 bps** (+66.8%).
   - Aggregate market volume contracts monotonically by **9.2%** (**78,240 -> 74,762 -> 71,003 shares**) while realized volatility increases (**5.83 -> 6.41 -> 6.69 bps**) via wider bid-ask bounce.

3. **Momentum Trader Participation Sweep (`0 -> 1 -> 3 -> 5` agents):**
   - Induces endogenous volatility clustering: realized volatility surges **7.0x** (**1.55 bps -> 10.86 bps**), trade count doubles (**2,376 -> 4,942 trades**), and volume jumps **+148%** (**51,371 -> 127,478 shares**).
   - Inside quotes deplete under directional momentum bursts, widening mean realized spread monotonically from **2.38 bps to 4.51 bps** (+89.5%).

See [`docs/microstructure_experiments.md`](https://github.com/uzansar/martingale/blob/main/docs/microstructure_experiments.md) in the main repository for full parameter tables and reproduction commands.
