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
- **Decision:** Build the initial `OrderBook` using standard C++ containers (`std::map` for descending Bids / ascending Asks, `std::list` for FIFO `PriceLevel` queues, `std::unordered_map` for $O(1)$ order lookup and eager level cleanup) during Milestone 2, verify 100% correctness and determinism, and only introduce pre-allocated object pools and intrusive/flat price-level structures in Milestone 4 backed by Google Benchmark and `perf` measurements.
- **Rationale:** Correctness precedes optimization. Having a clean, verified STL reference implementation provides an oracle to validate functional equivalence and measure exact latency/cache-miss gains.

---

## ADR-003: Single-Threaded Deterministic Core vs. Lock-Based Concurrency

- **Status:** Accepted (Milestone 2 — Weeks 3–4)
- **Source:** [`docs/ADR-003-single-threaded-deterministic-matching.md`](https://github.com/uzansar/martingale/blob/main/docs/ADR-003-single-threaded-deterministic-matching.md)
- **Decision:** Keep the core matching loop single-threaded and deterministic, executing passive-price fills and IOC Market orders with monotonic `SequenceNumber` and `TradeId` counters, while decoupling I/O, journaling persistence, and Python analytics from the matching critical path. Parallelism across independent instruments will only be explored after single-threaded baselines are profiled.
- **Rationale:** Lock contention, mutex syscalls, and thread scheduling jitter dominate tail latency (`P99`/`P99.9`) in matching engines and undermine deterministic replay.
