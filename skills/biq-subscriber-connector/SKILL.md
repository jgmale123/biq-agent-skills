---
name: biq-subscriber-connector
description: Use the Blockchain IQ for Subscribers MCP connector, where a signed-in Core or Analyst member's agent reads the market brief, Liquidation Levels, full coin research, Analytics dashboards, signed prices and the member's own Treasury. Use when the user is a Blockchain IQ subscriber and connects with their own account.
license: MIT
metadata:
  version: 0.1.0
  publisher: Blockchain IQ (GJL Digital Investments, LLC)
  homepage: https://www.blockchainiq.co/connector
---

# Blockchain IQ for Subscribers

A remote MCP connector for paying members. The user signs in with their own Blockchain IQ account (OAuth); the agent then sees what that member's plan includes. It is read-only.

## Connect

1. MCP endpoint: `https://www.blockchainiq.co/api/mcp/member`. It asks the client to sign in (OAuth); a client without a token gets HTTP 401.
2. In Claude, add "Blockchain IQ for Subscribers" from the connector directory and sign in when asked.

## Start every session with

`biq_member_status`: the member's plan, what it includes, and today's allowance of signed price reports. Plan the rest of the work from its answer; do not call a tool the plan does not include.

## What each plan includes

| Plan | Adds |
| --- | --- |
| Free tools (everyone) | Free dashboards, coin figures, indexes of reports, research, Dispatches and API endpoints |
| Core | Market brief, Liquidation Levels, full coin research, a daily allowance of signed price reports, and the member's own Treasury once they turn on agent access in Treasury settings |
| Analyst | Everything in Core plus the Analytics dashboards |

A tool the plan does not include answers with the plan it needs. Tell the user; do not try to get around it.

## Care with Treasury data

Treasury tools return the member's own financial records. Use them only for the member who signed in, only for what they asked, and never copy the figures anywhere else.

The data is market data and analysis, not investment advice. Terms: https://www.blockchainiq.co/terms. Privacy: https://www.blockchainiq.co/privacy
