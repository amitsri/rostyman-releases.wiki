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

## What's New in beta.16.1

**Generate API Collection — Progress Dialog** — generating from your database schema now shows table count → request count stats with a live progress bar, and the sidebar refreshes the moment generation completes.

**ER Diagram — MiniMap** — drag the bottom-right viewport rectangle to pan, scroll to zoom. Useful for large schemas.

**Zoom to Area** — both ER and Workflow now have a Zoom to Area button (crop icon). Click → drag a rectangle → release to zoom into that area. Esc cancels.

**Workflow Tracer** — rows now show real final status (✓/✗/skipped) instead of perpetual spinners after a run completes. Delay rows show "waiting 5000ms…" / "waited 5000ms" so you can tell whether a wait is active.

**Transform Node Wildcards** — path expressions support `[*]`, so `$[*].title` now extracts an array of values (was returning null).

**Workflow Stop Button** — clicking Stop during a long Delay now interrupts immediately (was doing nothing).

**Feature Guides Reordered** — every guide now follows strict left-to-right, top-to-bottom reading order so spotlight popups stop jumping around the screen.

**PNG Export Console Cleanup** — silenced the `SecurityError` flood from cross-origin font embedding during ER/Workflow PNG exports.

See the [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.16.1) for details.

---

## What's New in beta.16

**Database clients (headline)** — Rostyman is now also a database client. Eight drivers (SQLite, PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, MongoDB, Redis, CockroachDB) with a redesigned connection wizard, schema browser, Monaco-based query editor with schema-aware autocomplete, browse mode with multi-column sort and inline editing, EXPLAIN visualizer, and per-driver brand icons in the sidebar.

**ER Diagram** — visual entity-relationship diagram with auto-detected foreign keys, drag-to-rearrange tables (positions persist across restarts), high-resolution PNG export, true vector PDF export, and shareable layout JSON export/import.

**AI Database Tools** — natural-language query assistant, AI schema analysis, and AI-generated stored procedures / functions / triggers / views.

**Generate CRUD API Collection** — one click in the database panel toolbar creates a full collection of HTTP requests from your schema (List / Get by ID / Create / Update / Delete per table).

**Query History & Saved Queries** — every query auto-saved per connection; save important queries with name, description, tags, and folders.

**MongoDB document cards & Redis key browser** — type-aware native views.

**DB Projects** — three-level hierarchy (Project → Group → Connection), drag-drop between groups, redesigned Assign-to-Group dialog with inline + New Group.

**AI Tool-Use beyond databases** — the AI assistant can now create collections, folders, requests, and full visual workflows directly from chat.

**Convert WEBM Recordings to MP4** — quality / resolution / audio presets, system FFmpeg detection, surfaced FFmpeg errors on failure.

**Universal Ctrl+S Save** — every protocol tab now saves on Ctrl+S.

**Sidebar More popup** — bottom rail consolidated to More · Trash · Settings; Themes / Languages / Git / AI / Plugins / Cookies grouped in a flyout. Theme Manager and Language Manager now reachable from the UI.

**File Sharing — device-global** — devices, groups, and messages follow you across workspace switches.

**Themed in-app dialogs** everywhere; **live font changes** without restart.

**Performance** — renderer bundle 5 MB → 1.6 MB; bulk schema introspection (no more N+1 for PostgreSQL/MySQL/MSSQL); Monaco tab-open lag fixed.

**Security hardening** — git command-injection eliminated, updater host allowlist, scheme allowlist on shell open, MCP CSP headers, analytics secrets redactor.

**Internationalisation** — all 18 languages now in full key parity at 3,529 strings; major translation pass across 17 non-English languages (295–422 strings translated each).

See the [full release notes](https://github.com/amitsri/rostyman-releases/releases/tag/v0.1.0-beta.16) for details.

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
