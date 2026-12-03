# Indian Option MCP

> Case study: Indian Option MCP, a free, open-source MCP server that puts live NSE option chains, Greeks, 34 strategies and IV analysis inside AI assistants.

An options desk for NSE F&O inside your AI assistant: live option chains, Greeks, 34 strategies, open interest and implied against realised volatility, asked for in plain English. Free, open source and with no API key.

[Source on GitHub](https://github.com/devag7/Indian-Option-MCP) [View on npm](https://www.npmjs.com/package/indian-option-mcp)

- **Role**: Design, development and publishing, solo
- **Built**: June 2026, version 1.3 in December 2026
- **Status**: Published on npm
- **Package**: indian-option-mcp
- **Stack**: TypeScript, Node.js, MCP
- **License**: MIT

## The problem

Options traders in India juggle a broker terminal, an analytics platform, a spreadsheet and a Black-Scholes calculator to answer simple questions such as whether NIFTY options are cheap today or where open interest puts support. AI assistants could answer these in one sentence, but they have no reliable way to read Indian derivatives data, and the usual NSE scrapers break after market hours, after an API change or on any network NSE blocks.

## What I built

- **33 tools** for option chains, expiries, Greeks and implied volatility, payoff and probability of profit, position sizing, margin estimates, open interest, max pain, IV rank, futures basis and rollover, and FII and DII positioning.
- **34 ready strategies**, from covered calls to iron condors, priced leg by leg from the live chain with max profit, max loss and breakevens, plus custom multi-leg positions.
- **Four data sources with automatic fallback**: NSE's current option chain API, the legacy API, the live derivatives feed and finally the official end-of-day F&O bhavcopy, so the server always answers and says plainly when data is end of day.
- **Consistent implied volatility after hours**, solved against the put-call parity level implied by the options themselves, because NSE closing prices are 30-minute averages that disagree with the index close on trending days.
- **Current market rules**: Tuesday expiries for NIFTY since September 2025, a verified holiday calendar and the revised index lot sizes, all covered by tests in CI.
- **One-line install** with `npx indian-option-mcp` in Claude, Cursor, VS Code or any MCP client, released to npm with trusted publishing from GitHub Actions.

## Result

The most starred and most forked of my open-source projects, and listed on Glama, the MCP server directory.

---

Canonical page: https://devshipit.com/work/indian-option-mcp/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
