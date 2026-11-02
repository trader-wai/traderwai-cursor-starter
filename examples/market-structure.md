# Market structure from candles

Paste into Cursor's chat in **Agent** mode. Read-only: no account access needed.

```text
Analyse XAU_USD for me.
1. Look at H4 first, then M15, with TraderWAI's chart tools.
2. Use get_market_structure on H4 and on M15 to get the confirmed swings, the last BOS/CHoCH,
   the trend by structure and the live zones (order blocks, FVGs, Fibonacci 0.5-0.618, equal highs/lows).
3. Tell me in plain words where the market is and which levels matter, using exact prices from get_ohlc.
4. Draw the key levels, zones and the last structure break on the M15 chart with draw_chart.
Don't propose any order yet.
```

Variations: change the symbol (`EUR_USD`, `NAS100_USD`, `BTC_USD`) or ask "why did structure flip at 14:00 UTC yesterday?" with a specific `at` time.

---

Not financial advice. Trading involves risk.
