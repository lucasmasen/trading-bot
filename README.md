# PDH/PDL Sweep Reversal (MNQ)

TradingView Pine v6 strategy + alerts for Micro Nasdaq futures.

Setup: previous-day high/low sweep → engulfing reversal candle → break of structure → alert on the BOS close.

- `pdh_pdl_sweep.pine` – the strategy (entries, stops, partials, daily loss limit, VWAP/bias filters, Discord-ready alerts, debug labels)
- `SETUP.md` – alert + Discord webhook setup

Alerts only. No auto-execution, no performance guarantees.
