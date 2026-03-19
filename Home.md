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

## What's New in v0.1.0-beta.6

- **Folder-level settings** — click any folder to open its dedicated settings tab with Authorization and Scripts
- **Auth inheritance** — requests inherit auth from parent folder chain up to collection. Set auth once, all child requests inherit it
- **Script execution chain** — scripts run in order: Collection → Folder → Request → SEND → Request → Folder → Collection
- **18 languages fully translated** — 1,138 strings in each of 18 languages including English, Hindi, Chinese, Japanese, Korean, Spanish, French, German, Portuguese, Russian, Arabic, Bengali, Tamil, Telugu, Kannada, Marathi, Malayalam, Gujarati
- **Sub-tab state retention** — tabs remember which sub-tab you were on when switching away and back
- **UI improvements** — Send arrow icon for HTTP tabs, folder icon in tab bar

## Support

- [Report a Bug](https://github.com/amitsri/rostyman-releases/issues)
- [Release Notes](https://github.com/amitsri/rostyman-releases/releases)
