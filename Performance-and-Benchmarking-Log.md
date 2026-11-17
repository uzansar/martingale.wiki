# Performance and Benchmarking Log

> **Principle:** Never claim an implementation is high-performance without reproducible benchmark measurements. Every optimization is measured **before** and **after** under controlled Linux Release (`-O3`) builds.

---

## Hardware & Environment Baseline

- **Target OS:** Linux (WSL2 Ubuntu, x86_64)
- **Compilers:** GCC 15.2 / Clang 21.1 (`-std=c++20`)
- **Profiling Stack:** Google Benchmark, Linux `perf`, Valgrind, Heaptrack, ASan/UBSan

---

## Measurements Log

*No benchmarks executed yet. Measurements will be populated starting in Milestone 1 (struct `sizeof` / alignment verification) and Milestone 4 (Google Benchmark + `perf` baselines vs. pooled/intrusive optimizations).*

### Planned Metrics Tracked Per Iteration

| Metric | Tool | Milestone |
| :--- | :--- | :--- |
| Struct sizes & cache-line fit (`sizeof(Order)`, `sizeof(Trade)`) | Compile-time `static_assert` | Milestone 1 |
| Throughput (`orders/sec`) | Google Benchmark | Milestone 4 |
| Latency percentiles (`Mean`, `P50`, `P90`, `P95`, `P99`, `P99.9`, `Max`) | Latency histogram harness | Milestone 4 |
| CPU cycles, IPC, L1/LLC cache misses, branch mispredictions | `perf stat` / `perf record` | Milestone 4 |
| Hot-path heap allocations & memory footprint | Heaptrack / Valgrind | Milestone 4 |
