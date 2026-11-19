# Performance and Benchmarking Log

> **Principle:** Never claim an implementation is high-performance without reproducible benchmark measurements. Every optimization is measured **before** and **after** under controlled Linux Release (`-O3`) builds.

---

## Hardware & Environment Baseline

- **Target OS:** Linux (WSL2 Ubuntu, x86_64)
- **Compilers:** GCC 15.2 / Clang 21.1 (`-std=c++20`)
- **Profiling Stack:** Google Benchmark, Linux `perf`, Valgrind, Heaptrack, ASan/UBSan

---

## Measurements Log

### Milestone 1: Compile-Time Struct Layout & Cache-Line Verification (`static_assert` / GoogleTest)

Verified under both **GCC 15.2.0** and **Clang 21.1.8** (`-std=c++20`):

| Type | `sizeof` | `alignof` | `std::is_trivially_copyable_v` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `Side`, `OrderType`, `OrderStatus` | `1 B` | `1 B` | `true` | Backed by `std::uint8_t` instead of default `int` (`4 B`). |
| `Order` | `48 B` | `8 B` | `true` | Ordered 8B → 4B → 1B; leaves 16B for two 8B prev/next list pointers inside a 64B cache line. |
| `Trade` | `64 B` | `64 B` | `true` | Explicitly `alignas(64)` (`kCacheLineSize`) to prevent cache-line splits in journals/ring buffers. |

### Milestone 4 Baseline (STL OrderBook & MatchingEngine — Issue #15)

Source report: [`docs/benchmark_baseline.md`](https://github.com/uzansar/martingale/blob/main/docs/benchmark_baseline.md) (`GCC 15.2.0 -O3`, 12 × 2496 MHz CPU, `L1d: 48 KiB`, `L2: 1280 KiB`, `L3: 12288 KiB`).

| Benchmark | Throughput | Mean (ns) | P50 (ns) | P90 (ns) | P95 (ns) | P99 (ns) | P99.9 (ns) | Max (ns) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `BM_OrderBook_AddAndCancel` | `19.46 M/s` | `55.99` | `55` | `56` | `56` | `94` | `202` | `613` |
| `BM_MatchingEngine_RestingLimitOrders` | `9.48 M/s` | `97.99` | `89` | `118` | `142` | `204` | `1,639` | `3,332` |
| `BM_MatchingEngine_CrossingLimitOrders` | `8.49 M/s` | `117.63` | `90` | `119` | `131` | `191` | `459` | `24,155` |
| `BM_MatchingEngine_MixedWorkload_10k` | `6.78 M/s` | `157.63` | `107` | `217` | `269` | `804` | `2,910` | `102,784` |

- **Heaptrack (`MixedWorkload_10k`):** `836,635` allocation calls (`2.27M/s`), `54,891` temporary allocations, `2.46 MB` peak heap, `258,816` aligned `operator new` calls (`Trade` vectors / `std::list` / `std::map` / `std::unordered_map`).
- **Callgrind Simulation (`MixedWorkload_10k`):** `26,069,440` instructions, `181,242` D1 misses (`1.6%`), `68,612` LLd misses (`0.6%`), `323,235` branch mispredictions (`8.3%`).
- **`perf stat` Software Counters:** `449.08 msec` task-clock, `0` context switches, `100,238` minor page faults (WSL2 Hyper-V does not expose host hardware PMU counters).

*Before/after comparisons against the Object Pool (`#16`) and Intrusive/Flat OrderBook (`#17`) will be appended next.*

### Planned Metrics Tracked Per Iteration

| Metric | Tool | Milestone |
| :--- | :--- | :--- |
| Struct sizes & cache-line fit (`sizeof(Order)`, `sizeof(Trade)`) | Compile-time `static_assert` | Milestone 1 |
| Throughput (`orders/sec`) | Google Benchmark | Milestone 4 |
| Latency percentiles (`Mean`, `P50`, `P90`, `P95`, `P99`, `P99.9`, `Max`) | Latency histogram harness | Milestone 4 |
| CPU cycles, IPC, L1/LLC cache misses, branch mispredictions | `perf stat` / `perf record` | Milestone 4 |
| Hot-path heap allocations & memory footprint | Heaptrack / Valgrind | Milestone 4 |
