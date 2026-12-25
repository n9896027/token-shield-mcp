<!-- BADGE PLACEHOLDER: Glama -->
<!-- Replace src with the badge URL Glama issues for this server after it is indexed. -->
![Glama](https://img.shields.io/badge/Glama-MCP-8A2BE2?style=flat-square)

# token-shield

非托管的 Solana 与 Base 代币合约风险快扫，附链上 Swap 报价预览。免费 MCP 工具，AI Agent 可默认挂载。

Non-custodial Solana & Base token contract risk scanner with a swap quote preview. Free MCP tools, built for AI agents to mount by default.

> Zero custody: the service never stores keys or funds. Risk checks are informational and not financial advice.

## Endpoints / 端点

| Endpoint | Access | Description |
| --- | --- | --- |
| `GET /api/health` | Free | Service status |
| `GET /api/scan?address=` | Free | Risk score (0-100) and red-flag evidence |
| `GET /api/quote?chain=&address=&feeBps=50` | Free | On-chain swap quote preview |
| `GET /llms.txt` | Free | Machine-readable guide for agents |
| `GET /openapi.json` | Free | OpenAPI 3.1 document |
| `POST /mcp` | Free | Streamable HTTP MCP (JSON-RPC 2.0) |

**Public MCP URL:** `https://token-shield.compelyrhglux.workers.dev/mcp`

## MCP tools

- `scan_token_contract` — wraps `GET /api/scan`.
- `preview_safe_swap_quote` — wraps `GET /api/quote`; adds `feeDisclosure` (non-custodial, default 50 bps on-chain platform fee) and wallet deep links (Phantom, Solflare, MetaMask).

## Add to an MCP client / 挂载

```json
{
  "mcpServers": {
    "token-shield": { "type": "http", "url": "https://token-shield.compelyrhglux.workers.dev/mcp" }
  }
}
```

## Development

```bash
npm test
```

`BASE_FEE_RECEIVER` is required for Base quotes; `MCP_REGISTRY_AUTH_TXT` is optional and only serves the registry auth file at `/.well-known/mcp-registry-auth`.

## License

MIT
