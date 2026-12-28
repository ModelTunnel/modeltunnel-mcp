# ModelTunnel MCP

One API key for Claude, GPT, Gemini, DeepSeek, GLM, Qwen and more — now callable directly from any MCP client.

ModelTunnel's hosted MCP server lets Claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, VS Code, Codex, Cline, Roo Code, and Dify call frontier LLMs, generate/edit images (Seedream 5.0 Flash at $0.00954/img, Nano Banana Pro, GPT Image), and generate videos (Seedance 2.0 Mini -52%, Veo 3.1 -20%).

- Endpoint: `https://modeltunnel.ai/mcp`
- Transport: Streamable HTTP
- Auth: **OAuth 2.1** (zero-key 2-click connect in Claude / Cursor / VS Code) or `Authorization: Bearer sk-mt-...` from <https://modeltunnel.ai/keys>
- Claude Connector Guide: <https://modeltunnel.ai/claude-connector> (中文: <https://modeltunnel.ai/zh/claude-connector>)
- Website: <https://modeltunnel.ai>
- Registry: [`io.github.redwoo/modeltunnel`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.redwoo/modeltunnel)
- Glama: [ModelTunnel connector](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel)

[![ModelTunnel MCP connector](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel/badges/score.svg)](https://glama.ai/mcp/connectors/ai.modeltunnel/model-tunnel)

## Tools

| Tool | What it does |
| --- | --- |
| `chat` | Send a prompt to any ModelTunnel model (or `auto`) and get the reply. Billed per token. |
| `list_models` | List models with provider, context window, capabilities and price per 1M tokens. |
| `get_balance` | Current account balance (USD) and subscription plan. |
| `get_usage` | Spend and tokens per model over the last N days. |
| `generate_image` | Generate watermark-free AI images (defaults to `dola-seedream-5-0-flash-260915` at $0.00954/img). |
| `edit_image` | Edit or restyle existing images via Seedream 5.5 / 5.0 / GPT Image. |
| `generate_video` | Start async video generation with Seedance 2.0 Mini (-52%), Veo 3.1 (-20%), or Sora. |
| `get_video_status` | Poll video generation status and retrieve the finished video URL. |

## Setup

### Claude Code

```bash
claude mcp add --transport http modeltunnel https://modeltunnel.ai/mcp \
  --header "Authorization: Bearer sk-mt-YOUR_KEY"
```

### Cursor / Cline / Roo Code

Add to the client's `mcp.json`:

```json
{
  "mcpServers": {
    "modeltunnel": {
      "type": "streamable-http",
      "url": "https://modeltunnel.ai/mcp",
      "headers": {
        "Authorization": "Bearer sk-mt-YOUR_KEY"
      }
    }
  }
}
```

### Codex

```toml
[mcp_servers.modeltunnel]
url = "https://modeltunnel.ai/mcp"
bearer_token_env_var = "MODELTUNNEL_API_KEY"
```

Then export `MODELTUNNEL_API_KEY=sk-mt-...` in the environment where Codex runs.

### Raw HTTP

```bash
curl https://modeltunnel.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer sk-mt-YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Privacy

The MCP server receives the prompts you send through the `chat` tool and forwards them to the selected model provider to produce a reply. It does not store prompt content. Balance and usage tools return aggregate account data. See <https://modeltunnel.ai/privacy>.

## License

MIT
