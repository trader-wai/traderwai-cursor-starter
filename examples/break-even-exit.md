# Monitor positions and add a break-even exit

Paste into Cursor's chat in **Agent** mode. The first prompt is read-only; the second changes your account only after you confirm.

## 1. Check what is open

```text
With TraderWAI, list my broker accounts (say which are demo and which are live),
then show my open positions and pending orders on each: symbol, side, size, entry,
stop loss, take profit and unrealised P/L. Flag any position without a stop loss.
```

## 2. Add exit rules

```text
On my XAU_USD long on the DEMO account, create an exit rule with create_conditional_order:
- move the stop to break-even when price reaches +1R;
- close the position if there is a bearish CHoCH on M15.
Show me the exact rule and wait for my confirmation before creating it.
Afterwards, show it with get_conditional_orders.
```

Exit rules are checked every minute by TraderWAI, even with Cursor closed.

---

Not financial advice. Trading involves risk.
