# Native Hybrid Exchange Engine

## One Market. Three Native Liquidity Models. One Deterministic Matching Algorithm.

This document explains the design and mathematics of a native hybrid trading engine that combines three established liquidity models inside a single market:

1. a traditional limit order book,
2. constant-product pool liquidity,
3. concentrated liquidity.

The individual liquidity models are not new. The point of this engine is the way they are combined: each model remains native, and one deterministic matching algorithm routes execution across all available liquidity.

This is not an external router across separate venues. It is not a system that approximates every liquidity model as synthetic order-book rows. Instead:

- limit orders remain discrete fixed-price liquidity;
- constant-product liquidity remains a continuous full-range curve;
- concentrated liquidity remains continuous range-bound curve liquidity;
- the matching algorithm moves through price space and executes against the best available liquidity segment by segment.

---

## 1. Executive Summary

Professional exchanges traditionally rely on limit order books. Order books are precise, visible, and familiar to market makers, but they require active liquidity providers to quote both sides of the market.

Automated market makers introduced a different model: passive pool liquidity. Constant-product pools provide always-on liquidity, but spread capital across the entire theoretical price range. Concentrated liquidity improves capital efficiency by letting liquidity providers focus capital inside selected price ranges.

Most systems keep these liquidity models separate. A pair may exist as one order-book market, one full-range AMM pool, and one or more concentrated-liquidity pools. Liquidity is then fragmented across venues, and arbitrage or routing logic is required to keep prices aligned.

This engine takes a different approach:

> It combines order-book liquidity, constant-product liquidity, and concentrated liquidity inside the same market and the same deterministic matching algorithm.

A market order moves through price space. Between order-book rows, combined pool liquidity is consumed continuously. When the pool price reaches a book row, the engine can consume the fixed-price liquidity at that row. After the row is exhausted, execution continues through the pool curves.

When both constant-product and concentrated liquidity are active, the engine does not split the order arbitrarily. It solves for the split that moves both active pool curves to the same terminal marginal price.

---

## 2. Prior Art and Design Lineage

This engine builds on established market-structure ideas.

### Limit Order Book

The limit order book is the standard model used by most professional exchanges. It represents liquidity as explicit bids and asks at discrete price levels.

### Constant-Product Liquidity

Constant-product automated market makers were popularized in DeFi by early Uniswap-style pools. Uniswap describes the basic AMM pricing rule as:

```math
x \cdot y = k
```

