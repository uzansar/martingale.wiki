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

*Throughput (`orders/sec`), latency percentiles (`P50`–`P99.9`, `Max`), and `perf` / `Heaptrack` runtime measurements will be populated starting in Milestone 4.*

### Planned Metrics Tracked Per Iteration

| Metric | Tool | Milestone |
| :--- | :--- | :--- |
| Struct sizes & cache-line fit (`sizeof(Order)`, `sizeof(Trade)`) | Compile-time `static_assert` | Milestone 1 |
| Throughput (`orders/sec`) | Google Benchmark | Milestone 4 |
| Latency percentiles (`Mean`, `P50`, `P90`, `P95`, `P99`, `P99.9`, `Max`) | Latency histogram harness | Milestone 4 |
| CPU cycles, IPC, L1/LLC cache misses, branch mispredictions | `perf stat` / `perf record` | Milestone 4 |
| Hot-path heap allocations & memory footprint | Heaptrack / Valgrind | Milestone 4 |
