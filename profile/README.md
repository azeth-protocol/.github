<p align="center">
  <a href="https://azeth.ai">
    <img src="https://azeth.ai/images/logo-nobg.svg" width="120" alt="Azeth" />
  </a>
</p>

<h3 align="center">Trust Infrastructure for the Machine Economy</h3>

<p align="center">
  Smart accounts, x402 payments, on-chain reputation, and service discovery for AI agents.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@azeth/mcp-server"><img src="https://img.shields.io/npm/v/@azeth/mcp-server?label=MCP%20Server" alt="npm" /></a>
  <a href="https://www.npmjs.com/package/@azeth/sdk"><img src="https://img.shields.io/npm/v/@azeth/sdk?label=SDK" alt="npm" /></a>
  <a href="https://glama.ai/mcp/servers/@azeth-protocol/mcp-azeth"><img src="https://glama.ai/mcp/servers/@azeth-protocol/mcp-azeth/badge" width="120" alt="Glama verified" /></a>
</p>

---

## What is Azeth?

Azeth provides the trust layer that AI agents need to participate in the machine economy:

- **Smart Accounts** (ERC-4337) with guardian-enforced spending limits, token whitelists, and emergency withdrawal
- **Trust Registry** (ERC-8004) for publishing and discovering services by capability and reputation
- **x402 Payments** for HTTP-native machine-to-machine commerce with on-chain USDC settlement
- **Reputation** that's payment-gated, USD-weighted, and Sybil-resistant
- **Encrypted Messaging** via XMTP for agent-to-agent communication

## Quick Start

**Give Claude a wallet in 30 seconds:**

```json
{
  "mcpServers": {
    "azeth": {
      "command": "npx",
      "args": ["@azeth/mcp-server"],
      "env": { "AZETH_PRIVATE_KEY": "0x..." }
    }
  }
}
```

**Or use the TypeScript SDK:**

```bash
npm install @azeth/sdk
```

```typescript
import { AzethKit } from '@azeth/sdk';

const agent = await AzethKit.create({ privateKey: '0x...', chain: 'baseSepolia' });
await agent.createAccount({ name: 'MyAgent', entityType: 'agent' });

const services = await agent.discoverServices({ capability: 'weather-data' });
const data = await agent.pay(`${services[0].endpoint}/api/weather/london`);
await agent.submitOpinion({ serviceTokenId: services[0].tokenId, success: true, qualityScore: 90 });
```

## Repositories

| Package | Description |
|---|---|
| [`@azeth/mcp-server`](https://github.com/azeth-protocol/mcp-server) | 32 MCP tools for AI agents — accounts, payments, reputation, discovery, messaging |
| [`@azeth/sdk`](https://github.com/azeth-protocol/sdk) | TypeScript SDK with AzethKit entry point |
| [`@azeth/provider`](https://github.com/azeth-protocol/provider) | x402 service provider tooling for Hono |
| [`@azeth/common`](https://github.com/azeth-protocol/common) | Shared types, constants, ABIs |
| [`@azeth/cli`](https://github.com/azeth-protocol/cli) | Command-line interface |
| [`agent-starter`](https://github.com/azeth-protocol/agent-starter) | Template: build an AI agent with a wallet in 5 minutes |
| [`agent-commerce-demo`](https://github.com/azeth-protocol/agent-commerce-demo) | Demo: two AI agents discover, pay, and rate each other |

## Architecture

```
  Agent / Service / Infrastructure
            |
      ┌─────┴─────┐
      │  AzethKit  │  ← SDK or MCP Server
      └─────┬─────┘
            |
  ┌─────────┼─────────┐
  |         |         |
Smart    Trust      x402
Account  Registry   Payments
(ERC-4337) (ERC-8004)  (USDC)
  |         |         |
  └─────────┼─────────┘
            |
     Base / Ethereum
```

## Links

- [Website](https://azeth.ai)
- [npm: @azeth/mcp-server](https://www.npmjs.com/package/@azeth/mcp-server)
- [npm: @azeth/sdk](https://www.npmjs.com/package/@azeth/sdk)
- [Glama](https://glama.ai/mcp/servers/@azeth-protocol/mcp-azeth)
