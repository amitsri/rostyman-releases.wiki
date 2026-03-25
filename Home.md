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

## What's New in v0.1.0-beta.9

### Bug Fixes
- **#10 URL/Params Sync** — URL bar and Params tab stay in sync bidirectionally
- **#9 Context Menu** — Right-click URL bar for Cut, Copy, Paste, Set as Variable, Encode/Decode
- **#8 Response Lag** — Memoized JSON parsing eliminates rendering lag

### New Features
- **Network Info** — Globe icon shows HTTP version, TLS, certificate details
- **Response History** — Clock icon shows last 10 responses with timestamps
- **Generate Tests** — One-click test generation from the Tests tab
- **Resolved Auth** — Inherited auth shows resolved values, not raw variables
- **Hoverable Popups** — Status/size/network popups stay open on mouse-over

### Performance
- **Connection Pooling** — Keep-alive HTTP agents reuse TCP/TLS connections
- **Optimized Rendering** — Memoized size calculations and search matching

See [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.9).

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