where $x$ and $y$ are token reserves and $k$ is the invariant. See the official Uniswap documentation on [how Uniswap works](https://developers.uniswap.org/docs/get-started/concepts/how-uniswap-works).

### Concentrated Liquidity

Concentrated liquidity was introduced to mainstream DeFi by Uniswap v3. Uniswap's documentation describes concentrated liquidity as the defining idea of v3: liquidity can be allocated within custom price ranges instead of across the entire price domain. See the official Uniswap documentation on [concentrated liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity) and the [Uniswap v3 whitepaper](https://app.uniswap.org/whitepaper-v3.pdf).

### Hybrid AMM / Order-Book Designs

Some hybrid systems represent AMM liquidity by projecting it into many order-book bids and offers. Bullish, for example, describes its AMM Instructions as generating thousands of individual bids and offers on the Bullish Order Book. See Bullish's official [AMM overview](https://www.bullish.com/amm).

This engine takes a different architectural approach. It does not convert AMM curves into synthetic order-book rows. It keeps each liquidity model native and lets the matching algorithm route across them directly.

The innovation is therefore not claiming to have invented the individual models. The innovation is the native integration of all three models inside one market and one deterministic matching algorithm.

---

## 3. Why Hybrid Liquidity?

Each liquidity model solves a different problem.

### Limit Order Book

A limit order book gives market makers exact control over price and quantity. Liquidity is visible at discrete price levels. This is the traditional model used by most professional exchanges.

Its weakness is that liquidity only exists where orders have been placed. If market makers are absent or cancel their orders, the market can become thin or empty.

### Constant-Product Liquidity

A constant-product pool gives the market always-on liquidity. A trader does not need another trader to be present at the same moment. The pool quotes continuously according to a mathematical curve.

Its weakness is capital inefficiency. Liquidity is spread across the entire theoretical price range.

### Concentrated Liquidity

Concentrated liquidity lets liquidity providers place capital inside specific price ranges. This can create much deeper liquidity around the active trading price.

Its weakness is that liquidity may be inactive outside its configured range.

### Native Combination

The natural solution is not to force these models into one artificial representation. A limit order is not an AMM position. A constant-product curve is not a row in an order book. A concentrated-liquidity position is not the same as a full-range pool.

The natural solution is to keep each model native and let the matching algorithm move through them by price.

---

## 4. What Is Actually New Here?

The individual liquidity models are established. The architecture is the innovation.

Most venues choose one primary liquidity model, or keep multiple models in separate markets. In that case, liquidity fragments and arbitrage or routing logic is needed to reconcile prices.

This engine instead treats all three models as native liquidity inside one market state:

- order-book liquidity is discrete and fixed-price;
- constant-product liquidity is continuous and full-range;
- concentrated liquidity is continuous and range-bound.

The matching algorithm is the unifying layer. It advances through price space, segment by segment, and consumes available liquidity in its native form.

This is a native hybrid market, not a venue aggregator and not a synthetic order projection system.

---

## 5. Liquidity Fragmentation vs Single-Market Liquidity

A common DeFi structure is fragmented by design.

For the same pair, liquidity may exist in multiple places:

```text
BTC/USDT order-book market
BTC/USDT constant-product pool
BTC/USDT concentrated-liquidity pool
BTC/USDT pool with another fee tier
```

Even if all of these markets trade the same pair, they are separate venues or separate pools. Traders and routers must discover where liquidity is best. Arbitrageurs must keep prices aligned.

In this engine, those are not separate venues. They are one market:

```text
BTC/USDT single market
    ├── limit order book
    ├── constant-product liquidity
    └── concentrated liquidity
```

The result is a unified liquidity state. Market makers can use different liquidity instruments without splitting the market into separate execution venues.

---

## 6. Native vs Projected Liquidity

There are two broad ways to build a hybrid market.

### Projected Hybrid Model

In a projected model, AMM liquidity is approximated as many synthetic order-book rows.

```text
AMM curve -> synthetic bids/offers -> order-book execution
```

This can make the exchange look like a pure order book, but the AMM curve has been transformed into another representation.

### Native Hybrid Model

In this engine, liquidity is not forced into one representation.

```text
order book       -> discrete rows
constant product -> full-range curve
concentrated     -> range-bound curve
```

The matching algorithm routes across these native representations directly.

This matters because each model has different natural behavior. Preserving that behavior keeps the system mathematically cleaner and gives liquidity providers more precise instruments.

---

## 7. Market Maker Instruments

The engine gives market makers multiple instruments inside the same market.

| Instrument | What it gives the market maker |
|---|---|
| Limit order | Exact control over price and quantity |
| Constant-product liquidity | Passive full-range liquidity exposure |
| Concentrated liquidity | Capital-efficient liquidity inside selected ranges |

A market maker can choose the instrument that matches the strategy without fragmenting the market.

For example:

- a professional market maker can place exact bid/ask levels;
- a passive liquidity provider can supply always-on full-range liquidity;
- a range-based liquidity provider can concentrate capital near the active market price.

All three liquidity sources participate in the same execution path.

---

## 8. Core Design Principle

The engine treats the market as a combination of discrete and continuous liquidity.

```text
bid rows   <-   continuous combined pool liquidity   ->   ask rows
```

The order book contributes fixed-price liquidity at specific levels. The pools contribute continuous curve liquidity between those levels.

For a buy order:

```text
current price -> pool curve -> next ask row -> pool curve -> next ask row -> ...
```

For a sell order:

```text
current price -> pool curve -> next bid row -> pool curve -> next bid row -> ...
```

Execution is segmented by price boundaries:

- next order-book row,
- next concentrated-liquidity tick,
- the order's limit price,
- full order completion.

Within each segment, the engine consumes the executable liquidity available in that segment. If both pool types are active, the order is split between them so that both pool prices arrive at the same terminal marginal price.

---

## 9. Trade Execution Surface: `buy()` and `sell()`

The matching engine has a deliberately narrow execution surface.

Actual trade execution is expressed through two directional operations:

- `buy()` — spend quote to buy base;
- `sell()` — spend base to receive quote.

That is an important architectural property. The engine does not expose separate execution paths for order-book matching, constant-product swapping, concentrated-liquidity swapping, routing, or tick crossing.

Those are internal consequences of one of the two trade directions.

A buy or sell may internally:

- consume a fixed-price order-book row;
- move through constant-product liquidity;
- move through active concentrated liquidity;
- split input between CP and CL liquidity;
- stop at a limit price;
- stop inside a pool segment because the input amount is exhausted;
- cross a concentrated-liquidity tick;
- continue into the next segment.

But from the matching perspective, the trade still enters through one of two functions: `buy()` or `sell()`.

This keeps the external execution model simple while allowing the internal matching path to remain mathematically rich.

---

## 10. Execution Walkthrough

### Market Buy

A buy order spends quote to buy base.

1. The engine checks whether the best ask is cheaper than or equal to pool execution.
2. If the ask is better, the engine consumes the ask row at its fixed price.
3. If combined pool liquidity is better, the engine moves through the pool curves.
4. While moving through combined pool liquidity, constant-product liquidity and active concentrated liquidity are split so both end at the same terminal marginal price.
5. If the combined pool price reaches the next ask row, pool execution pauses and the ask row becomes executable fixed-price liquidity.
6. If the ask row is exhausted and the order still has remaining quote, execution continues through the pool curves.

### Market Sell

A sell order spends base to receive quote.

1. The engine checks whether the best bid is better than or equal to pool execution.
2. If the bid is better, the engine consumes the bid row at its fixed price.
3. If combined pool liquidity is better, the engine moves through the pool curves downward.
4. While moving through combined pool liquidity, constant-product liquidity and active concentrated liquidity are split so both end at the same terminal marginal price.
5. If the combined pool price reaches the next bid row, pool execution pauses and the bid row becomes executable fixed-price liquidity.
6. If the bid row is exhausted and the order still has remaining base, execution continues through the pool curves.

This creates one continuous execution path through multiple native liquidity models.

---

## 11. Boundary-Driven Matching

The engine does not try to consume all future liquidity in one calculation.

Instead, each order is processed segment by segment. A segment ends at the nearest relevant boundary:

- the next order-book row;
- the next concentrated-liquidity tick;
- the order's limit price;
- the point where the taker's input amount is exhausted.

For each pool segment, the engine first computes the amount of input required to reach the next boundary.

If the taker has enough remaining input, the engine executes the segment, applies the state transition, crosses the boundary if needed, and continues.

If the taker does not have enough remaining input, the engine recomputes the CP / CL split for the smaller executable input amount and stops inside the segment.

This is why the same formulas appear in two contexts:

1. target-boundary execution, where the target boundary price is known;
2. partial-fill execution, where the input amount is known and the terminal price is solved implicitly.

This segment-based approach is what allows discrete order-book liquidity and continuous combined pool liquidity to coexist in the same deterministic matching path.

---

## 12. Terminology and Notation

The formulas use mathematical notation to explain the model. The implementation uses deterministic `fp128` arithmetic and integer asset amounts. The following tables map mathematical symbols to the closest C++ names or expressions.

Some mathematical symbols, such as $P'$, are computed states rather than stored variables. The mapping is therefore intentionally practical: it tells the reader where the concept appears in the implementation, not necessarily that every symbol exists as a named field.

In this document, **combined pool liquidity** means the constant-product pool plus any currently active concentrated liquidity.

The symbols $\Delta q$ and $\Delta b$ mean quote-side and base-side deltas. Whether a delta is input or output depends on the trade direction and on the equation where it appears. In the combined buy split, $\Delta q$ is effective quote input. In the combined sell split, $\Delta b$ is effective base input. In local output formulas, the corresponding delta may instead describe the asset leaving a pool.

| Mathematical notation | Related C++ name / expression | Meaning |
|---:|---|---|
| $q$ | `q` | Quote reserve of the constant-product pool |
| $b$ | `b` | Base reserve of the constant-product pool |
| $k$ | `qb` | Constant-product reserve product, $q b$ |
| $P$ | `pool_price()`, `cl_price()`, `price_u64()` | Price quoted as quote per base; used for current or marginal price comparisons |
| $P'$ | computed from updated reserves / `sqrt_p_new` | Terminal price after one executed segment |
| $P_T$ | `target_price`, then `p` as `fp128` | Target boundary price for the current segment |
| $f$ | `mfp` | Pool fee rate applied to pool liquidity |
| $L$ | `cl_active` | Currently active concentrated liquidity in the current price range |
| $s$ | `cl_sqrt_p` | Current square-root price of concentrated liquidity |
| $s_T$ | `fp128::sqrt(p)` | Target square-root price, $\sqrt{P_T}$ |
| $s'$ | `sqrt_p_new` | New square-root price after a CL segment |
| $u$ | `one_sqrt_p` | Inverse current square-root price, $1/s$ |
| $\Delta q$ | `dq` | Quote-side delta; in the combined buy split this is effective quote input |
| $\Delta b$ | `db` | Base-side delta; in the combined sell split this is effective base input |
| $\Delta q_1$ | `dq_pool` | CP-side quote delta; input on CP buy, output on CP sell |
| $\Delta q_2$ | `dq_cl` | CL-side quote delta; input on CL buy, output on CL sell |
| $\Delta b_1$ | `db_pool` | CP-side base delta; output on CP buy, input on CP sell |
| $\Delta b_2$ | `db_cl` | CL-side base delta; output on CL buy, input on CL sell |

For implementation alignment, several formulas leave the reserve product written as $q b$ instead of replacing it with $k$. This makes the connection to the C++ variable `qb` explicit while keeping the mathematical meaning clear.

Subscript convention:

- subscript $1$ refers to constant-product pool liquidity;
- subscript $2$ refers to concentrated liquidity.

For example:

```math
\Delta q = \Delta q_1 + \Delta q_2
```

means that the total quote amount routed into combined pool liquidity is split between the constant-product pool and the active concentrated-liquidity layer.

---

## 13. Deterministic Arithmetic Layer: `fp128`

The engine does not use floating-point arithmetic for pricing or liquidity math. It uses `fp128`, a deterministic C++ decimal fixed-point type designed for financial applications.

`fp128` is used for:

- reserve ratios;
- price calculations;
- square-root price calculations;
- liquidity movement formulas;
- fee calculations;
- conversion back to integer asset amounts.

The formulas in this document are written as real-number equations. The implementation executes them using deterministic fixed-point integer arithmetic and then normalizes final accounting values back to asset precision.

For details, see the public [`fp128` repository](https://github.com/mschoenebeck/fp128), which currently contains the complete design and API documentation. Its implementation source is planned for a later release.

---

## 14. Liquidity Model 1: Limit Order Book

The limit order book consists of bids and asks at discrete price levels.

A resting ask sells base for quote at a fixed price $P$:

```math
\Delta q = P \Delta b
```

A resting bid buys base for quote at a fixed price $P$:

```math
\Delta b = \frac{\Delta q}{P}
```

Inside a single order-book row, there is no curve slippage. The price is fixed until the row is fully consumed. Once the row is exhausted, the next row becomes the next discrete liquidity boundary.

This is fundamentally different from AMM liquidity. A book row has a fixed price. A pool has a continuously changing marginal price.

---

## 15. Liquidity Model 2: Constant-Product Liquidity

The constant-product pool stores base and quote reserves.

Let:

- $q$ be the quote reserve;
- $b$ be the base reserve;
- $k$ be the reserve product;
- $P$ be the marginal price, quoted as quote per base.

The basic invariant is:

```math
q b = k
```

The pool price is:

```math
P = \frac{q}{b}
```

The implementation uses asymmetric fee injection: the effective swap amount determines output, while the fee-adjusted amount updates the reserve. This preserves deterministic accounting and fee accrual while keeping the swap curve explicit.

In the formulas below, $f$ is the pool fee rate.

---

### 15.1 Constant-Product Buy

A buy means quote enters the pool and base leaves the pool.

Let $\Delta q_1$ be the quote amount routed into the constant-product pool. The base output $\Delta b_1$ is determined by the constant-product relation:

```math
q b = (q + \Delta q_1)(b - \Delta b_1)
```

Solving for base output:

```math
\Delta b_1
=
\frac{b\Delta q_1}{q+\Delta q_1}
```

The quote reserve receives the fee-adjusted amount:

```math
q' = q + (1+f)\Delta q_1
```

The base reserve becomes:

```math
b' = b - \Delta b_1
```

The final constant-product price after the buy is therefore:

```math
P'_{CP,buy}
=
\frac{q + (1+f)\Delta q_1}{b - \Delta b_1}
```

Using the output formula above, this can be written compactly as:

```math
P'_{CP,buy}
=
\frac{(q+\Delta q_1)(q+(1+f)\Delta q_1)}{q b}
```

---

### 15.2 Quote Required to Buy Until a Target Price

During matching, the engine often needs to know how much quote is required to move the constant-product pool to a target boundary price $P_T$. The target may be the next ask row, the next concentrated-liquidity tick, or the order's limit price.

Starting from:

```math
P_T
=
\frac{(q+\Delta q_1)(q+(1+f)\Delta q_1)}{q b}
```

solving for $\Delta q_1$ gives:

```math
\Delta q_1
=
-\frac{q}{2}
\left(
1 + \frac{1}{1+f}
\right)
+
\sqrt{
\left[
\frac{q}{2}
\left(
1 + \frac{1}{1+f}
\right)
\right]^2
-
\frac{q^2 - P_T q b}{1+f}
}
```

The other quadratic root is mathematically present, but the implementation selects the executable root. In code, this corresponds to the `dq_pool` calculation when a buy segment is matched against the constant-product pool up to a target price.

---

### 15.3 Constant-Product Sell

A sell means base enters the pool and quote leaves the pool.

Let $\Delta b_1$ be the base amount routed into the constant-product pool. The quote output $\Delta q_1$ is determined by:

```math
q b = (q - \Delta q_1)(b + \Delta b_1)
```

Solving for quote output:

```math
\Delta q_1
=
\frac{q\Delta b_1}{b+\Delta b_1}
```

The base reserve receives the fee-adjusted amount:

```math
b' = b + (1+f)\Delta b_1
```

The quote reserve becomes:

```math
q' = q - \Delta q_1
```

The final constant-product price after the sell is:

```math
P'_{CP,sell}
=
\frac{q - \Delta q_1}{b + (1+f)\Delta b_1}
```

Using the output formula above, this can be written compactly as:

```math
P'_{CP,sell}
=
\frac{q b}{(b+\Delta b_1)(b+(1+f)\Delta b_1)}
```

---

### 15.4 Base Required to Sell Until a Target Price

For sell-side execution, the engine may need to know how much base input is required to move the constant-product pool down to a target boundary price $P_T$.

Starting from:

```math
P_T
=
\frac{q b}{(b+\Delta b_1)(b+(1+f)\Delta b_1)}
```

solving for $\Delta b_1$ gives:

```math
\Delta b_1
=
-\frac{b}{2}
\left(
1 + \frac{1}{1+f}
\right)
+
\sqrt{
\left[
\frac{b}{2}
\left(
1 + \frac{1}{1+f}
\right)
\right]^2
-
\frac{b^2 - \frac{q b}{P_T}}{1+f}
}
```

The implementation selects the executable root. In code, this corresponds to the `db_pool` calculation when a sell segment is matched against the constant-product pool down to a target price.

---

## 16. Liquidity Model 3: Concentrated Liquidity

Concentrated liquidity is range-bound liquidity. It exists only inside configured price intervals.

The engine represents concentrated liquidity in square-root price space.

Let:

- $P$ be price;
- $s$ be square-root price;
- $L$ be active concentrated liquidity.

The basic relation is:

```math
s = \sqrt{P}
```

and:

```math
P = s^2
```

Within an active price range, quote movement is linear in square-root price, while base movement is linear in inverse square-root price.

---

### 16.1 Concentrated-Liquidity Buy

A buy moves price upward. Quote enters the active concentrated-liquidity range and base leaves it.

Quote input:

```math
\Delta q_2 = L(s' - s)
```

Therefore:

```math
s' = s + \frac{\Delta q_2}{L}
```

Base output:

```math
\Delta b_2
=
L\left(
\frac{1}{s}
-
\frac{1}{s'}
\right)
```

Final concentrated-liquidity price:

```math
P'_{CL,buy}
=
\left(
s + \frac{\Delta q_2}{L}
\right)^2
```

---

### 16.2 Quote Required to Buy Until a Target Price

For a buy segment ending at target boundary price $P_T$, the target square-root price is:

```math
s_T = \sqrt{P_T}
```

For a target-boundary segment, the terminal square-root price $s'$ is known and equals $s_T$. The quote required to move active concentrated liquidity from $s$ to $s_T$ is:

```math
\Delta q_2 = L(s_T - s)
```

and the corresponding base output is:

```math
\Delta b_2
=
L\left(
\frac{1}{s}
-
\frac{1}{s_T}
\right)
```

This is the CL-side counterpart to the constant-product target-price formula. The CP side requires a quadratic because the reserve curve is hyperbolic. The CL side is linear in square-root price within the active range.

---

### 16.3 Concentrated-Liquidity Sell

A sell moves price downward. Base enters the active concentrated-liquidity range and quote leaves it.

Base input:

```math
\Delta b_2
=
L\left(
\frac{1}{s'} - \frac{1}{s}
\right)
```

Therefore:

```math
s'
=
\frac{1}{
\frac{1}{s} + \frac{\Delta b_2}{L}
}
```

Quote output:

```math
\Delta q_2
=
L(s-s')
```

Final concentrated-liquidity price:

```math
P'_{CL,sell}
=
\left(
\frac{1}{
\frac{1}{s} + \frac{\Delta b_2}{L}
}
\right)^2
```

---

### 16.4 Base Required to Sell Until a Target Price

For a sell segment ending at target boundary price $P_T$, the target square-root price is again:

```math
s_T = \sqrt{P_T}
```

For a target-boundary segment, the terminal square-root price $s'$ is known and equals $s_T$. The base required to move active concentrated liquidity from $s$ down to $s_T$ is:

```math
\Delta b_2
=
L\left(
\frac{1}{s_T} - \frac{1}{s}
\right)
```

and the corresponding quote output is:

```math
\Delta q_2 = L(s-s_T)
```

Again, the CL target formula is direct because CL liquidity is linear in inverse square-root price for base movement.

---

## 17. Intuition: Unified Pool Execution

The constant-product pool and concentrated liquidity use different mathematical curves.

The constant-product pool moves hyperbolically through reserve space. Concentrated liquidity moves linearly in square-root price space within an active range.

A naive engine might split an order by percentage, by reserve size, or by liquidity weight. That would be wrong because the two curves would end at different marginal prices.

The correct native approach is:

> Split the order so that both active pool curves end at the same terminal marginal price.

This means:

- if the constant-product pool has more effective depth, it receives more of the order;
- if concentrated liquidity has more active depth, it receives more of the order;
- the split is not hard-coded;
- the split is solved from the price equations.

This is the mathematical core of the matching algorithm.

---

## 18. Combined CP + CL Buy Execution

When both constant-product and concentrated liquidity are active during a buy segment, the quote amount routed into combined pool liquidity is split.

The formulas in this section assume that active concentrated liquidity exists in the current segment, so $L > 0$, and that the quadratic is non-degenerate. If concentrated liquidity is inactive, execution falls back to the constant-product-only formulas. If no executable root exists inside the valid interval, the segment is not executable in this combined form.

```math
\Delta q = \Delta q_1 + \Delta q_2
```

where $\Delta q_1$ is routed into the constant-product pool and $\Delta q_2$ is routed into concentrated liquidity.

The terminal prices must match:

```math
P'_{CP,buy} = P'_{CL,buy}
```

Substituting the final-price formulas:

```math
\frac{(q+\Delta q_1)(q+(1+f)\Delta q_1)}{q b}
=
\left(
s + \frac{\Delta q-\Delta q_1}{L}
\right)^2
```

This equation is solved for $\Delta q_1$. The result is a quadratic.

Define:

```math
A = \frac{q b}{L^2} - (1+f)
```

```math
B =
2\Delta q\frac{q b}{L^2}
+
2s\frac{q b}{L}
+
q(2+f)
```

```math
C =
\Delta q^2\frac{q b}{L^2}
+
2\Delta q s\frac{q b}{L}
+
s^2 q b
-
q^2
```

The coefficients are written so that the quadratic has the implementation-friendly form:

```math
A\Delta q_1^2 - B\Delta q_1 + C = 0
```

Then:

```math
\Delta q_1
=
\frac{B}{2A}
\pm
\sqrt{
\left(
\frac{B}{2A}
\right)^2
-
\frac{C}{A}
}
```

The implementation selects the root satisfying:

```math
0 \leq \Delta q_1 \leq \Delta q
```

Then:

```math
\Delta q_2 = \Delta q - \Delta q_1
```

| Mathematical notation | Related C++ name / expression | Meaning |
|---:|---|---|
| $\Delta q$ | `dq` | Total effective quote input routed into combined pool liquidity during the buy segment |
| $\Delta q_1$ | `dq_pool` | Quote input routed into the constant-product pool |
| $\Delta q_2$ | `dq_cl` | Quote input routed into active concentrated liquidity |
| $s'$ | `sqrt_p_new` | New CL square-root price after the segment |

Once the split is known, the engine applies the CP reserve update and the CL square-root price update.

---

## 19. Combined CP + CL Sell Execution

When both constant-product and concentrated liquidity are active during a sell segment, the base amount routed into combined pool liquidity is split.

The formulas in this section assume that active concentrated liquidity exists in the current segment, so $L > 0$, and that the quadratic is non-degenerate. If concentrated liquidity is inactive, execution falls back to the constant-product-only formulas. If no executable root exists inside the valid interval, the segment is not executable in this combined form.

```math
\Delta b = \Delta b_1 + \Delta b_2
```

where $\Delta b_1$ is routed into the constant-product pool and $\Delta b_2$ is routed into concentrated liquidity.

Let:

```math
u = \frac{1}{s}
```

The terminal prices must match:

```math
P'_{CP,sell} = P'_{CL,sell}
```

Substituting the final-price formulas:

```math
\frac{q b}{(b+\Delta b_1)(b+(1+f)\Delta b_1)}
=
\left(
\frac{1}{
u + \frac{\Delta b-\Delta b_1}{L}}
\right)^2
```

This equation is solved for $\Delta b_1$. The result is again a quadratic.

Define:

```math
A = \frac{q b}{L^2} - (1+f)
```

```math
B =
2\Delta b\frac{q b}{L^2}
+
2u\frac{q b}{L}
+
b(2+f)
```

```math
C =
\Delta b^2\frac{q b}{L^2}
+
2\Delta b u\frac{q b}{L}
+
u^2 q b
-
b^2
```

The coefficients are written so that the quadratic has the implementation-friendly form:

```math
A\Delta b_1^2 - B\Delta b_1 + C = 0
```

Then:

```math
\Delta b_1
=
\frac{B}{2A}
\pm
\sqrt{
\left(
\frac{B}{2A}
\right)^2
-
\frac{C}{A}
}
```

The implementation selects the root satisfying:

```math
0 \leq \Delta b_1 \leq \Delta b
```

Then:

```math
\Delta b_2 = \Delta b - \Delta b_1
```

| Mathematical notation | Related C++ name / expression | Meaning |
|---:|---|---|
| $\Delta b$ | `db` | Total effective base input routed into combined pool liquidity during the sell segment |
| $\Delta b_1$ | `db_pool` | Base input routed into the constant-product pool |
| $\Delta b_2$ | `db_cl` | Base input routed into active concentrated liquidity |
| $u$ | `one_sqrt_p` | Inverse current square-root price, $1/s$ |
| $s'$ | `sqrt_p_new` | New CL square-root price after the segment |

Once the split is known, the engine applies the CP reserve update and the CL square-root price update.

---

## 20. Interaction with Order-Book Rows

Pool execution is continuous, but the order book is discrete.

For a buy order, the engine compares pool execution against the next ask row. It routes into the pools until one of the following happens:

- the order is fully filled;
- the order limit price is reached;
- the next CL tick is reached;
- the pool price reaches the next ask row.

If the pool reaches the ask row, the engine consumes that row at its fixed price. There is no curve slippage while consuming the row itself. If the row is exhausted and the taker still has remaining input, execution continues through the pool curves again.

For a sell order, the same logic applies in the opposite direction against bid rows.

This produces a market structure where order-book liquidity and combined pool liquidity are not separate venues. They are both part of the same price path.

---

## 21. Tick Boundaries and Active Concentrated Liquidity

Concentrated liquidity is active only inside configured price ranges.

The engine stores tick boundaries and liquidity deltas. When price crosses a tick, active liquidity $L$ changes.

Conceptually:

```text
price enters range  -> active liquidity increases
price exits range   -> active liquidity decreases
```

The matching algorithm treats tick boundaries as execution segment boundaries. When a segment reaches a tick, the engine updates active liquidity before continuing into the next segment.

The constant-product pool is intended to exist for every market as the base continuous liquidity layer. Markets are seeded with constant-product liquidity, and part of that liquidity is intended to remain locked. This ensures the market always has a defined pool price and at least minimal continuous liquidity, even when there is no active concentrated liquidity or order-book depth.

This invariant guarantees price continuity, not necessarily deep liquidity. A market with minimal locked liquidity can still be thin.

---

## 22. Fees and Gross vs Effective Input

The formulas above use $f$ for the pool fee rate.

The implementation distinguishes between:

- pool fee / maker fee for liquidity providers;
- platform fee;
- gross taker input;
- effective curve input.

For the combined split formulas, $\Delta q$ represents effective quote input on the buy side, and $\Delta b$ represents effective base input on the sell side, after gross taker input has been converted into curve input. In the local CP and CL formulas, the same delta notation is used for the corresponding input or output amount stated in that section.

From the taker's perspective, fees increase the total amount paid. From the pool's perspective, the effective swap amount determines output, while the fee-adjusted amount updates reserves or fee growth.

This is why the CP buy formula uses both:

```math
q + \Delta q_1
```

for the swap-output curve, and:

```math
q + (1+f)\Delta q_1
```

for the fee-adjusted reserve movement.

The same pattern appears symmetrically on the sell side with base input.

---

## 23. Determinism, Rounding, and Integer Accounting

The formulas in this document describe the mathematical model. The implementation executes the model using deterministic fixed-point arithmetic.

Final accounting values are normalized back to asset precision. This matters because real financial balances are integer amounts at a defined precision, not symbolic real numbers.

The arithmetic layer ensures:

- deterministic execution;
- explicit rounding;
- bounded integer behavior;
- reproducible results;
- compatibility with 64-bit asset amounts.

Rounding is not merely a technical detail. It is part of financial behavior. The implementation therefore uses explicit rounding modes when converting high-precision intermediate values back into asset amounts.

---

## 24. Implementation Overview

The implementation is centered around the `Market` type.

Important structures:

- `Market` — complete market state;
- `Order` — order-book order;
- `CLEntry` — concentrated-liquidity tick entry;
- `Tick` — trade history entry.

Important market fields:

- `amount_base` — CP base reserve;
- `amount_quote` — CP quote reserve;
- `bid` — bid-side order book;
- `ask` — ask-side order book;
- `cl` — concentrated-liquidity tick map;
- `cl_active` — active concentrated liquidity $L$;
- `cl_sqrt_p` — current CL square-root price $s$;
- `cl_amount_base` — CL base accounting;
- `cl_amount_quote` — CL quote accounting.

Important execution functions:

- `buy()` — buy base with quote;
- `sell()` — sell base for quote.

Supporting preview functions:

- `cost_of_available_buy_liquidity()` — simulate buy-side available liquidity up to a target price;
- `cost_of_available_sell_liquidity()` — simulate sell-side available liquidity down to a target price.

The `buy()` and `sell()` methods implement the hybrid matching algorithm. They decide segment by segment whether execution should consume an order-book row, move through combined pool liquidity, cross a concentrated-liquidity tick, stop at the order limit price, or stop inside a segment because the taker's input amount is exhausted.

The preview functions mirror the matching path for quoting and liquidity inspection, but the actual trade execution surface remains directional: buy or sell.

---

## 25. Invariants and Guarantees

The intended market design relies on the following invariants:

- constant-product liquidity exists as the base continuous liquidity layer;
- order-book rows provide discrete fixed-price liquidity;
- concentrated liquidity is active only inside configured price ranges;
- active CP and CL liquidity is advanced toward a shared terminal marginal price during combined pool execution;
- execution is segmented at order-book rows and CL tick boundaries;
- all calculations are deterministic and use fixed-point arithmetic;
- final asset accounting is performed in integer asset amounts.

The engine is designed to consume better-priced liquidity before worse-priced liquidity, subject to deterministic rounding and segment boundaries.

The key guarantee is not that liquidity is infinite. The key guarantee is that available liquidity models are combined inside one deterministic execution path rather than fragmented into separate markets.

---

## 26. Practical Notes and Limitations

This engine is mathematical and deterministic, but it is still a bounded financial system.

Important practical notes:

- liquidity depth still matters;
- locked seed liquidity guarantees a defined price, not deep liquidity;
- concentrated liquidity may be inactive outside configured ranges;
- order books may be thin or empty;
- tick boundaries create discrete liquidity changes;
- formulas are executed through fixed-point integer arithmetic, not symbolic real numbers;
- final settlement amounts are normalized to asset precision;
- rounding behavior is explicit and economically relevant.

These limitations are not design flaws. They are the natural boundaries of deterministic financial execution.

---

## 27. Summary

The engine combines three liquidity models in one market:

1. a limit order book for discrete fixed-price liquidity;
2. a constant-product pool for always-on continuous liquidity;
3. concentrated liquidity for capital-efficient range-bound liquidity.

The matching algorithm moves through price space. Between book rows, combined pool liquidity is consumed continuously. At book rows, fixed-price liquidity is consumed discretely. At CL ticks, active concentrated liquidity changes.

When both pool models are active, the engine solves for the input split that moves both curves to the same terminal marginal price. This preserves the native behavior of each liquidity model while allowing them to operate as one unified market.

Actual trade execution is intentionally simple at the surface: buy or sell. The sophistication is inside the deterministic matching path.

> One market. Three native liquidity models. One deterministic matching algorithm.

---

## Author

**Matthias Schönebeck**

Original C++ implementation and technical documentation.

This work was designed and implemented as part of a broader effort to build deterministic, mathematically explicit financial infrastructure in C++. The focus is on predictable execution, transparent arithmetic, and market logic that can be inspected, replayed, and reasoned about from both a software-engineering and financial-mathematics perspective.

---

## References

- [Uniswap Documentation: How Uniswap Works](https://developers.uniswap.org/docs/get-started/concepts/how-uniswap-works)
- [Uniswap Documentation: Concentrated Liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity)
- [Uniswap v3 Whitepaper](https://app.uniswap.org/whitepaper-v3.pdf)
- [Bullish AMM Overview](https://www.bullish.com/amm)
