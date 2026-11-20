# Engineering Decision Log (ADRs)

This page indexes the major architectural decisions made across the development of Martingale Exchange, including benefits, trade-offs, and rejected alternatives.

---

## ADR-001: Fixed-Point Integer Ticks vs. IEEE-754 Floating-Point Arithmetic

- **Status:** Accepted (Milestone 1 — Weeks 1–2)
- **Source:** [`docs/ADR-001-fixed-point-arithmetic.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-001-fixed-point-arithmetic.md)
- **Decision:** All prices (`Price = int64_t`) and quantities (`Quantity = uint64_t`) inside the matching engine and order book use 64-bit integer arithmetic representing discrete instrument ticks.
- **Rationale:**
  - Avoids IEEE-754 base-2 representation errors (e.g., `0.1 + 0.2 != 0.3`) that break exact equality keys in price-level maps.
  - Guarantees deterministic comparisons across compiler optimization flags (`-O2`, `-O3`) and uses single-cycle integer ALU instructions.
- **Trade-off:** Conversion between human-readable decimal prices and integer ticks must happen strictly at system boundaries (Order Gateway / Market Data / Python analytics).

---

## ADR-002: STL Baseline First vs. Immediate Custom Intrusive Structures

- **Status:** Accepted (Milestone 2 — Weeks 3–4)
- **Source:** [`docs/ADR-002-stl-baseline-order-book.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-002-stl-baseline-order-book.md)
- **Decision:** Build the initial `OrderBook` using standard C++ containers (`std::map` for descending Bids / ascending Asks, `std::list` for FIFO `PriceLevel` queues, `std::unordered_map` for $O(1)$ order lookup and eager level cleanup) during Milestone 2, verify 100% correctness and determinism, and only introduce pre-allocated object pools and intrusive/flat price-level structures in Milestone 4 backed by Google Benchmark and profiling measurements.
- **Rationale:** Correctness precedes optimization. Having a clean, verified STL reference implementation provides an oracle to validate functional equivalence and measure exact latency/cache-miss gains.

---

## ADR-003: Single-Threaded Deterministic Core vs. Lock-Based Concurrency

- **Status:** Accepted (Milestone 2 — Weeks 3–4)
- **Source:** [`docs/ADR-003-single-threaded-deterministic-matching.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-003-single-threaded-deterministic-matching.md)
- **Decision:** Keep the core matching loop single-threaded and deterministic, executing passive-price fills and IOC Market orders with monotonic `SequenceNumber` and `TradeId` counters, while decoupling I/O, journaling persistence, and Python analytics from the matching critical path. Parallelism across independent instruments will only be explored after single-threaded baselines are profiled.
- **Rationale:** Lock contention, mutex syscalls, and thread scheduling jitter dominate tail latency (`P99`/`P99.9`) in matching engines and undermine deterministic replay.

---

## ADR-004: Binary Sequential Event Journal (`MTGLJRN1`) & Deterministic Replay Engine

- **Status:** Accepted (Milestone 3 — Weeks 5–6; formalized in [`docs/ADR-004-binary-event-journal-and-deterministic-replay.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-004-binary-event-journal-and-deterministic-replay.md))
- **Implementation:** `include/martingale/journal/event_journal.hpp`, `include/martingale/market_data/market_data_publisher.hpp`
- **Decision:** Record every validated input command and outbound execution event in an explicit little-endian binary journal (`MTGLJRN1` magic header) alongside a stateless `ReplayEngine`, and constrain `MarketDataPublisher` via the C++20 `OrderBookLike` concept rather than virtual interfaces on book internals.
- **Rationale:** Binary round-trip serialization enables fast, exact post-trade crash recovery and state reconstruction checks, while C++20 concepts allow `MarketDataPublisher` to work seamlessly with both STL `OrderBook` and optimized `FlatOrderBook` zero-overhead.

---

## ADR-005: Pre-Allocated `ObjectPool` & Intrusive `FlatOrderBook` Optimization

- **Status:** Accepted (Milestone 4 — Weeks 7–8; [`docs/ADR-005-object-pool-and-flat-order-book.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-005-object-pool-and-flat-order-book.md))
- **Evidence:** [`docs/benchmark_comparison.md`](https://github.com/uzansar/martingale/blob/main/docs/benchmark_comparison.md)
- **Decision:** Introduce `ObjectPool<IntrusiveOrderNode>` (`64 B` cache-line-aligned intrusive slots) and `FlatOrderBook` (sorted contiguous active price vectors + `direct_lookup_` index table) behind a shared templated `BasicMatchingEngine<BookType>` interface (`MatchingEngine` vs. `FastMatchingEngine`).
- **Measured Impact (`GCC 15.2 -O3`):** Eliminated per-order `std::list` / `std::map` / `std::unordered_map` heap allocations, achieving **`86.71 M ops/sec`** (`29 ns` P50, **`4.10x` speedup**) on `AddAndCancel`, **`24.26 M ops/sec`** (`54 ns` P50, **`1.86x` speedup**) on Crossing Limits, **`-27.0%`** instructions, **`-42.7%`** branch mispredictions, and **`-85.8%`** indirect branch mispredictions in Callgrind.
- **Trade-off:** Higher up-front memory reservation sized for expected peak active order capacity and contiguous price-level scanning when price dispersion grows very wide.

---

## ADR-006: Seeded Event-Driven Market Simulation & Decoupled CSV Analytics Pipeline

- **Status:** Accepted (Milestone 5 — Weeks 9–10; [`docs/ADR-006-seeded-market-simulator-and-decoupled-analytics.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-006-seeded-market-simulator-and-decoupled-analytics.md))
- **Implementation:** `include/martingale/simulator/agents.hpp`, `include/martingale/simulator/market_simulator.hpp`, `include/martingale/research/microstructure_metrics.hpp`, `src/run_experiments.cpp`
- **Decision:** Drive agent-based market experiments synchronously through `OrderGateway` and `MatchingEngine` using an explicit `std::mt19937_64` seed rather than embedding analytics inside matching or runtime code, and export normalized telemetry CSVs (`sim_steps.csv`, `sim_trades.csv`, `sim_l2_depth.csv`, `experiment_sweeps.csv`) computed offline by `MicrostructureAnalyzer`.
- **Rationale:** Guarantees bit-for-bit reproducible research runs across identical seeds, enforces zero-sum inventory/cash-flow conservation across agents, and keeps downstream Python `Polars`/`Plotly` visualization completely decoupled from the C++20 exchange core.
