# Architecture Overview

## End-to-End System Flow

Martingale Exchange separates the latency-sensitive matching core from validation, journaling, market data publication, simulation, and offline quantitative analytics:

```mermaid
flowchart LR
    Sim["Market Simulator\n(Synthetic Agents)"] --> GW["Order Gateway\n(Validation & Routing)"]
    GW --> EJ["Event Journal\n(Sequential Log & Replay)"]
    GW --> ME["Matching Engine\n(Price-Time Priority)"]
    ME <--> OB["Order Book\n(Bid/Ask Levels & FIFO Queues)"]
    ME --> TM["Trade Management\n(Execution Records)"]
    ME --> MDP["Market Data Publisher\n(BBO, Trades, L2 Snapshots)"]
    MDP --> QR["Quantitative Research & Dashboard\n(Polars + Plotly Analytics)"]
```

---

## Core Modules

1. **Order Gateway** *(Implemented)*
   - Boundary validation layer verifying instrument identifiers, order IDs, quantities (`> 0`), limit prices (`> 0`), and enum validity (`RejectReason` diagnostics).
   - Rejects malformed commands and mismatched cancellation requests without mutating matching engine state or advancing sequence numbers.
2. **Matching Engine** *(Implemented)*
   - Executes **Limit**, **Market**, and **Cancel** commands under strict **price-time (FIFO)** priority.
   - Single-threaded deterministic core: identical ordered command sequences strictly produce identical trade logs and order book states.
   - Multi-instrument routing (`InstrumentId -> OrderBook`) with isolated per-instrument books and global active `OrderId` tracking.
3. **Order Book**
   - Maintains descending Bid price levels and ascending Ask price levels, FIFO order queues at each level, aggregate level quantities, and an $O(1)$ order lookup registry by `OrderId`.
   - Phase 1 (Milestone 2): Standard STL baseline (`std::map`, `std::list`, `std::unordered_map`) to prioritize correctness.
   - Phase 2 (Milestone 4): Pre-allocated object pools and cache-friendly intrusive/flat structures benchmarked against the STL baseline.
4. **Trade Management**
   - Emits deterministic execution records containing `TradeId`, `InstrumentId`, execution price (in ticks), execution quantity, buyer/seller `OrderId`s, timestamp, and `SequenceNumber`.
5. **Event Journal** *(Implemented)*
   - Sequentially records accepted input commands and emitted exchange events (`MTGLJRN1` binary serialization) for deterministic `ReplayEngine` state reconstruction and verification.
6. **Market Data Publisher** *(Implemented)*
   - Decoupled outbound feed emitting `OrderAccepted`, `OrderCancelled`, `TradeExecuted`, L1 `BestBidOfferUpdate` deltas, and configurable-depth L2 `OrderBookSnapshot` feeds off the critical matching path.
7. **Market Simulator & Quantitative Research**
   - Deterministic seeded simulation harness driving Market Makers, Random/Noise traders, Momentum traders, and Institutional Liquidity Takers.
   - Exports datasets for microstructure metrics and interactive visualization in `Polars` + `Plotly`.
