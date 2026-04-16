# Rostyman Documentation

**Rostyman** is a local-first, privacy-focused desktop API client that runs entirely on your machine with no account required.

## Quick Start

1. [Download the latest installer](https://github.com/amitsri/rostyman-releases/releases/latest)
2. Install and launch — no sign-up needed
3. Create a collection and start sending requests

## Features

- [Getting Started](Getting-Started) — Install, first launch, and your first request
- [Workspace Management](Workspace-Management) — Create, switch, configure, export, and import workspaces
- [Workspaces](Workspaces) — Reference guide: workspace settings, proxy, tab persistence, and data isolation
- [Visual Workflows](Visual-Workflows) — Build multi-step API automation with retry, assertions, error handling, and run history
- [Collections & Requests](Collections-and-Requests) — Organize and send API requests
- [Binary Response Viewer](Binary-Response-Viewer) — Automatic rendering of images, video, audio, PDF, CSV, and SVG responses
- [Update Manager](Update-Manager) — Automatic background updates, manual checks, and release history
- [AI Assistant](AI-Assistant) — Built-in AI for generating and explaining requests
- [Scripting](Scripting) — Pre-request and test scripts using the `rm.*` API
- [Mock Server](Mock-Server) — Local mock servers with dynamic routes and variables
- [File Sharing](File-Sharing) — Send files and chat with other devices on your local network — no cloud required
- [Cloud Storage](Cloud-Storage) — Share collections via Google Drive or Dropbox
- [Source Watching](Source-Watching) — Keep collections in sync with local files or URLs
- [Notifications](Notifications) — In-app notification center and alert types
- [Data Management](Data-Management) — Backup, restore, reset, and custom data location
- [Git Sync](Git-Sync) — Version-control your collections with Git
- [Themes & Appearance](Themes) — 20 built-in themes and custom theme editor
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete shortcut reference

### Protocols
- [WebSocket](WebSocket)
- [Socket.IO](Socket-IO)
- [MQTT](MQTT)
- [GraphQL](GraphQL)
- [gRPC](gRPC)

## Protocols

| Protocol | Status |
|----------|--------|
| HTTP/HTTPS | Full support |
| GraphQL | Full support |
| gRPC | Full support (Unary, Server/Client/Bidi streaming) |
| WebSocket | Full support |
| Socket.IO | Full support (Emit, Events, Auth) |
| MQTT | Full support (Publish, Subscribe, QoS 0/1/2, Retain) |
| SSE | Full support (Server-Sent Events) |
| MCP | Full support (Server + Client) |

## What's New in beta.15

- **Groups tab** — Members list, merged message timeline with emoji reactions and date separators, Sent Files, and Received Files, all in one place
- **Stable device identity** — hardware IDs (BIOS UUID / IOPlatformUUID / machine-id) replace IP-based identity; contacts and block lists survive IP changes and reinstalls
- **Instant offline** — toggling Auto-Discovery off makes you disappear from other devices immediately
- **Emoji reactions** — hover any message to react; supports 700+ emojis, shortcodes, real-time sync
- **Message delivery status** — Sent / Delivered / Pending / Failed indicators on every message
- **Offline message queuing** — messages queue and auto-deliver when the recipient reconnects (up to 24 hours)
- **File attachment cards** — files sent with a message appear as attachment cards in the chat bubble on both sides
- **Device tab memory** — remembers which tab you were on for each device across restarts
- **Stronger block enforcement** — blocks now apply by hardware ID, not IP address

[Full release notes →](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.15)

---

## MCP — AI Agent Integration

Rostyman includes a built-in MCP (Model Context Protocol) server that lets AI tools interact with your collections:

- **18 tools** for reading, executing, and creating API resources
- Works with Claude Desktop, Claude Code, Cursor, Windsurf, VS Code
- TLS/HTTPS support via mkcert for secure connections
- Tunnel support (ngrok, cloudflared) for remote AI agent access
- Connected clients tracking with disconnect capability
- Request-level logging with tool call timing

## What's New in beta.14

**Workflow Editor Redesign** — rich node cards with type icons and live status badges, undo/redo, layout direction picker, snap-to-grid, zoom slider, and save-to-image.

**Complete Free-Tier Workflow Features:**
- **Retry logic** — automatic retries with fixed/linear/exponential backoff and per-status-code rules
- **Response assertions** — pass/fail checks on status, body (JSONPath), headers, and response time — no scripting needed
- **Error handling edges** — every node has an error handle; connect it to route failures gracefully
- **Run history** — every execution is saved; replay the full trace with timings and variable values
- **Sub-workflow node** — call another workflow as a step to reuse common patterns
- **Comment nodes** — sticky-note annotations for documenting workflows
- **Import / Export** — share workflows as `.rostyman-workflow` files
- **5 built-in templates** — Health Check, Data Pipeline, Auth Flow, CRUD Suite, Retry Resilience

**Other improvements:**
- Pencil edit icon on all tab titles — click to rename, cursor placed at end
- Full translations for WebSocket, Socket.IO, MQTT, gRPC, and GraphQL status messages in all 18 languages

See the [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.14) for details.

---

## Cloud Sharing

Share collections with teammates via Google Drive or Dropbox:

- Upload and generate shareable links
- Publish updates to keep the shared file current
- Automatic link validation on startup
- Deleted shares go to Trash for recovery

See [Cloud Storage](Cloud-Storage) for details.

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
- [Documentation Site](https://rostyman.com)
