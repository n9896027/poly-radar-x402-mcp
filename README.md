<!-- BADGE PLACEHOLDER: Glama -->
<!-- Replace src with the badge URL Glama issues for this server after it is indexed. -->
![Glama](https://img.shields.io/badge/Glama-MCP-8A2BE2?style=flat-square)

# poly-radar-x402

Real-time Global Polymarket whale trades and official first-party signal feed, served over Streamable HTTP MCP. A free preview tool lets AI agents try it with zero setup; the full data tools are metered per call with x402 v2 USDC on Base mainnet.

> Read-only analytics over Global Polymarket public APIs (excludes polymarket.us). No custody, no personal data, no investment advice.

## One-Line Setup for Your AI Agent (Claude Code / Cursor / Codex)

### Claude Code

```bash
claude mcp add --transport http poly-radar-x402 https://poly-radar-x402.compelyrhglux.workers.dev/mcp
```

### Cursor MCP JSON

Save this as `.cursor/mcp.json` (Codex and other HTTP MCP clients can use the same URL):

```json
{
  "mcpServers": {
    "poly-radar-x402": {
      "type": "http",
      "url": "https://poly-radar-x402.compelyrhglux.workers.dev/mcp"
    }
  }
}
```

### Copy-paste trial prompt

```
You have the poly-radar-x402 MCP server. With zero extra setup, call get_polymarket_preview and summarize the current whale moves and breaking signals from the free masked preview. Do not call the paid whale or signal tools unless I ask. This is read-only public-market analytics, not investment advice.
```

## Endpoints

| Endpoint | Access | Description |
| --- | --- | --- |
| `GET /health` | Free | Service status |
| `GET /preview` | Free | Masked preview (top whales & signals) |
| `GET /llms.txt` | Free | Machine-readable guide for agents |
| `GET /openapi.json` | Free | OpenAPI 3.1 document |
| `GET /.well-known/x402.json` | Free | x402 v2 discovery document |
| `POST /mcp` | Free entry | Streamable HTTP MCP (JSON-RPC 2.0) |
| `GET /api/v1/whales` | x402 | Full whale trades (`?minUsd=`) |
| `GET /api/v1/signals` | x402 | RSS-matched and high-activity signals |

**Public MCP URL:** `https://poly-radar-x402.compelyrhglux.workers.dev/mcp`

## MCP tools

- `get_polymarket_preview` — free masked preview.
- `get_polymarket_whales` — x402 over MCP.
- `get_polymarket_signals` — x402 over MCP.

Paid tools answer with `isError: true` and a `PaymentRequired` body in `structuredContent` (mirrored in `content[0].text` and the `PAYMENT-REQUIRED` header). Each `accepts[]` requirement carries `extensions.bazaar` with input/output examples and JSON Schema (draft 2020-12). Retry the same call with the signed payload in `params._meta["x402/payment"]`; the receipt comes back in `result._meta["x402/payment-response"]`.

## Add to an MCP client

```json
{
  "mcpServers": {
    "poly-radar-x402": { "type": "http", "url": "https://poly-radar-x402.compelyrhglux.workers.dev/mcp" }
  }
}
```

## Development

```bash
npm test
```

Deploy with `wrangler deploy` from `worker/` using your own `wrangler.toml` (see `wrangler.toml.example`). `MERCHANT_WALLET_ADDRESS` and `X402_FACILITATOR_URL` are required for paid routes; `MCP_REGISTRY_AUTH_TXT` is optional and only serves the registry auth file at `/.well-known/mcp-registry-auth`.

## License

MIT
