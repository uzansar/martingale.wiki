# Architecture Overview

## End-to-End System Flow

Martingale Exchange separates the latency-sensitive matching core from validation, journaling, market data publication, simulation, and offline quantitative analytics:

```mermaid
flowchart LR
    Sim["Market Simulator\n(Synthetic Agents)"] --> GW["Order Gateway\n(Validation & Routing)"]
    GW --> EJ["Event Journal\n(MTGLJRN1 Log & Replay)"]
    GW --> ME["Matching Engine\n(Price-Time Priority)"]
    ME <--> OB["Order Book\n(STL Baseline / FlatOrderBook + ObjectPool)"]
    ME --> TM["Trade Management\n(64B Cache-Line Trade Records)"]
    ME --> MDP["Market Data Publisher\n(BBO, Trades, L2 Snapshots)"]
    MDP --> QR["MicrostructureAnalyzer & Experiments\n(CSV Exports -> Polars + Plotly)"]
```

---

## Core Modules

1. **Order Gateway** *(Implemented — `include/martingale/gateway/order_gateway.hpp`)*
   - Boundary validation layer verifying instrument registration (`InstrumentId`), order IDs, quantities (`> 0`), limit prices (`> 0`), and enum validity (`RejectReason` diagnostics).
   - Rejects malformed commands and mismatched cancellation requests without mutating matching engine state or advancing sequence numbers.
2. **Matching Engine** *(Implemented — `include/martingale/engine/matching_engine.hpp`)*
   - Templated `BasicMatchingEngine<BookType>` providing `MatchingEngine` (STL baseline `OrderBook`) and `FastMatchingEngine` (`FlatOrderBook`).
   - Executes **Limit**, **Market**, and **Cancel** commands under strict **price-time (FIFO)** priority with isolated multi-instrument routing (`InstrumentId -> BookType`).
   - Single-threaded deterministic core: identical ordered command sequences strictly produce identical trade logs and order book states.
3. **Order Book** *(Implemented — `include/martingale/book/` & `include/martingale/performance/object_pool.hpp`)*
   - Maintains descending Bid price levels, ascending Ask price levels, FIFO order queues at each level, aggregate level quantities, and $O(1)$ order lookup by `OrderId`.
   - **Phase 1 — STL Baseline (`order_book.hpp`, `price_level.hpp`):** `std::map`, `std::list`, and `std::unordered_map` prioritizing reference correctness and clarity.
   - **Phase 2 — Optimized Low-Latency Engine (`flat_order_book.hpp`, `object_pool.hpp`):** Pre-allocated `ObjectPool<IntrusiveOrderNode>` (`64 B` cache-line-aligned intrusive nodes) and contiguous/flat price levels + `direct_lookup_` table eliminating hot-path node allocations (`4.10x` OrderBook throughput improvement).
4. **Core Domain Types & Trade Management** *(Implemented — `include/martingale/core/types.hpp`, `order.hpp`, `trade.hpp`)*
   - Strict fixed-point integer arithmetic (`Price = int64_t` ticks, `Quantity = uint64_t`) and `std::uint8_t`-backed enums.
   - Cache-conscious `Order` (`48 B`) and `alignas(64)` `Trade` (`64 B`) emitting `TradeId`, `InstrumentId`, execution price/quantity, buyer/seller `OrderId`s, timestamp, and monotonic `SequenceNumber`.
5. **Event Journal & Deterministic Replay** *(Implemented — `include/martingale/journal/event_journal.hpp`)*
   - Sequentially records accepted input commands and emitted exchange events (`MTGLJRN1` binary serialization) for deterministic `ReplayEngine` state reconstruction and verification.
6. **Market Data Publisher** *(Implemented — `include/martingale/market_data/market_data_publisher.hpp`)*
   - Decoupled outbound feed constrained via C++20 `OrderBookLike` concept, emitting `OrderAccepted`, `OrderCancelled`, `TradeExecuted`, L1 `BestBidOfferUpdate` deltas (`BboQuote`), and configurable-depth L2 `OrderBookSnapshot` feeds off the critical path.
7. **Market Simulator & Quantitative Research** *(Implemented — `include/martingale/simulator/`, `include/martingale/research/microstructure_metrics.hpp`, `src/run_experiments.cpp`)*
   - Seeded (`std::mt19937_64`) deterministic simulation harness (`MarketSimulator`) orchestrating `MarketMakerAgent`, `RandomTraderAgent`, `MomentumTraderAgent`, and `InstitutionalTraderAgent`.
   - `MicrostructureAnalyzer` computes spreads, L1/multi-level OBI, VWAP, realized volatility, trade intensity, liquidity depth distribution, and permanent/temporary impact, exporting clean CSVs via `martingale_experiments` for Milestone 6 `Polars` + `Plotly` research notebooks.
8. **Performance & Telemetry Harness** *(Implemented — `include/martingale/performance/latency_recorder.hpp`, `benchmarks/bench_matching_engine.cpp`)*
   - Measures throughput (`ops/sec`) and exact nearest-rank tail latencies (`Mean`, `P50`, `P90`, `P95`, `P99`, `P99.9`, `Max`) across Google Benchmark harnesses without perturbing production matching paths.
9. **Live Web Simulator & Cloud Deployment** *(Implemented — `python/app.py`, `Dockerfile`, `render.yaml`)*
   - Decoupled **Streamlit** web frontend (`python/app.py`) executing compiled C++20 `martingale_experiments --single-run` simulations per request into isolated temporary directories, parsing CSVs with `Polars`, and rendering interactive `Plotly` charts across Live Simulation, Milestone 5 Parameter Sweeps, and Engine Benchmark tabs.
   - Multi-stage `Dockerfile` builds native `-O3` C++20 binaries in `ubuntu:24.04` and ships a lightweight `python:3.12-slim` runtime pre-configured for **Render** (`render.yaml`), Fly.io, Railway, or Google Cloud Run.
