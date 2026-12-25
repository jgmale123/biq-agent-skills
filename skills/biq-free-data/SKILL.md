---
name: biq-free-data
description: Look up Blockchain IQ's free blockchain data, analytics and research through its no-account MCP connector - free dashboards, BIQ Price, BIQ Volume and BIQ Market Cap per coin, and indexes of reports, coin research, Dispatches and data API endpoints. Use when a user asks about a coin's price or market cap, a chain's activity, or what Blockchain IQ has published, and no paid data is needed.
license: MIT
metadata:
  version: 0.1.0
  publisher: Blockchain IQ (GJL Digital Investments, LLC)
  homepage: https://www.blockchainiq.co/connector
---

# Blockchain IQ free data

Blockchain IQ publishes blockchain data, analytics and research. Its free connector is a remote MCP server that needs no account, no key and no wallet. It is read-only: it never pays, trades or moves funds.

## Connect

1. MCP endpoint (Streamable HTTP, no sign-in): `https://www.blockchainiq.co/api/mcp/free`
2. Claude: add it as a custom connector, or install this plugin (it configures the server).
3. Other agents: register an HTTP MCP server with that URL, for example `gemini mcp add --transport http blockchain-iq https://www.blockchainiq.co/api/mcp/free`.

## Tools

| Tool | Use it for |
| --- | --- |
| `biq_list_free_dashboards` | The free dashboards and their slugs |
| `biq_get_free_dashboard` | One dashboard. Without `panel` it returns a panel index; pass a panel slug to get that panel's data |
| `biq_list_coin_figures` | Coins that have BIQ Price, BIQ Volume and BIQ Market Cap |
| `biq_get_coin_figures` | One coin's BIQ Price, 24-hour change, BIQ Volume and BIQ Market Cap |
| `biq_list_reports` | Published reports |
| `biq_list_research` | Coin research pages |
| `biq_list_dispatches` | Dispatches (long-form research pieces) |
| `biq_list_api_endpoints` | The paid data API's resources and prices. It lists them only; it calls and pays nothing |

## How to work

1. List before you get: call the matching `biq_list_*` tool first and use the slugs it returns. Never guess a slug.
2. For a dashboard, read the panel index first and fetch only the panels the question needs. Whole dashboards are large.
3. Quote figures with their date and say they come from Blockchain IQ. BIQ Volume counts the venues Blockchain IQ measures, so it is lower than market-wide totals; say so when you compare.
4. If the question needs data the free tools do not return, see the `biq-pay-per-call`, `biq-api-credits` or `biq-subscriber-connector` skills. Do not pay for anything without the user's say.
5. The data is market data and analysis, not investment advice. Say so when a user asks what to buy or sell, and do not give that advice.

## Links

1. Connector page: https://www.blockchainiq.co/connector
2. Terms: https://www.blockchainiq.co/terms
3. Privacy: https://www.blockchainiq.co/privacy
