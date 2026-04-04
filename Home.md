# Rostyman Documentation

**Rostyman** is a local-first, privacy-focused desktop API client that runs entirely on your machine with no account required.

## Quick Start

1. [Download the latest installer](https://github.com/amitsri/rostyman-releases/releases/latest)
2. Install and launch — no sign-up needed
3. Create a collection and start sending requests

## Features

- [Getting Started](Getting-Started)
- [Collections & Requests](Collections-and-Requests)
- [AI Assistant](AI-Assistant)
- [Scripting](Scripting)
- [Mock Server](Mock-Server)
- [Cloud Storage](Cloud-Storage)
- [Source Watching](Source-Watching)
- [Notifications](Notifications)
- [Data Management](Data-Management)
- [Git Sync](Git-Sync)
- [Themes & Appearance](Themes)
- [Keyboard Shortcuts](Keyboard-Shortcuts)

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

- **13 tools** for reading, executing, and creating API resources
- Works with Claude Desktop, Claude Code, Cursor, Windsurf, VS Code
- TLS/HTTPS support via mkcert for secure connections
- Tunnel support (ngrok, cloudflared) for remote AI agent access
- Connected clients tracking with disconnect capability
- Request-level logging with tool call timing

## Cloud Sharing

Share collections with teammates via Google Drive or Dropbox:

- Upload and generate shareable links
- Publish updates to keep the shared file current
- Automatic link validation on startup
- Deleted shares go to Trash for recovery

See [Cloud Storage](Cloud-Storage) for details.

## What's New in beta.13

- **Workspace Management** — multiple workspaces with per-workspace settings, export/import as `.rostyman-workspace`
- **Binary Response Viewer** — images, video, audio, PDF, CSV rendered natively
- **Update Manager** — silent background updates, status bar badge, full release history
- **Environment selector on all protocols** — WS, gRPC, Socket.IO, MQTT, SSE, MCP
- **Multi-select** in collection tree (Ctrl+Click / Shift+Click)
- **Screenshot to clipboard** (Ctrl+Shift+P)
- **Full i18n** for Scheduler, MCP, WebSocket, Socket.IO, MQTT, gRPC tabs in all 18 languages
- **Welcome dialog** + pre-loaded demo workspace on first run

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
- [Documentation Site](https://rostyman.com)
