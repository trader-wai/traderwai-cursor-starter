# EMA 20/50 cross backtest

Paste into Cursor's chat in **Agent** mode. Read-only.

```text
Use backtest_strategy (do not calculate it yourself) on NAS100_USD, H1, for the last 30 days:
- Buy when EMA 20 crosses above EMA 50, sell when it crosses below.
- Only trade between 13:30 and 20:00 UTC.
- Stop 1.5 x ATR(14) from entry, target 2R.
Then run the same test with the target at 1R and at 3R.
Compare the three in a small table (trades, win rate, total R, max drawdown) and explain
why a few dozen trades are not enough to conclude anything.
```

Next step: ask the agent to check one losing trade with `get_market_structure` at its entry time to see what the structure looked like.

---

Not financial advice. Trading involves risk. Past results, including backtests, do not guarantee future results.
