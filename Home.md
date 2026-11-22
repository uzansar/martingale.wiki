# Martingale Exchange Wiki

Welcome to the **Martingale Exchange** engineering and quantitative research wiki.

**Martingale Exchange** is a high-performance simulated electronic trading exchange, deterministic C++20 matching engine, synthetic market simulation framework, and Python quantitative research platform.

> **Current Project Status:** **6 / 6 Milestones Completed** (`#1`–`#24` closed) · **`64 / 64` GoogleTest suites** passing under GCC 15 (`-O3`) and Clang 21 (`Debug + ASan/UBSan`) · **`4 / 4` `pytest` dashboard checks** passing · Zero-warning **Doxygen 1.15** HTML docs · Peak **`86.71 M ops/s`** (`29 ns` P50) on `FlatOrderBook` + `ObjectPool` (**`4.10x`** over STL baseline).

---

## Navigation

- **[Architecture Overview](Architecture-Overview)** — System modules, end-to-end data flow, determinism model, and threading design.
- **[Engineering Decision Log (ADRs)](Engineering-Decision-Log-%28ADRs%29)** — Architectural trade-offs (fixed-point integer ticks, baseline STL vs. intrusive/pooled LOB, single-threaded determinism).
- **[Performance and Benchmarking Log](Performance-and-Benchmarking-Log)** — Living record of throughput, latency percentiles (`P50`–`P99.9`, `Max`), memory layout (`sizeof`), and `perf` hardware counter measurements.
- **[Market Microstructure Research](Market-Microstructure-Research)** — Mathematical definitions and experimental findings across synthetic agent simulations.

---

## Live Web App & Deployment

- **Live Deployment:** **[https://martingale-exchange.onrender.com/](https://martingale-exchange.onrender.com/)**
- **Interactive Web Simulator (`python/app.py`):** Streamlit + Polars + Plotly interface executing `martingale_experiments --single-run` live on custom seeds, market maker spreads, momentum flows, and institutional parent orders.
- **Container & Cloud Deployment:** Multi-stage `Dockerfile` paired with `render.yaml` (Render Blueprint free Docker tier, health check `/_stcore/health`, portable to Fly.io, Railway, or Cloud Run).

---

## 12-Week Roadmap

| Milestone | Timeframe | Status | Focus | Issues |
| :--- | :--- | :--- | :--- | :--- |
| **Milestone 1** | Weeks 1–2 | Completed | Foundation, CMake/Ninja Toolchain, GoogleTest, Core Fixed-Point Types | `#1` – `#5` |
| **Milestone 2** | Weeks 3–4 | Completed | Single-Instrument Order Book & Price-Time Priority Matching Engine | `#6` – `#9` |
| **Milestone 3** | Weeks 5–6 | Completed | Multi-Instrument Routing, Order Gateway, Event Journal & Market Data | `#10` – `#13` |
| **Milestone 4** | Weeks 7–8 | Completed | Google Benchmark, Latency/Hardware Profiling (`perf`), Object Pools & Intrusive Queues | `#14` – `#17` |
| **Milestone 5** | Weeks 9–10 | Completed | Seeded Market Simulator & Quantitative Microstructure Analytics | `#18` – `#21` |
| **Milestone 6** | Weeks 11–12 | Completed | Python (`Polars` + `Plotly`) Research Dashboard, Doxygen, ADRs & Final Stress Audit | `#22` – `#24` |
