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

## What's New in v0.1.0-beta.8.1

- **Pre-request script variables in auth** — `rm.variables.set()` in pre-request scripts now properly sets tokens used by Bearer and other auth types

See [beta.8 release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.8) for Set as Variable, Import Source Sync, and auth inheritance fixes.

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
