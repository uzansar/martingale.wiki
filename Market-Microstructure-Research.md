# Market Microstructure Research

This wiki page documents the implemented quantitative models, synthetic market participants, analytical formulas, and Milestone 5 empirical findings driving offline research and Milestone 6 `Polars` + `Plotly` dashboards.

Source report: [`docs/microstructure_experiments.md`](https://github.com/uzansar/martingale/blob/main/docs/microstructure_experiments.md)

---

## Implemented Microstructure Metrics (`MicrostructureAnalyzer`)

Implemented in `include/martingale/research/microstructure_metrics.hpp` and verified across 6 unit/integration tests (`tests/test_microstructure_metrics.cpp`):

1. **Bid-Ask Spread & Mid/Microprice:**
   - Raw spread (ticks): $\text{Ask}_{\text{best}} - \text{Bid}_{\text{best}}$; relative spread (bps): $(\text{Spread} / \text{Mid}) \times 10{,}000$.
   - Volume-weighted BBO microprice: $\frac{P_{\text{bid}} Q_{\text{ask}} + P_{\text{ask}} Q_{\text{bid}}}{Q_{\text{bid}} + Q_{\text{ask}}}$.
2. **Order Book Imbalance (OBI — L1 & Multi-Level L2):**
   $$\text{OBI}_K = \frac{\sum_{i=1}^{K} Q_{\text{bid}, i} - \sum_{i=1}^{K} Q_{\text{ask}, i}}{\sum_{i=1}^{K} Q_{\text{bid}, i} + \sum_{i=1}^{K} Q_{\text{ask}, i}} \in [-1, 1]$$
3. **Volume-Weighted Average Price (VWAP):**
   $$\text{VWAP} = \frac{\sum_i p_i \cdot q_i}{\sum_i q_i}$$
4. **Realized Volatility (bps):** Sample standard deviation of step-to-step BBO mid-price log returns $r_t = \ln(P_t / P_{t-1})$ scaled by $10{,}000$.
5. **Trade Intensity & Order Flow Imbalance (OFI):** Trade count, trades/sec, volume/sec, buy vs. sell aggressor breakdown, and net aggressive order flow imbalance.
6. **Execution Slippage & Market Impact Decomposition:** Side-signed implementation shortfall ($s \in \{+1\ (\text{Buy}), -1\ (\text{Sell})\}$):
   $$\text{Slippage} = s \cdot (P_{\text{exec}} - P_{\text{arrival}}) = \underbrace{s \cdot (P_{\text{post}} - P_{\text{arrival}})}_{\text{Permanent Impact}} + \underbrace{s \cdot (P_{\text{exec}} - P_{\text{post}})}_{\text{Temporary Impact}}$$
7. **Liquidity Depth Distribution:** Mean resting bid/ask quantity and fraction of total top-$K$ book depth at each price level across L2 snapshots.

---

## Implemented Synthetic Participants (`MarketSimulator`)

Orchestrated deterministically via seeded `std::mt19937_64` in `include/martingale/simulator/agents.hpp` and `market_simulator.hpp`:

- **`MarketMakerAgent`:** Quotes a symmetric/skewed multi-level two-sided ladder (`half_spread_ticks`, `num_levels`, `base_quantity`, `level_quantity_step`) around fundamental value with linear inventory risk skew (`inventory_skew_divisor`) and periodic cancel/replace refresh.
- **`RandomTraderAgent`:** Submits Poisson/randomized limit and market orders with configurable side, offset, and quantity distributions to supply baseline noise flow.
- **`MomentumTraderAgent`:** Tracks short-horizon price movement / directional imbalance and submits trend-chasing aggressive flow.
- **`InstitutionalTraderAgent`:** Slices a large parent order (`total_parent_quantity`) into scheduled child orders (`child_slice_quantity`, `start_step`, `execution_interval_steps`) to isolate depth depletion and implementation shortfall.

---

## Exported CSV Datasets (`martingale_experiments --export-dir data/processed`)

Implemented in `src/run_experiments.cpp` with deterministic baseline `seed = 2026`, `total_steps = 500`, `step_duration_ns = 1,000,000` (1 ms/step; 0.50 s simulated horizon):

- `sim_steps.csv` — per-step BBO quotes, mid-price, spread (ticks), `l1_obi`, trade counts, and volume (`35K`).
- `sim_trades.csv` — sequenced execution tape (`141K`).
- `sim_l2_depth.csv` — periodic long-format top-5 L2 order book snapshots (`16K`).
- `experiment_sweeps.csv` — full tabular summary across the 11 parameter-sweep runs below (`2.4K`).

---

## Empirical Sweep Findings (Milestone 5 — Issue #21)

### 1. Institutional Parent Order Size (`total_parent_quantity` Buy order, `child_slice_quantity = max(10, qty / 10)`)

| Parent Qty | Executed Qty | Trades | Total Volume | Mean Spread (bps) | Realized Vol (bps) | Mean L1 OBI | Slippage (bps) | Perm Impact (bps) | Temp Impact (bps) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 100 | 3,169 | 72,623 | 3.22 | 5.42 | -0.0214 | 15.93 | 8.02 | 7.92 |
| 300 | 270 | 3,155 | 72,876 | 3.17 | 5.55 | +0.0019 | 22.13 | 8.02 | 14.11 |
| 750 | 600 | 3,164 | 73,692 | 3.18 | 6.89 | -0.0014 | 25.20 | 13.03 | 12.17 |
| 1500 | 1200 | 3,213 | 74,711 | 3.26 | 6.52 | +0.0282 | 27.65 | -8.02 | 35.67 |

- Execution slippage climbs monotonically (**15.93 → 27.65 bps**, **+73.6%**) as larger child slices consume resting ask depth and drive temporary price pressure (**35.67 bps** at `1,500` parent shares), while single-path terminal mid-price (`step 500`) exhibits late-session fundamental random-walk drift (`-8.02 bps`).

### 2. Market Maker Half-Spread Sensitivity (`half_spread_ticks`)

| Half-Spread (ticks) | Trades | Total Volume | Mean Spread (bps) | Realized Vol (bps) | Mean L1 OBI | Inst Executed | Slippage (bps) | Perm Impact (bps) | Temp Impact (bps) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 3,232 | 78,240 | 2.56 | 5.83 | -0.0368 | 500 | 23.11 | 5.51 | 17.60 |
| 2 | 3,242 | 74,762 | 3.31 | 6.41 | +0.0235 | 450 | 24.51 | 9.02 | 15.49 |
| 4 | 3,186 | 71,003 | 4.27 | 6.69 | -0.0131 | 450 | 21.47 | 9.02 | 12.45 |

- Wider quoting widens realized BBO spread monotonically (**2.56 → 4.27 bps**, **+66.8%**), contracts total volume by **9.2%** (**78,240 → 71,003 shares**), and raises step volatility (**5.83 → 6.69 bps**) via wider bid-ask bounce.

### 3. Momentum Trader Participation (`num_momentum_traders`)

| Momentum Agents | Trades | Total Volume | Volume / sec | Mean Spread (bps) | Realized Vol (bps) | Mean L1 OBI | Inst Slippage (bps) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 2,376 | 51,371 | 102,742 | 2.38 | 1.55 | -0.0054 | 8.63 |
| 1 | 2,679 | 59,422 | 118,844 | 2.64 | 2.50 | +0.0033 | 13.56 |
| 3 | 3,791 | 91,455 | 182,910 | 3.78 | 9.52 | -0.0238 | 24.89 |
| 5 | 4,942 | 127,478 | 254,956 | 4.51 | 10.86 | -0.0611 | 12.57 |

- Scaling momentum agents from `0` to `5` induces **endogenous volatility clustering** (**7.0x** surge in realized volatility: **1.55 → 10.86 bps**), **+148% volume expansion** (**51,371 → 127,478 shares**), and **+89.5% wider effective spreads** (**2.38 → 4.51 bps**) from directional adverse selection.

---

## Interactive `Polars` + `Plotly` Research Dashboard (Milestone 6 — Issue #22)

Implemented in the Python 3 research workspace (`python/`):
- [`python/data_pipeline.py`](https://github.com/uzansar/martingale/blob/main/python/data_pipeline.py) (`MartingaleDataPipeline`): Ingests `sim_steps.csv`, `sim_trades.csv`, `sim_l2_depth.csv`, `experiment_sweeps.csv`, and `benchmarks.json` with `Polars`, computing derived `spread_bps`, `microprice`, `rolling_l1_obi`, `running_vwap`, L2 liquidity distribution, and STL vs. `FlatOrderBook` speedup ratios.
- [`python/dashboard.py`](https://github.com/uzansar/martingale/blob/main/python/dashboard.py) (`create_dashboard_figure`, `export_dashboard_html`): Generates a 6-panel dark-themed interactive Plotly HTML dashboard (`data/processed/martingale_dashboard.html`).
- [`python/test_dashboard.py`](https://github.com/uzansar/martingale/blob/main/python/test_dashboard.py): `pytest` verification suite (`4 / 4` passing) validating Polars feature derivation, microstructure invariants, benchmark speedups, and HTML rendering.
