# System Architecture

## Overview

Three independent microservices communicate asynchronously through Redis pub/sub on the same server. Each service has a single responsibility and can be restarted independently without disrupting the others.

## Services

### Data Stream Service

Connects to exchange WebSocket streams and publishes raw price data to Redis in real time.

- Subscribes to all-market mini-ticker streams for both spot and futures
- Publishes price snapshots once per second per instrument (~2500 symbols)
- Reconnects automatically on connection loss
- No processing — raw data only

**Redis output:**
- `spot:tickers:stream` — all spot prices
- `futures:um:tickers:stream` — all USD-margined futures prices

### Signal Engine

Reads prices, computes metrics, scores signals, and publishes trade opportunities.

**Components:**
- `collector.py` — subscribes to price streams, maintains in-memory state per symbol
- `rest_client.py` — polls REST API every 60s for volume (klines) and every 5min for open interest
- `scorer.py` — computes spread, momentum, volume change, OI change; assigns score
- `signal.py` — applies impulse filter and score threshold; builds signal object
- `publisher.py` — broadcasts signals to Redis and Telegram channel

**Signal format:**
```json
{
  "symbol": "POWRUSDT",
  "spread_pct": -2.47,
  "direction": "long",
  "score": 58.3,
  "signal_type": 1,
  "timestamp": 1783004588.12
}
```

### Trade Engine

Reads signals, applies risk filters, executes orders, and manages open positions.

**Execution flow:**
```
Signal received
  → filter: symbol type, spread range, score, blacklist, cooldown
  → validate: actual spread from live prices
  → check: no existing open positions on exchange
  → set leverage: min(instrument max, 10x)
  → orderbook: find max volume within slippage limit
  → compute qty from position size
  → MARKET open order
  → confirm entry price from live position data
  → place Stop Loss (conditional order)
  → place Take Profit (limit order)
  → monitor loop every 5 seconds
```

## Data Flow

```
Exchange WebSocket
        │
        ▼
┌───────────────────┐
│  Data Stream      │
│                   │
│  spot stream ─────┼──► spot:tickers:stream
│  futures stream ──┼──► futures:um:tickers:stream
└───────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
   ┌──────────────────┐           ┌───────────────────┐
   │  Signal Engine   │           │   Trade Engine    │
   │                  │           │                   │
   │  state (memory)  │           │  reads prices     │
   │  scorer          │           │  reads signals    │
   │  impulse filter ─┼──────────►│  executes orders  │
   │                  │  signals  │  monitors position│
   └──────────────────┘           └───────────────────┘
                                           │
                                           ▼
                                   Exchange REST API
                                   trades.json
                                   Telegram
```

## Concurrency Model

All services use Python `asyncio` — single-threaded event loop, fully non-blocking I/O.

Redis pub/sub uses `get_message()` polling instead of async generators to prevent event loop conflicts on task cancellation. Monitor runs as a separate coroutine on a fixed interval. All exchange API calls use `aiohttp` with per-request connection pooling.

## Failure Handling

| Failure | Behaviour |
|---------|-----------|
| Redis disconnection | Auto-reconnect with 3s backoff |
| SL placement failed | Position closed by market order immediately |
| TP placement failed | SL cancelled, position closed by market order |
| Position not confirmed after open | All orders cancelled, no trade recorded |
| Monitor error | Logged, position state preserved, retry on next interval |
