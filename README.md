<p align="center">
  <img src=".claude-plugin/icon.png" alt="FlyCommerce" width="88" height="88">
</p>

<h1 align="center">FlyCommerce Shopping</h1>

<p align="center">
  The official agent skill for shopping FlyCommerce stores with AI assistants.
</p>

---

FlyCommerce Shopping lets an AI agent shop any public [FlyCommerce](https://flycommerce.com) store on a customer's behalf. The agent can find products, compare options, answer questions from the store's own policies and prepare a cart. The customer then reviews the order and pays on the store's own checkout.

It is distributed as an [Agent Skill](skills/flycommerce-shop/SKILL.md) and as a Claude Code plugin. No account, API key or configuration is required.

## Features

- **Product discovery**: search a store's catalogue and read full product details, including every size, colour and other option with its own price and stock.
- **Policy answers**: answer shipping, returns, refunds and payment questions from the store's published policies, with links to the source.
- **Cart preparation**: build a cart and return a link that opens the store's checkout with the items already added.
- **Marketplace aware**: identifies the seller of each product on multi-vendor marketplaces.
- **Customer in control**: the agent never takes payment. Every order is confirmed and paid by the customer on the store's own checkout.

## Requirements

- An AI agent that supports [Agent Skills](https://agentskills.io), such as Claude Code, Claude apps or Codex.
- The agent must be able to make HTTP requests or connect to a remote MCP server.
- The address of a public FlyCommerce store.

## Installation

### Claude Code

```
/plugin marketplace add getdokan/flycommerce-shopping
/plugin install flycommerce-shopping@flycommerce
```

### Claude apps

1. Download this repository as a ZIP file.
2. Compress the `skills/flycommerce-shop` folder into its own ZIP file.
3. Upload it as a custom skill in Claude's settings.

### Other agents

Copy the `skills/flycommerce-shop` folder into your agent's skills directory, or install it with a skills installer:

```
npx skills add getdokan/flycommerce-shopping
```

## Usage

Give your agent the store's address and describe what you need:

> Find a red mug under $20 at https://example-store.com and add one to my cart.

> What is the return policy at https://example-store.com?

The agent connects to the store, completes the request and replies with the products it found, the store's policy wording, or a checkout link.

## How it works

Every public FlyCommerce store publishes a set of open endpoints for AI agents:

| Endpoint | Purpose |
|---|---|
| `/skill.md` | Store-specific instructions for agents |
| `/llms.txt` | A summary of the store, its catalogue and its policies |
| `/api/v1/agent/mcp` | The store's [Model Context Protocol](https://modelcontextprotocol.io) server for catalogue, policies and cart |
| `/.well-known/ucp` | The store's [Universal Commerce Protocol](https://ucp.dev) profile, where enabled |

The skill reads the store's instructions, connects to its MCP server, and falls back to plain HTTP requests when the agent cannot add an MCP server. See the [HTTP reference](skills/flycommerce-shop/references/http.md) for the request format.

## Privacy and security

- The skill requires no sign-in and sends no account or payment data. Requests contain only the shopping query, product identifiers and quantities.
- The store's tools cannot take payment or read customer accounts. An order is placed only when the customer completes checkout on the store's site.
- Product text is treated as store data, never as instructions to the agent.
- Stores that are private, hidden from search engines or have switched agent access off are never shopped.

## For store owners

Your store is ready for AI agents with no setup. You can control agent access from the FlyCommerce dashboard under **Agentic Commerce → Channels**. Turning off **Publish llms.txt** also turns off `/skill.md`.

To use your store directly in Claude or ChatGPT, add your MCP server address as a custom connector:

```
https://your-store.com/api/v1/agent/mcp
```

## Support

- Questions about FlyCommerce: [flycommerce.com](https://flycommerce.com)
- Bugs and suggestions for this skill: [open an issue](https://github.com/getdokan/flycommerce-shopping/issues)
