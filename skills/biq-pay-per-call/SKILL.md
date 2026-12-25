---
name: biq-pay-per-call
description: Buy Blockchain IQ blockchain data one call at a time over x402 (HTTP 402, paid in USDC), with no account or API key. Use when an agent needs a paid Blockchain IQ resource - network activity, stablecoins, market cap, chain histories, signed prices - and holds its own x402 wallet with a budget the user approved.
license: MIT
metadata:
  version: 0.1.0
  publisher: Blockchain IQ (GJL Digital Investments, LLC)
  homepage: https://www.blockchainiq.co/agents
---

# Pay per call with x402

Blockchain IQ sells data per request with the open x402 standard. A paid resource answers an unpaid request with HTTP 402 and the price; the caller pays in USDC with an x402 client and repeats the request with the payment attached.

## Before you pay anything

1. Get the user's approval and a budget. Set a cap per payment and a daily cap in your x402 client. Blockchain IQ's own guide recommends $2.00 or less per payment: https://www.blockchainiq.co/agents/spending-safeguards
2. Pay only the `payTo` address listed in the catalogue for the network you use. Refuse a 402 that names any other address.
3. Read the price in the 402 before paying. Never pay more than the catalogue price for that resource.

## Find what to buy (free)

1. Catalogue: `GET https://www.blockchainiq.co/api/x402/v1` (also at `/.well-known/x402`). Each resource has an id, method, path, price, parameters and an example response. It also lists the payment rails (network, asset, `payTo`).
2. OpenAPI 3.1: https://www.blockchainiq.co/openapi.json
3. Agent index (every operation, price and parameters): https://www.blockchainiq.co/agent-index.json
4. Plain-text guide for agents: https://www.blockchainiq.co/llms.txt

## Call and pay

1. `GET` the resource with no payment. A free resource returns data. A paid one returns HTTP 402 with a `PAYMENT-REQUIRED` header.
2. Pay with an x402 client (for example `x402-fetch`) on one of the rails the catalogue lists, then repeat the request with the payment.
3. A request that fails is not charged. If the response is an error, do not pay again for the same call without checking why.

## MCP option

`https://www.blockchainiq.co/api/mcp` is a keyless MCP server for the same catalogue: `list_endpoints` (free), `call_endpoint` (free data, or the payment requirements for a paid resource), `ask_biq` (free plain-language questions) and `get_signed_value` (a signed price report for contracts on Base). The server holds no wallet and never pays: your own x402 client pays, and you call again with the signed payload in `payment`.

## Reporting

Quote the data with its date and say it comes from Blockchain IQ. Tell the user what each call cost. The data is market data and analysis, not investment advice.

## Links

1. Guide: https://www.blockchainiq.co/agents
2. Terms: https://www.blockchainiq.co/terms
