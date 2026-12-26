<!-- BADGE PLACEHOLDER: Glama -->
<!-- Replace src with the badge URL Glama issues for this server after it is indexed. -->
![Glama](https://img.shields.io/badge/Glama-MCP-8A2BE2?style=flat-square)

# token-shield

非托管的 Solana 与 Base 代币合约风险快扫，附链上 Swap 报价预览。免费 MCP 工具，AI Agent 可默认挂载。

Non-custodial Solana & Base token contract risk scanner with a swap quote preview. Free MCP tools, built for AI agents to mount by default.

> Zero custody: the service never stores keys or funds. Risk checks are informational and not financial advice.

## 交给你的 AI 一键挂载试跑 / One-Line Setup for Your AI Agent

### Claude Code

```bash
claude mcp add --transport http token-shield https://token-shield.compelyrhglux.workers.dev/mcp
```

### Cursor / Windsurf MCP JSON

Cursor 写入 `.cursor/mcp.json`，Windsurf 写入其 MCP 配置文件：

Cursor: save as `.cursor/mcp.json`. Windsurf: paste into its MCP config file.

```json
{
  "mcpServers": {
    "token-shield": {
      "type": "http",
      "url": "https://token-shield.compelyrhglux.workers.dev/mcp"
    }
  }
}
```

### 复制这段提示词试跑 / Copy-paste trial prompt

```
挂上 token-shield 后，立刻检查我给出的任意 Solana 或 Base 新币合约：扫描 honeypot、买卖税和权限风险，给出 0-100 风险分和红旗证据，并返回一条非托管安全兑换链接。不要索要私钥，不要代管资金。风险检查仅供参考，不构成投资建议。

After token-shield is mounted, instantly check any Solana or Base new-token contract I give you: scan for honeypot, tax, and permission risk, return the 0-100 score with red-flag evidence, and give me a non-custodial safe swap link. Never ask for a private key and never take custody of funds. Risk checks are informational, not financial advice.
```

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
