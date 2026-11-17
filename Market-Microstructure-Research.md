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
