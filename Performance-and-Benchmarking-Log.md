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

### Milestone 4 Optimization Comparison (`ObjectPool` + `FlatOrderBook` — Issues #16 & #17)

Source report: [`docs/benchmark_comparison.md`](https://github.com/uzansar/martingale/blob/main/docs/benchmark_comparison.md)

| Workload | Variant | Throughput | P50 (ns) | P95 (ns) | P99 (ns) | P99.9 (ns) | Max (ns) | Speedup |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Add & Cancel** | STL `OrderBook` | `21.17 M/s` | `57` | `69` | `81` | `91` | `556` | `1.00x` |
| **Add & Cancel** | `FlatOrderBook` + `ObjectPool` | **`86.71 M/s`** | **`29`** | **`30`** | **`40`** | `123` | **`356`** | **`4.10x`** |
| **Resting Limits** | STL `MatchingEngine` | `10.56 M/s` | `62` | `121` | `175` | `828` | `1,668` | `1.00x` |
| **Resting Limits** | `FastMatchingEngine` | **`20.26 M/s`** | **`39`** | **`59`** | **`70`** | **`95`** | **`132`** | **`1.92x`** |
| **Crossing Limits** | STL `MatchingEngine` | `13.02 M/s` | `77` | `136` | `230` | `857` | `1,237` | `1.00x` |
| **Crossing Limits** | `FastMatchingEngine` | **`24.26 M/s`** | **`54`** | **`68`** | **`92`** | **`499`** | **`1,019`** | **`1.86x`** |
| **Mixed 10k Sim** | STL `MatchingEngine` | `7.80 M/s` | `95` | `233` | `801` | `1,789` | `110,160` | `1.00x` |
| **Mixed 10k Sim** | `FastMatchingEngine` | **`11.90 M/s`** | **`62`** | **`126`** | **`774`** | `2,129` | `117,662` | **`1.53x`** |

- **Callgrind Deltas (`MixedWorkload_10k`):** `-27.0%` instructions (`26.07M` → `19.03M`), `-29.8%` data reads (`6.91M` → `4.85M`), `-28.0%` D1 read misses (`107,846` → `77,652`), `-42.7%` branch mispredictions (`323,235` / `8.3%` → `185,326` / `6.5%`), `-85.8%` indirect branch mispredictions (`43,548` / `11.7%` → `6,175` / `4.4%`).
- **Heaptrack Insight:** Zero order-node allocations in `FlatOrderBook`; remaining `operator new` calls (`494,209` in `0.28s`) originate from `OrderResult::trades` (`std::vector<Trade>`) creation/resizing in `BasicMatchingEngine`.

### Tracked Metrics & Verification Summary

| Metric | Tool | Milestone |
| :--- | :--- | :--- |
| Struct sizes & cache-line fit (`sizeof(Order)`, `sizeof(Trade)`) | Compile-time `static_assert` | Milestone 1 |
| Throughput (`orders/sec`) | Google Benchmark | Milestone 4 |
| Latency percentiles (`Mean`, `P50`, `P90`, `P95`, `P99`, `P99.9`, `Max`) | Latency histogram harness | Milestone 4 |
| CPU instructions, cache misses, branch mispredictions | Callgrind / `perf stat` | Milestone 4 |
| Hot-path heap allocations & memory footprint | Heaptrack | Milestone 4 |
| Deterministic replay, sanitizer cleanliness & 25k-order parity stress audit (`64 / 64` C++ + `4 / 4` `pytest`) | GoogleTest + CTest + ASan/UBSan + pytest | Milestones 1–6 |
