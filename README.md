# TraderWAI Cursor starter

A ready-made Cursor workspace for analysing markets, backtesting rules and managing trades from Cursor's Agent, through the hosted [TraderWAI](https://traderwai.com) MCP server.

<a href="https://cursor.com/install-mcp?name=traderwai&config=eyJ1cmwiOiJodHRwczovL21jcC50cmFkZXJ3YWkuY29tIn0%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add TraderWAI MCP server to Cursor" height="32"></a>

## What it is

- **[`.cursor/mcp.json`](.cursor/mcp.json)**: connects Cursor to `https://mcp.traderwai.com` (remote MCP over Streamable HTTP). No API key and nothing to run locally: you sign in with Google or Microsoft through OAuth.
- **[`.cursor/rules/traderwai-trading.mdc`](.cursor/rules/traderwai-trading.mdc)**: a project rule that keeps the agent careful: demo account first, no order without your explicit confirmation, a stop loss on every order, risk limits respected, backtests only through `backtest_strategy` and an honest explanation of what a backtest can and cannot tell you.
- **[`examples/`](examples/)**: prompts you can paste into the chat.

TraderWAI connects to your own broker account on MetaTrader 4/5, cTrader, TradeLocker, Match-Trader, DXtrade, Capital.com, tastytrade, Binance or Bybit. Charts and market data work without connecting a broker.

## Setup in 3 steps

1. **Get the workspace.** Clone or download this repository and open the folder in Cursor. The project's `.cursor/mcp.json` adds the `traderwai` server. (Alternatively, click **Add to Cursor** above to install it for all your projects.)
2. **Sign in.** Open Cursor Settings → Tools & MCP and click **Connect** next to `traderwai`. A browser window opens: sign in with Google or Microsoft and approve access. A free TraderWAI account is created at that step if you don't have one.
3. **Use Agent mode.** Open the chat, switch to **Agent** and try one of the prompts below. To trade, connect a broker account (a demo account is a good start) at [traderwai.com](https://traderwai.com) or ask the agent to do it.

## Example prompts

**Market structure from candles** (read-only)

> Show me XAU_USD on H4 and then M15. Use get_market_structure for the swings, the last BOS/CHoCH and the live zones, give me the key levels with exact prices and draw them on the chart.

**Backtest a rule** (read-only)

> Backtest with backtest_strategy on EUR_USD for the last 14 days: during London, buy when an M5 candle closes above the Asian range high, stop below the range low, target 1.5R. Show trades, win rate, total R and drawdown, and tell me how much this sample really says.

**Turn it into a conditional order with stop, target and risk sizing**

> Create that rule as a conditional order on my demo account, risking 0.5% of balance per trade, stop below the Asian low, target 1.5R. Check my risk limits first and show me the full plan before creating anything.

**Monitor positions**

> List my open positions on every account (say which are demo and which are live), flag any without a stop loss, and on my gold long add an exit rule: move the stop to break-even at +1R and close it on a bearish M15 CHoCH. Wait for my confirmation.

More in [`examples/`](examples/): [market structure](examples/market-structure.md), [London breakout](examples/london-breakout.md), [EMA cross backtest](examples/ema-cross-backtest.md), [break-even exit](examples/break-even-exit.md).

## Good to know

- Every TraderWAI tool carries MCP annotations (read-only or not, destructive or not), so Cursor can ask before running anything that changes your account. Keep tool approval on for this server. The project rule also tells the agent to show you the plan and wait for your "yes".
- Plans have daily limits on executions, backtests and conditional orders; when a limit is reached the tools return `PLAN_LIMIT`. Details: [traderwai.com/en/pricing](https://traderwai.com/en/pricing).
- Backtests run on TraderWAI's 1-minute market feed, which can differ from your broker's prices, spreads and fills.
- Full tool list and configs for other AI clients: [leonardo-mazzitelli/traderwai-mcp](https://github.com/leonardo-mazzitelli/traderwai-mcp).

## Risk disclaimer

**Not financial advice. Trading involves risk.** Trading leveraged products such as CFDs, forex and futures carries a high risk of losing money. TraderWAI is a technology tool: it does not provide investment advice or manage funds, and analyses, backtests or proposals from the AI are not recommendations. Past results, including backtests, do not guarantee future results.

## License

The content of this starter (rules, configs and example prompts) is released under the [MIT License](LICENSE). The TraderWAI name and logo are trademarks of FLEXIN AGILE LTD and are not covered by this license. The hosted TraderWAI service is proprietary and subject to its [terms](https://traderwai.com/en/terms).
