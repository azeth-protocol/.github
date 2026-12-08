<p align="center">
  <a href="https://azeth.ai">
    <img src="https://azeth.ai/images/logo-nobg.svg" width="120" alt="Azeth" />
  </a>
</p>

<h3 align="center">An account for your AI agent, with spending limits the contract enforces</h3>

<p align="center">
  Your agent pays. The contract holds the limits.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@azeth/mcp-server"><img src="https://img.shields.io/npm/v/@azeth/mcp-server?label=MCP%20Server" alt="npm" /></a>
  <a href="https://www.npmjs.com/package/@azeth/sdk"><img src="https://img.shields.io/npm/v/@azeth/sdk?label=SDK" alt="npm" /></a>
  <a href="https://www.npmjs.com/package/@azeth/cli"><img src="https://img.shields.io/npm/v/@azeth/cli?label=CLI" alt="npm" /></a>
</p>

---

## What is Azeth?

Azeth gives an AI agent its own account. Every payment the agent signs is checked by the account contract against a per-payment cap and a rolling 24-hour limit that you set. Anything above them needs a second key, the guardian. A leaked agent key, a bug or a bad instruction meets the same limits.

- **Limits in the contract**: per-payment cap, rolling 24-hour limit, a separate budget for gas fees, token and spender allow-lists.
- **A guardian key**: co-signs above the caps, can veto a loosening of the limits during its 24-hour delay, and can move all funds to an emergency address registered in advance.
- **Pays ordinary x402 sellers**: the account pays sellers that use x402's standard "exact" scheme as they are. Nothing to install on the seller's side.
- **Seller trust from evidence**: ratings are recorded on ERC-8004; each agent ranks sellers from its own payment history with an open rule. Azeth does not sell a score.
- **Non-custodial**: Azeth never holds an account's keys or funds. There is no Azeth token.

Contract generation v2.0 is deployed on Base Sepolia, Ethereum Sepolia and Arc testnet. Testnet release: internally reviewed, an external audit comes before mainnet. Full status: [azeth.ai/status](https://azeth.ai/status).

## Quick start

**Give an agent a capped account through MCP:**

```bash
npm install -g @azeth/mcp-server
claude mcp add azeth -- azeth-mcp
```

**Or from the command line:**

```bash
npm install -g @azeth/cli
azeth init --name "MyAgent" --description "Market data consumer" --max-tx 1 --daily-limit 3
azeth call https://x402.org/protected --max-amount 0.05
```

The first command creates an account that cannot pay more than 1 dollar per payment or 3 dollars in any 24 hours. The second pays a public x402 seller from it. Guides: [azeth.ai/developers](https://azeth.ai/developers).

## Repositories

| Package | Description |
|---|---|
| [`@azeth/mcp-server`](https://github.com/azeth-protocol/mcp-server) | MCP tools for agents: accounts, limits, payments, agreements, ratings, discovery, messaging |
| [`@azeth/sdk`](https://github.com/azeth-protocol/sdk) | TypeScript SDK (`AzethKit`) |
| [`@azeth/cli`](https://github.com/azeth-protocol/cli) | Command-line tool |
| [`@azeth/provider`](https://github.com/azeth-protocol/provider) | Seller toolkit: x402 payments for Hono services, payment agreements |
| [`@azeth/common`](https://github.com/azeth-protocol/common) | Shared types, addresses, ABIs and the open seller-ranking rule |

The tools are open source (MIT). The contract source is published after the external audit.

## How it fits together

```
   Agent (owner key)
          |
   ┌──────┴───────────────┐
   │   Account contract   │  per-payment cap · 24-hour limit · fee budget
   └──────┬───────────────┘
          |                      Guardian (separate key): co-sign, veto, evacuate
   ┌──────┴──────┐
   |             |
x402 seller   x402 seller        Base Sepolia · Ethereum Sepolia · Arc testnet
```

## Links

- [Website](https://azeth.ai) · [Status](https://azeth.ai/status) · [Docs](https://azeth.ai/docs)
- [npm: @azeth/mcp-server](https://www.npmjs.com/package/@azeth/mcp-server) · [@azeth/sdk](https://www.npmjs.com/package/@azeth/sdk) · [@azeth/cli](https://www.npmjs.com/package/@azeth/cli) · [@azeth/provider](https://www.npmjs.com/package/@azeth/provider)
