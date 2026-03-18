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

## What's New in v0.1.0-beta.3

- **AI Assistant overhauled** — multi-turn chat, vault-secured API keys, model catalog with pricing, 7 quick actions, action buttons on code blocks, cURL auto-import
- **Git Sync hardened** — friendly error messages, merge conflict detection, diff viewer, credential handling
- **Response time waterfall** — hover for DNS/TCP/TLS/TTFB/Download breakdown
- **JSON table view** — sortable table for JSON array responses
- **Complete history** — full request (params, auth, scripts) + response saved and restorable
- **History analytics** — schema change detection, status/time sparklines, filter, export CSV, pin
- **Socket.IO support** — connect, emit events, auto-capture, auth/query config
- **MQTT support** — publish/subscribe, QoS levels, retain flag, broker auth
- **gRPC redesign** — Auth (Bearer/Basic/API Key), Scripts, Settings tabs
- **Bulk operations** — multi-select requests in sidebar, bulk delete/copy cURL
- **Request templates** — save as template, open from + menu with full pre-fill
- **URL autocomplete** — suggests from collection + history
- **Status dots** — colored dot on sidebar requests showing last response
- **24% faster startup** — lazy-loaded components and Electron modules
- 18 languages (i18n foundation ready)

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
