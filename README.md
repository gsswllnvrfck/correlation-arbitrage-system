# Automated Correlation Arbitrage System

A fully automated trading system that detects and exploits temporary price divergence between spot and futures markets in real time.

---

## Concept

Price dislocations between correlated instruments — spot and perpetual futures — occur constantly due to order flow imbalances, liquidity gaps, and reaction delays. When the spot price moves sharply, the futures price lags. This system detects that lag within seconds and enters a position expecting convergence.

```
Spot:    100.00 → 102.00  (+2.0%)   sharp impulse
Futures: 100.00 → 100.20  (+0.2%)   lags behind
                    ↓
                 Enter long futures
                    ↓
Futures: 101.80  (converges toward spot)
                    ↓
                 Exit with profit
```

The edge is speed and precision — detecting the divergence before the market self-corrects.

---

## Architecture

Three independent services communicate through a message broker on the same server:

```
┌──────────────────┐              ┌───────────────────┐              ┌─────────────────┐
│   Data Stream    │  pub/sub →   │  Signal Engine    │  pub/sub →   │  Trade Engine   │
│                  │              │                   │              │                 │
│  WebSocket feed  │  spot prices │  Spread calc      │  signals     │  Order mgmt     │
│  → broker        │  fut prices  │  Momentum metrics │              │  Position mgmt  │
│                  │              │  Signal scoring   │              │  Risk control   │
└──────────────────┘              └───────────────────┘              └─────────────────┘
```

Each service is independently restartable. All inter-service communication is asynchronous via pub/sub channels with sub-second latency.

---

## Signal Detection

A trade signal is generated when all conditions are satisfied simultaneously:

- Spot price moves **≥ 2%** within a 30-second window
- Futures price reacts to **≤ 50%** of that move (confirmed lag)
- Spread size is within **1.5% — 5.0%** range
- Composite signal score **≥ 45 / 100**

Signals above 5% spread are filtered out — extreme divergence on illiquid instruments is noise, not opportunity.

---

## Scoring Model

Each signal is evaluated across four independent metrics:

| Metric | Weight | Ceiling |
|--------|--------|---------|
| Spread magnitude | 30 pts | 0.5% |
| Price momentum (2 min) | 15 pts | 3.0% |
| Open Interest change | 25 pts | 5.0% |
| Volume surge (2 min) | 30 pts | 200% |

**Total: 100 points.** Only signals scoring ≥ 45 are traded.

---

## Trade Execution

```
Signal passes filters
        ↓
Orderbook depth check — max volume within slippage limit (30% of spread)
        ↓
Leverage set per instrument (capped at 10x)
        ↓
Market open → confirm entry price from live position data
        ↓
Stop Loss placed (Algo conditional order, −1% from entry)
Take Profit placed (Limit order, 50% of spread from entry)
        ↓
Monitor loop every 5 seconds:
  ├── TP / SL filled by exchange
  ├── Spread converged to < 0.3%  →  market close
  └── Price flat for 4 min (±0.5%)  →  market close
```

**Max position size:** $5,000 notional per trade (10x leverage on $500 margin).

---

## Risk Controls

| Control | Parameter |
|---------|-----------|
| Stop Loss | −1.0% from entry |
| Max spread on entry | 5.0% |
| Max slippage | 30% of spread |
| Per-symbol cooldown | 5 min + spread must grow ≥ 3% |
| Instrument blacklist | Configurable |
| Max leverage | 10x (hard cap) |

---

## Performance

Live trading results. All figures are based on real executed trades.

| Period | Trades | Win Rate | Weekly Return |
|--------|--------|----------|---------------|
| Week 1 (live) | 22 | 62% | — *(system calibration)* |
| Week 2 (live) | 16+ | 67% | in progress |

**Projected monthly return: 10% — 20%** on deployed margin capital, based on observed win rate (60–70%), average TP/SL ratio, and trade frequency (~10–15 trades/week).

> Figures represent performance on margin capital at 10x leverage. Past results do not guarantee future performance. Actual returns depend on market conditions and capital size.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11 |
| Concurrency | asyncio |
| Message broker | Redis pub/sub |
| Exchange connectivity | REST API + WebSocket |
| HTTP client | aiohttp |
| Notifications | Telegram Bot API |
| Data format | JSON over pub/sub |

---

## Project Status

**Active** — running live with real capital. Ongoing optimisation of scoring thresholds and entry filters based on accumulated trade data.

---

## Documentation

- [Trading Strategy](docs/strategy.md)
- [System Architecture](docs/architecture.md)

---

*Source code is proprietary and not publicly available.*
