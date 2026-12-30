# Indian Option MCP: an NSE option chain MCP server

> The NIFTY, BANKNIFTY and NSE stock option chain in Claude or Cursor, through a free MCP server. Greeks, max pain, IV rank and 34 strategies. No API key.

An MCP server that gives Claude, Cursor or any AI assistant the NIFTY, BANKNIFTY and stock option chain from NSE. Ask for max pain, Greeks, IV rank or a priced iron condor in plain English. Free, with no API key and no broker account.

[Source on GitHub](https://github.com/devag7/Indian-Option-MCP) [View on npm](https://www.npmjs.com/package/indian-option-mcp)

- **Role**: Design, development and publishing, solo
- **Built**: June 2026 to now, version 1.7 in December
- **Status**: Published on npm, MCP Registry and Glama
- **Package**: indian-option-mcp
- **Stack**: TypeScript, Node.js, MCP
- **License**: MIT

![Part of a live NIFTY option chain from Indian Option MCP with ATM IV, realised volatility and India VIX](https://devshipit.com/assets/img/indian-option-mcp-chain.webp)

Part of the live NIFTY chain on 2 December 2026, 10:29 AM IST.

## Install

You need Node.js 20 or newer. For Claude Code:

`claude mcp add indian-options -- npx -y indian-option-mcp`

For Claude Desktop, Cursor, VS Code and other clients, the config to paste is in the [README](https://github.com/devag7/Indian-Option-MCP#readme). Then ask "Show me the NIFTY option chain".

## NSE has its own MCP. It has no option chain.

I checked both of NSE's MCP servers on 30 December 2026.

| What you ask for | NSE's two servers | Indian Option MCP |
| --- | --- | --- |
| Tools | 43 | 36 |
| Share and index prices, gainers, losers | Yes | Spot prices only |
| Option chain, strikes and expiries | No | Yes |
| Greeks and implied volatility | No | Yes |
| Open interest, max pain, PCR | No | Yes |
| Strategy payoffs | No | 34 strategies, plus your own legs |

For cash market prices, use NSE's. For F&O, use this one. They work side by side.

## What it does

- **36 tools** for chains, expiries, Greeks, payoffs, position sizing, margin estimates, open interest, max pain, IV rank, futures basis and rollover, gamma exposure, and FII and DII positions.
- **34 strategies** priced leg by leg from the live chain, with max profit, max loss and breakevens, before and after trading costs such as STT and stamp duty.
- **Your own positions.** Paste an export from Kite, Upstox, Dhan or Angel One and get profit and loss per leg with net Greeks.
- **It answers when NSE blocks you.** The server tries four NSE sources in order. The last is the official end-of-day file, which works from any network, and the reply says when data is end of day.
- **SENSEX and BANKEX** chains from BSE's end-of-day file.
- **Current rules.** Tuesday NIFTY expiries, revised lot sizes and the 2027 holiday list, all covered by tests.

## Before you trade on it

This is a calculator and a data reader, and it is not investment advice. It cannot place orders. The data comes from NSE's public website and can be late, incomplete or blocked, so check the price with your broker.

## Questions

### Does NSE have an MCP server?

Yes, two. They cover the cash market: live share and index prices, gainers and losers, and end-of-day history. When I checked on 30 December 2026, neither had an option chain, open interest or Greeks. Indian Option MCP covers those.

### Do I need a broker account or an API key?

No. It reads NSE's public data. If you have a Zerodha Kite Connect key you can add it as an extra data source, and that is optional.

### How is it different from Zerodha's Kite MCP?

Kite MCP connects an assistant to your Zerodha account. Indian Option MCP works without any account and is built for analysis: IV rank, max pain, gamma exposure, strategy payoffs. You can run both.

### Does it work after market hours?

Yes. When the live NSE pages are closed or blocked, it uses the official end-of-day F&O file from the last session and says so in the answer.

### Which AI assistants does it work with?

Any MCP client: Claude Code, Claude Desktop, Cursor, VS Code and others. It installs from npm with one line.

---

Canonical page: https://devshipit.com/work/indian-option-mcp/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
