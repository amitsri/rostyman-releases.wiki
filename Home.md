# Rostyman Documentation

**Rostyman** is a local-first, privacy-focused desktop API client. A powerful alternative to Postman that runs entirely on your machine with no account required.

## Quick Start

1. [Download the latest installer](https://github.com/amitsri/rostyman-releases/releases/latest)
2. Install and launch — no sign-up needed
3. Create a collection and start sending requests

## Features

- [Getting Started](Getting-Started)
- [Collections & Requests](Collections-and-Requests)
- [Environments & Variables](Environments-and-Variables)
- [Authentication](Authentication)
- [Scripting](Scripting)
- [AI Assistant](AI-Assistant)
- [Visual Workflow Editor](Visual-Workflow-Editor)
- [Flow Tracer](Flow-Tracer)
- [Scheduler](Scheduler)
- [CLI Runner (rosty-cli)](CLI-Runner)
- [Language Manager](Language-Manager)
- [Mock Server](Mock-Server)
- [gRPC Support](gRPC)
- [GraphQL Support](GraphQL)
- [WebSocket Support](WebSocket)
- [Socket.IO Support](Socket-IO)
- [MQTT Support](MQTT)
- [MCP Server](MCP-Server)
- [MCP Client](MCP-Client)
- [Themes & Appearance](Themes)
- [Git Sync](Git-Sync)
- [Data Management](Data-Management)
- [Keyboard Shortcuts](Keyboard-Shortcuts)

## Protocols

| Protocol | Status |
|----------|--------|
| HTTP/HTTPS | Full support |
| GraphQL | Full support |
| gRPC | Full support (Unary, Server/Client/Bidi streaming, Auth, Scripts) |
| WebSocket | Full support |
| Socket.IO | Full support (Emit, Events, Auth, Reconnection) |
| MQTT | Full support (Publish, Subscribe, QoS 0/1/2, Retain) |

## What's New in v0.1.0-beta.11

### Share to Cloud
- Connect Google Drive or Dropbox in Settings, right-click a collection, and share it to the cloud
- Your teammate imports the shared link — the collection stays in sync automatically

### Drag & Drop Import
- Drop any supported file onto the app window to import it instantly
- Auto-detects the format — Postman, Insomnia, OpenAPI, HAR, Bruno, Thunder Client, Hoppscotch, cURL, or Rostyman

### Source Watching & URL Sync
- Rostyman watches linked files and URLs for changes and notifies you when something is updated
- One click to sync the latest version — configure the check interval in Settings

### .rostyman File Association
- Double-click any `.rostyman` file to open it directly in Rostyman (Windows, macOS, Linux)

### Redesigned Right Panel
- VS Code-style vertical tabs on the right edge — pin to keep panels open, unpin to auto-hide
- Panels: Variables, AI Assistant, Git Sync, Notifications, and MCP

### Notifications Center
- All notifications in one searchable panel — dismiss, clear all, or sync directly
- Native OS notifications when the app is in the background

### Other
- Reset Settings option — reset preferences without losing data
- Fully translated interface (1533 keys across 18 languages)
- Help menu links to rostyman.com and Wiki

See [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.11).

## Documentation Site

Visit [rostyman.com](https://rostyman.com) for comprehensive documentation, screenshots, and demo collections.

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
