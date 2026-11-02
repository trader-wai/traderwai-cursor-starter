# London breakout: backtest, then a conditional order

Paste into Cursor's chat in **Agent** mode. Step 1 is read-only; step 2 changes your account only after you confirm.

## 1. Backtest

```text
Backtest on EUR_USD with backtest_strategy over the longest period my plan allows:
- Asian range = 00:00-06:00 UTC.
- Between 07:00 and 10:00 UTC, buy when an M5 candle closes above the Asian high,
  sell when one closes below the Asian low. One trade per day.
- Stop on the other side of the Asian range, target 1.5R. Close any open trade at 16:00 UTC.
Show the number of trades, win rate, total in R, max drawdown and the worst losing streak,
and tell me honestly how much (or how little) this sample says.
```

## 2. Turn it into a conditional order

```text
Create the same rule as a conditional order with create_conditional_order on my DEMO account,
risk 0.5% of balance per trade, stop on the other side of the Asian range, target 1.5R.
Check get_risk_limits first. Show me the full order plan and wait for my "yes" before creating it.
```

---

Not financial advice. Trading involves risk. Past results, including backtests, do not guarantee future results.
