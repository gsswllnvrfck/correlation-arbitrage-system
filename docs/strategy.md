# Trading Strategy

## Core Concept

The strategy exploits temporary price divergence between spot and perpetual futures markets — a phenomenon known as **basis dislocation**. When the spot price moves sharply due to large market orders, news flow, or liquidity imbalances, the futures price often lags behind due to slower market participant reaction and different liquidity pools.

This lag is temporary and self-correcting. Arbitrageurs and market makers continuously close the gap through basis trading. The system's edge lies in detecting the divergence within seconds of the spot impulse — before the futures price has fully caught up.

## Entry Logic

A position is entered when all of the following are true simultaneously:

**Spot impulse confirmed:**
Spot price moves ≥ 2% within a 30-second rolling window. This distinguishes a real impulse from noise.

**Futures lag confirmed:**
Futures price reacts to ≤ 50% of the spot move. If futures has already moved more than half the distance, the opportunity is gone.

**Spread in valid range:**
Spread between 1.5% and 5.0%. Below 1.5% the edge is too thin after slippage. Above 5.0% the divergence is likely driven by a structural issue rather than a temporary lag.

**Signal score ≥ 45:**
Composite score across four metrics must be strong enough to justify the trade.

## Direction

- **Long futures** when spot rises sharply and futures lags (spread negative — futures cheaper than spot)
- **Short futures** when spot falls sharply and futures lags (spread positive — futures more expensive than spot)

## Exit Logic

Four exit conditions, whichever triggers first:

**Take Profit** — Futures reaches the TP price (50% of the spread from entry). Executed as a resting limit order placed immediately after entry.

**Stop Loss** — Futures moves 1% against entry direction. Executed as an algo conditional order on the exchange.

**Convergence** — The spread closes to < 0.3%. The opportunity has materialised even if TP price was not reached. Market close.

**Timeout** — Price stays within ±0.5% of entry for 4 consecutive minutes. The expected convergence did not happen. Market close.

## Risk Factors

- **False impulse:** Spot moves but futures immediately follows with no lag
- **Trend continuation:** Both instruments continue moving in the same direction, hitting stop loss
- **Thin orderbook:** Excessive slippage on entry reduces effective edge
- **Structural dislocation:** Fundamental event causes sustained divergence rather than temporary lag
- **Low volatility periods:** Fewer impulses, lower trade frequency

## Parameter Sensitivity

The most impactful parameters in order:

1. `min_score` — filters low-quality signals, directly improves win rate
2. `max_spread_pct` — eliminates illiquid instrument noise
3. `spot_impulse_min_pct` — controls sensitivity of impulse detection
4. `take_profit_ratio` — balances win rate vs average win size
