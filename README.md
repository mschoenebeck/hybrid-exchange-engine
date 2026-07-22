# Native Hybrid Exchange Engine

> **One market. Three native liquidity models. One deterministic matching algorithm.**

A deterministic C++ exchange engine that combines a traditional limit order book, constant-product AMM liquidity, and concentrated liquidity inside a single market and a single execution path.

The individual liquidity models are established. The distinguishing architecture is how they are integrated: each model remains native, while one matching algorithm moves through price space and consumes the best available liquidity segment by segment.

## Live Implementation

The engine powers the live **CLOAK DEX**:

**[Launch the CLOAK DEX](https://app.cloak.today/advanced)**

The current URL is the direct application route and may change as the CLOAK app evolves.

## Why This Architecture?

Most exchange systems choose one primary liquidity model or separate different models into distinct venues and pools. That fragments liquidity and requires routers or arbitrage to reconcile execution and prices.

This engine instead maintains three native liquidity instruments in one market:

| Liquidity model | Native behavior | Primary benefit |
|---|---|---|
| Limit order book | Discrete liquidity at explicit prices | Exact price and quantity control |
| Constant-product AMM | Continuous full-range curve liquidity | Passive, always-on liquidity |
| Concentrated liquidity | Continuous range-bound curve liquidity | Capital efficiency near active prices |

The models are not projected into a synthetic common representation. Limit orders remain fixed-price rows, constant-product liquidity remains a full-range reserve curve, and concentrated liquidity remains range-bound liquidity expressed in square-root price space.

## How Execution Works

A trade advances through the market one price segment at a time.

For a buy:

```text
current price -> pool segment -> ask row -> pool segment -> ask row -> ...
```

For a sell:

```text
current price -> pool segment -> bid row -> pool segment -> bid row -> ...
```

A segment ends at the nearest relevant boundary:

- the next order-book row;
- the next concentrated-liquidity tick;
- the order's limit price;
- or the point where the taker's remaining input is exhausted.

When constant-product and concentrated liquidity are active in the same segment, the engine does **not** use an arbitrary percentage split. It solves for the allocation that moves both curves to the same terminal marginal price.

That shared terminal price is the mathematical core of the native hybrid matching algorithm.

## Deterministic Financial Arithmetic

Pricing, liquidity movement, fee calculations, square-root prices, and settlement boundaries are executed with deterministic fixed-point integer arithmetic rather than floating point.

The implementation uses [`fp128`](https://github.com/mschoenebeck/fp128), a signed 128-bit decimal fixed-point type designed for reproducible financial calculations with explicit normalization and rounding.

The public `fp128` repository currently contains the complete design and API documentation. Its implementation source is planned for a later release.

## Documentation

- **[Architecture and Mathematical Specification](docs/architecture.md)**  
  Detailed design, formulas, execution behavior, invariants, implementation mapping, and limitations.

- **[Visual Brochure](docs/native-hybrid-exchange-engine-brochure.pdf)**  
  A concise visual introduction to the market-structure problem, the three liquidity models, native integration, and deployment possibilities.

## Current Repository Scope

This is currently a **documentation repository**.

The working C++ implementation exists and powers the live CLOAK DEX, but its source code is proprietary and is not included here. The repository may later be extended with public interfaces, examples, simulations, or selected implementation components under directories such as:

```text
include/
src/
tests/
examples/
```

No source-code license is granted by this repository because the implementation source is not currently published.

## Potential Deployment Models

The core architecture is relevant to several deployment contexts:

- smart-contract DEX infrastructure;
- centralized exchange backends;
- internal liquidity systems;
- market-making infrastructure;
- deterministic exchange simulation and research.

The implementation was originally developed for EOSIO/Antelope smart contracts, while the central market and matching logic was designed as a portable C++ trading core.

## Author

**Matthias Schönebeck**  
Blockchain & DeFi Infrastructure Engineer

I build deterministic trading systems, privacy-preserving protocols, lending infrastructure, and applied cryptography in C++ and Rust.

- GitHub: [@mschoenebeck](https://github.com/mschoenebeck)
- X: [@mschoenebeck1](https://x.com/mschoenebeck1)
- CLOAK: [cloak.today](https://cloak.today)
- Email: [matthias.schoenebeck@gmail.com](mailto:matthias.schoenebeck@gmail.com)

For technical review, integration, licensing, consulting, or collaboration inquiries, contact me directly.

## Documentation Notice

Documentation in this repository is copyright © Matthias Schönebeck. All rights reserved unless explicitly stated otherwise.
