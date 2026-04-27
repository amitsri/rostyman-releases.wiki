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
- [Databases](Databases) — Connect to PostgreSQL, MySQL, SQLite, MongoDB, Redis and more; query, browse, and verify data
- [Visual Workflows](Visual-Workflows) — Build multi-step API automation with retry, assertions, error handling, and run history
- [Collections & Requests](Collections-and-Requests) — Organize and send API requests
- [Binary Response Viewer](Binary-Response-Viewer) — Automatic rendering of images, video, audio, PDF, CSV, and SVG responses
- [Update Manager](Update-Manager) — Automatic background updates, manual checks, and release history
- [AI Assistant](AI-Assistant) — Built-in AI for generating and explaining requests
- [Scripting](Scripting) — Pre-request and test scripts using the `rm.*` API
- [Mock Server](Mock-Server) — Local mock servers with dynamic routes and variables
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

## MCP — AI Agent Integration

Rostyman includes a built-in MCP (Model Context Protocol) server that lets AI tools interact with your collections:

- **18 tools** for reading, executing, and creating API resources
- Works with Claude Desktop, Claude Code, Cursor, Windsurf, VS Code
- TLS/HTTPS support via mkcert for secure connections
- Tunnel support (ngrok, cloudflared) for remote AI agent access
- Connected clients tracking with disconnect capability
- Request-level logging with tool call timing

## What's New in beta.17

**ER Diagram** — open a visual entity-relationship diagram for any database schema as a tab inside the database panel. Relationships are detected automatically from column names. Drag nodes to rearrange, export to PNG or PDF, and reopen instantly from cache.

**Rich EXPLAIN Visualizer** — the Explain button now shows a colour-coded execution plan tree for PostgreSQL, a full colour-coded table for MySQL/MariaDB, a parent-child tree for SQLite, and highlighted plain text for other drivers.

**AI Query Assistant** — type what you want to retrieve in plain English and the AI writes the query using your live schema (actual table and column names).

**AI Schema Analysis** — review your entire database schema with the AI. Get specific recommendations for missing indexes, constraints, data-type improvements, and other design problems.

**Stored Procedure / Function Generator** — describe what you want in plain English; the AI generates the correct DDL for your database and puts it into the query editor.

**Generate CRUD API Collection** — click Generate API to automatically create a full Rostyman collection from your schema — one folder per table with List, Get, Create, Update, and Delete requests.

**Query History & Saved Queries** — every query you run is saved to a searchable history. Save any query with a name, tags, and folder and reload it with one click.

**MongoDB document cards & Redis key browser** — MongoDB results are now shown as expandable document cards; Redis connections have a key browser with pattern filtering and per-key delete.

See the [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.17) for details.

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
