# Martingale Exchange Wiki

Welcome to the **Martingale Exchange** engineering and quantitative research wiki.

**Martingale Exchange** is a high-performance simulated electronic trading exchange, deterministic C++20 matching engine, synthetic market simulation framework, and Python quantitative research platform.

> **Current Project Status:** **5 / 6 Milestones Completed** (`#1`–`#21` closed; `#22`–`#24` open in Milestone 6) · **`62 / 62` GoogleTest suites** passing under GCC 15 (`-O3`) and Clang 21 (`Debug + ASan/UBSan`) · Peak **`86.71 M ops/s`** (`29 ns` P50) on `FlatOrderBook` + `ObjectPool` (**`4.10x`** over STL baseline) and **`24.26 M ops/s`** (`54 ns` P50) on `FastMatchingEngine` crossing limits.

---

## Navigation

- **[Architecture Overview](Architecture-Overview)** — System modules, end-to-end data flow, determinism model, and threading design.
- **[Engineering Decision Log (ADRs)](Engineering-Decision-Log-%28ADRs%29)** — Architectural trade-offs (fixed-point integer ticks, baseline STL vs. intrusive/pooled LOB, single-threaded determinism).
- **[Performance and Benchmarking Log](Performance-and-Benchmarking-Log)** — Living record of throughput, latency percentiles (`P50`–`P99.9`, `Max`), memory layout (`sizeof`), and `perf` hardware counter measurements.
- **[Market Microstructure Research](Market-Microstructure-Research)** — Mathematical definitions and experimental findings across synthetic agent simulations.

---

## 12-Week Roadmap

| Milestone | Timeframe | Status | Focus | Issues |
| :--- | :--- | :--- | :--- | :--- |
| **Milestone 1** | Weeks 1–2 | Completed | Foundation, CMake/Ninja Toolchain, GoogleTest, Core Fixed-Point Types | `#1` – `#5` |
| **Milestone 2** | Weeks 3–4 | Completed | Single-Instrument Order Book & Price-Time Priority Matching Engine | `#6` – `#9` |
| **Milestone 3** | Weeks 5–6 | Completed | Multi-Instrument Routing, Order Gateway, Event Journal & Market Data | `#10` – `#13` |
| **Milestone 4** | Weeks 7–8 | Completed | Google Benchmark, Latency/Hardware Profiling (`perf`), Object Pools & Intrusive Queues | `#14` – `#17` |
| **Milestone 5** | Weeks 9–10 | Completed | Seeded Market Simulator & Quantitative Microstructure Analytics | `#18` – `#21` |
| **Milestone 6** | Weeks 11–12 | In Progress (Next) | Python (`Polars` + `Plotly`) Research Dashboard, Doxygen & Final Audit | `#22` – `#24` |
