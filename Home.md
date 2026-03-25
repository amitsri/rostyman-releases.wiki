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

## What's New in v0.1.0-beta.10

### SSE Event Viewer (Postman-style)
- Connected/Disconnected status lines, timestamps, newest-first ordering
- Monaco editor for expanded detail with theme-matched syntax highlighting
- Toolbar with JSON/Text toggle, copy, search in expanded view

### Sidebar Tab Synchronization
- Sidebar panel and highlighted item automatically follow the active tab
- Auto-expand folders, scroll into view, and session restore on app startup

### Scheduler Improvements
- Variable resolution from globals, collection vars, and environment vars
- Environment picker, searchable tree picker, Console integration
- 4xx/5xx responses properly marked as failures

### UI State Persistence
- Window position/size/maximized, right panel, console, settings sub-tab all restored on restart

### Bug Fixes
- **#11** Run folder now picks correct subfolder
- **#12** Middle-click to close tabs
- Theme border fixes (Solarized Dark/Light, Nord, Night Owl)
- Response body performance optimizations

See [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.10).

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
