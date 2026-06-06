# AI Assistant

Rostyman includes a built-in AI assistant that helps you work with APIs faster — generate requests, explain responses, write test scripts, debug errors, and more.

## Opening the AI Panel

- Press `Ctrl+Alt+P` (or `Cmd+Opt+P` on Mac) to toggle the AI panel
- Or click the **AI** tab in the right panel (`Ctrl+J`)

## Setting Up

### 1. Add Your API Key to the Vault

The AI assistant uses API keys stored securely in the Vault (AES-256-GCM encrypted).

1. Open **Settings > Vault** (or click Vault in the status bar)
2. Add a new secret with your API key (e.g., key name: `anthropic-key`, value: your API key)
3. Enable the secret with the checkmark

### 2. Configure the AI Provider

1. Open the AI panel and click the **Settings** (gear) icon
2. Select your provider: **Claude** (Anthropic), **OpenAI**, or **Ollama** (local)
3. Choose a model from the dropdown — pricing is shown per 1M tokens
4. Select your vault secret from the API key dropdown

**Ollama** is free and runs locally — no API key needed. Just install Ollama and start it with `ollama serve`.

## Providers & Models

| Provider | Models | Pricing (input/output per 1M tokens) |
|----------|--------|--------------------------------------|
| Anthropic | Opus 4, Sonnet 4, Haiku 3.5 | $0.80–$75 |
| OpenAI | GPT-4o, 4o-mini, 4.1, 4.1-mini, 4.1-nano, o3, o4-mini | $0.10–$10 |
| Ollama | Any installed model (llama3, mistral, etc.) | Free (local) |

## Quick Actions

When starting a new conversation, 7 quick action buttons appear:

| Action | What It Does |
|--------|-------------|
| **Generate** | Create an API request from a natural language description |
| **Explain** | Explain the current response in plain English |
| **Tests** | Generate `rm.test()` scripts from the current response |
| **Fix** | Analyze error responses and suggest fixes |
| **Mock Data** | Generate realistic sample JSON request bodies |
| **Document** | Create markdown documentation for the current request |
| **Validate Schema** | Compare response structure against expected schema |

## Conversational Chat

The AI assistant supports full multi-turn conversations:

- Type a message and press **Enter** to send (Shift+Enter for new line)
- The AI has context about your current request — method, URL, headers, body, response
- Conversations are saved to the database and persist across sessions
- After 20+ messages, older messages are automatically summarized to save context

## Ask with Context

Click the **Ask** button (or use the attach icon in the chat input) to pick a specific item from your workspace and include it as context in your question:

- **Collection** — the AI sees the full collection structure
- **Request** — the AI sees method, URL, headers, body, and last response
- **Workflow** — the AI sees the full node graph
- **Database** — the AI sees the schema and recent queries
- **Scheduler job** — the AI sees the schedule config and run history
- **Browser test** — the AI sees all steps and last run results

No copy-pasting needed — Rostyman serialises the item and sends it automatically.

## Action Buttons

Code blocks in AI responses have contextual action buttons:

- **JSON blocks** → "Apply as Body", "Create Request"
- **JavaScript blocks** → "Apply as Test Script", "Apply as Pre-request Script"
- **cURL/bash blocks** → "Import as Request"

Click any button to apply the code directly to your current request or create a new one.

## AI Tool-Use (MCP)

The AI assistant can take actions in your workspace, not just answer questions. When tool-use is enabled:

- **Create** collections, folders, requests, and visual workflows directly from chat
- **Send** requests and read the response
- **Run** collections and browser tests
- **Query** connected databases (read-only by default)
- **Read** vault secrets (requires permission prompt approval)

Tool calls appear as collapsible accordion rows in the chat — expand to see the full input and output of each tool call.

## AI History Panel

Click the **History** (clock) icon in the AI panel header to open the History panel:

- All conversations are saved — search across them by keyword or date
- Click a conversation to open the full exchange
- Export any conversation as a text file
- Delete individual conversations or clear all

## Per-Conversation MCP Server Config

Each AI conversation can have its own MCP server configuration — useful when you want one conversation to target your staging environment and another to target production.

Open the conversation settings (gear icon in the conversation header) → **MCP Servers** → pick which external MCP servers this conversation can use.

## AI Console

Open via **AI Console** in the bottom status bar or from the AI panel header. Shows every AI API call with:

- Model, token counts, latency
- Full request and response payloads (expandable)
- Tool calls with inputs/outputs
- Streaming progress

Useful for debugging AI behaviour and understanding token usage.

## ~80 MCP Tools

Rostyman exposes ~80 tools to AI agents over MCP — the same tools the built-in AI uses. See [MCP Server](MCP-Server) for the full tool list.

## AI in Other Modules

### Database

The AI is available directly in the Database tab:

- **AI Query Assistant** — describe what you want in English, get SQL
- **Explain Query** — get a plain-English explanation of any SQL query
- **Schema Analysis** — the AI analyses your tables, indexes, and relationships and suggests improvements
- **Generate Stored Procedures / Functions / Views / Triggers** — describe the logic, get the DDL

### Scheduler

The **Cron Helper** button in the scheduler lets you describe a schedule in plain English ("every weekday at 9am except holidays") and the AI writes the cron expression.

### Mock Server

The **Generate with AI** button on any mock route generates a realistic response body based on the route method, path, and status code.

## cURL Import

Paste a cURL command into the chat input — Rostyman auto-detects it and creates a new request tab with the parsed method, URL, headers, and body.

## Managing Conversations

- Click the **List** icon to see all past conversations
- **Rename** a conversation by clicking the pencil icon
- **Delete** a conversation by clicking the trash icon
- Click **+** to start a new conversation

## Tips

- The AI works best when you have a request open — it uses the active tab's context
- For Ollama, use `llama3` or larger models for best results
- API keys never leave the main process — they're resolved from the vault at call time and never stored in the renderer
- Use "Validate Schema" to catch breaking API changes before they hit production
