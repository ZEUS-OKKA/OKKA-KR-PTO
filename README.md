# OKKA QUANT — AI Trading Intelligence

OKKA QUANT is a research-oriented market-structure and chart-analysis engine. Its primary purpose is to interpret OHLCV candles as evolving structures, detect candidate chart patterns, track confirmation/invalidation, and explain alternative scenarios.

## Core principles
- No fabricated market data or predictions.
- Closed-candle signals are distinguished from developing, unconfirmed structures.
- Every pattern has evidence, confirmation conditions, invalidation conditions, and a lifecycle.
- Multi-timeframe context is explicit; conflicting timeframes are reported, not hidden.
- Confidence scores are heuristic until calibrated with out-of-sample backtests.
- No exchange trading or order placement in the initial release.

## Planned modules
1. Data adapters (Binance public market data; read-only).
2. Candle intelligence (OHLCV validation, candle anatomy, clusters).
3. Market structure (swings, higher highs/lows, lower highs/lows, support/resistance zones).
4. Pattern recognition (candlestick and chart patterns).
5. Pattern lifecycle (forming, confirmed, invalidated, transformed).
6. Multi-timeframe confluence and conflict analysis.
7. Scenario engine (bullish, bearish, neutral; triggers and invalidation).
8. Backtesting and calibration.
9. Interactive chart terminal.

## Development status
Stage 0 — repository foundation and data contracts.
No predictive model is considered validated until backtesting and out-of-sample evaluation are implemented.

## Run
Python 3.11+
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
py -m app.main --self-test
```

## Data format
CSV input columns: `timestamp,open,high,low,close,volume`.
Timestamps may be ISO-8601 strings or Unix milliseconds.

## Disclaimer
Research and educational software only. Outputs are analytical scenarios, not guarantees or personalized investment advice.
