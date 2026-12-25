---
name: biq-api-credits
description: Call Blockchain IQ's paid data API with an account API key and prepaid credits instead of a wallet. Use when the user has a Blockchain IQ account and API key, or wants to pay by card in advance rather than per call in USDC.
license: MIT
metadata:
  version: 0.1.0
  publisher: Blockchain IQ (GJL Digital Investments, LLC)
  homepage: https://www.blockchainiq.co/api-credits
---

# API credits

API credits let an account pay for Blockchain IQ API calls from a prepaid balance. 1,000 credits cost $1.00, the same price as paying the call over x402. Credits are bought by card on the API Credits page. A call that fails is not charged.

## Set up (the user does this)

1. Sign in at https://www.blockchainiq.co and create an API key at https://www.blockchainiq.co/dashboard/keys.
2. Add credits at https://www.blockchainiq.co/api-credits
3. Give the agent the key through a secret store or environment variable. Never paste it into a chat, a log or a file that is shared.

## Call

Send the key in the `x-api-key` header, or as `Authorization: Bearer <key>`, on a paid route under `https://www.blockchainiq.co/api/x402/v1/`.

```
curl -H "x-api-key: $BIQ_API_KEY" https://www.blockchainiq.co/api/x402/v1/network/eth
```

Each response carries `x-biq-credits-charged` and `x-biq-credits-balance` headers.

## Which routes take credits

The price sheet lists every route that accepts credits and what each costs: `GET https://www.blockchainiq.co/api/credits/price-sheet` (free, no key). A route that is not on the sheet answers 403 to a key; pay it with x402 instead (see the `biq-pay-per-call` skill).

## Answers to expect

| Status | Meaning | What to do |
| --- | --- | --- |
| 200 | Data returned, credits charged | Report the result and the credits used |
| 401 | The key is unknown or revoked | Ask the user to check the key |
| 402 | Not enough credits; the body gives the credits needed, the balance and where to top up | Tell the user; do not retry |
| 403 | The route is not on the credit price sheet | Use x402, or skip it |
| 4xx/5xx from the data itself | The call failed and the credits were returned | Do not retry the same call blindly |

Check the balance with `GET https://www.blockchainiq.co/api/credits` and the key in the header.

The data is market data and analysis, not investment advice. Terms: https://www.blockchainiq.co/terms
