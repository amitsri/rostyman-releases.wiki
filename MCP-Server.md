# MCP Server

Rostyman includes a built-in MCP (Model Context Protocol) server. When running, AI tools — Claude Desktop, Claude Code, Cursor, Windsurf, VS Code Copilot — can browse your collections, send requests, run workflows and browser tests, query databases, and more.

## Enabling the MCP Server

The MCP server starts automatically when Rostyman launches. To check status or configure it:

**Settings → Integrations → MCP Server**

Or look for the green dot in the status bar at the bottom of the window.

## Transport Modes

| Mode | How it works |
|------|-------------|
| **Local** | SSE over `http://localhost:3100` — for AI tools running on the same machine |
| **Network** | Binds to all interfaces — for tools on other devices; requires a Bearer token |

Switch modes in Settings → Integrations → MCP Server → Transport.

## Auth Token (Network Mode)

A cryptographically secure token is generated when Network mode is enabled. AI tools must include it in every request:

```
Authorization: Bearer your-token-here
```

- **Token expiry** — set a TTL (default: never). Generating a new token revokes the old one automatically.
- **Per-token rate limiting** — default 300 req/min per token. Configurable in the token management panel.

## ~80 Available Tools

Tools are grouped by module. The full live list is visible in the **Show Tools** dialog (MCP panel → Overview tab → Show Tools).

### Collections & Requests
- `list_collections`, `get_collection`, `get_request`, `search_requests`
- `create_collection`, `create_folder`, `create_request`, `update_request`
- `send_request`, `run_collection`

### Environments & Variables
- `list_environments`, `get_environment`, `set_active_environment`
- `get_globals`, `set_global_variable`

### History
- `get_history`

### Workflows
- `list_workflows`, `get_workflow`, `run_workflow`, `create_workflow`

### Databases
- `list_database_connections`, `query_database`, `explain_query`

### Browser Tests
- `list_browser_tests`, `run_browser_test`, `get_browser_test_runs`

### Scheduler
- `list_scheduler_jobs`, `run_scheduler_job`

### Mock Server
- `list_mock_servers`, `get_mock_server`

### Vault
- `read_vault_secret`, `write_vault_secret`, `delete_vault_secret` (all require a permission prompt)

## Connecting AI Tools

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "Rostyman": {
      "url": "http://localhost:3100/mcp"
    }
  }
}
```

Or click **Register with Claude Desktop** in the MCP panel — Rostyman writes the config automatically.

### Other Tools (Cursor, Windsurf, VS Code)

Click **Copy Config** in the MCP panel to get a JSON snippet formatted for the current server (HTTP or HTTPS, correct port). Paste it into your tool's MCP server list.

## TLS / HTTPS

Enable HTTPS for Claude.ai web connectors or whenever tools connect over the network:

1. Install [mkcert](https://github.com/FiloSottile/mkcert)
2. Go to Settings → Integrations → MCP Server → **Generate with mkcert**
3. Switch Transport to HTTPS

## Tunnels

To connect a remote AI tool to Rostyman:

```bash
ngrok http 3100
# or
cloudflared tunnel --url http://localhost:3100
```

Use the generated URL in your tool's MCP config (requires Network mode + token).

## Connected Clients

The MCP panel **Connected Clients** tab lists all AI agents currently connected via SSE:

- Name, IP, and duration since connect
- **Disconnect** button to force-close a client's stream

## Security Notes

- Requests to private IP ranges (192.168.x.x, 10.x.x.x, 172.16–31.x.x, localhost) are blocked when sent via MCP
- Database queries from AI agents are restricted to read-only (no INSERT / UPDATE / DELETE / DROP)
- Vault access always shows a permission prompt — the AI cannot silently read secrets
- Only web URLs and email links can be opened via MCP — arbitrary shell commands are not possible

## See also

- [AI Assistant](AI-Assistant) — the built-in AI that uses these same tools
- [Browser Automation](Browser-Automation) — `run_browser_test` tool
- [Databases](Databases) — `query_database` and `explain_query` tools
