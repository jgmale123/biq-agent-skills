# Blockchain IQ Agent Skills

Skills that teach an AI agent to use [Blockchain IQ](https://www.blockchainiq.co) blockchain data, analytics and research. Each skill is a folder with a `SKILL.md` file of plain instructions; nothing here holds a key, signs a payment or runs code on its own.

## Skills

| Skill | What it covers | Needs |
| --- | --- | --- |
| [biq-free-data](skills/biq-free-data/SKILL.md) | The free MCP connector: dashboards, BIQ Price, Volume and Market Cap, indexes of reports, research and Dispatches | Nothing |
| [biq-pay-per-call](skills/biq-pay-per-call/SKILL.md) | Buying paid resources per call over x402, with spending caps | The agent's own x402 wallet and a budget the user approved |
| [biq-api-credits](skills/biq-api-credits/SKILL.md) | Paying for API calls from a prepaid credit balance with an account key | A Blockchain IQ account, an API key and credits |
| [biq-subscriber-connector](skills/biq-subscriber-connector/SKILL.md) | The signed-in connector for Core and Analyst members | A Blockchain IQ subscription |

## Install

### Skills CLI

```
npx skills@latest add https://github.com/jgmale123/biq-agent-skills --skill biq-free-data
```

Repeat with the other skill names, or see [skills.sh/docs](https://skills.sh/docs) for options. The CLI copies the instructions only; connect the MCP server yourself (below).

### Claude Code

```
claude plugin marketplace add jgmale123/biq-agent-skills
claude plugin install biq-agent-skills@biq-agent-skills
```

The plugin also configures the free connector.

### Any agent that reads MCP servers

Free connector, no sign-in: `https://www.blockchainiq.co/api/mcp/free`. Pay-per-call catalogue, no sign-in, no wallet held: `https://www.blockchainiq.co/api/mcp`. Subscribers (OAuth sign-in): `https://www.blockchainiq.co/api/mcp/member`.

## Related

1. The Blockchain IQ plug-in in the Claude directory: [jgmale123/blockchain-iq-claude-plugin](https://github.com/jgmale123/blockchain-iq-claude-plugin)
2. Guide for agents and developers: https://www.blockchainiq.co/agents
3. Free data catalogue: https://www.blockchainiq.co/api/x402/v1

Market data and analysis, not investment advice. [Terms](https://www.blockchainiq.co/terms) · [Privacy](https://www.blockchainiq.co/privacy)

## License

[MIT](LICENSE)
