# Rostyman Documentation

**Rostyman** is a local-first, privacy-focused desktop API client that runs entirely on your machine with no account required.

## Quick Start

1. [Download the latest installer](https://github.com/rostymanteam/rostyman/releases/latest)
2. Install and launch — no sign-up needed
3. Create a collection and start sending requests

## Features

- [Getting Started](Getting-Started) — Install, first launch, and your first request
- [Workspace Management](Workspace-Management) — Create, switch, configure, export, and import workspaces
- [Workspaces](Workspaces) — Reference guide: workspace settings, proxy, tab persistence, and data isolation
- [Collections & Requests](Collections-and-Requests) — Organize and send API requests
- [Create Request from Code](Create-Request-from-Code) — Paste a cURL / C# / Python / JS snippet (17 languages) and turn it into a request — offline, no AI
- [Environments](Environments) — Variable scopes (global / collection / environment), `{{variable}}` resolution, dynamic variables, secrets & vault
- [Authentication](Authentication) — 14 auth types with request- and collection-level inheritance
- [Certificates](Certificates) — Client certificates / mTLS, CA certs, and host → certificate mapping
- [Scripting](Scripting) — Pre-request and test scripts using the `rm.*` API
- [AI Assistant](AI-Assistant) — Built-in AI with tool-use, AskContext, AI History, and ~80 MCP tools
- [Visual Workflows](Visual-Workflows) — 11 node types including Browser Test, retry, assertions, Flow Tracer
- [Databases](Databases) — 8 drivers, ER diagram, schema diff, CRUD generator, AI SQL, MongoDB cards, Redis browser
- [Browser Automation](Browser-Automation) **(Beta)** — Embedded Chromium test runner: record, replay, assert, export 6 formats
- [Scheduler](Scheduler) — Schedule requests, collections, workflows, and browser tests on cron or interval
- [Mock Server](Mock-Server) — Local mock servers with dynamic routes, AI body generation, and request log
- [MCP Server](MCP-Server) — ~80 tools for AI agents; token management, rate limiting, TLS
- [Collection Runner](Collection-Runner) — Data-driven collection runs with CSV/JSON iteration, plus `rosty-cli` headless CLI for CI (full auth, proxy, TLS, cookie jar, native `.rostyman` + Postman v2.1 + live DB)
- [Specifications](Specifications) — Edit your common files and manage your project documents (Markdown, JSON, YAML, CSV, SQL, config) as real files, with Pretty/Compact, Markdown preview and opt-in file associations
- [Find & Replace](Find-and-Replace) — Search across every saved request and bulk-replace text with preview, regex, cascading selection, and one-step undo (Ctrl+H)
- [Cloud Storage](Cloud-Storage) — Share collections via Google Drive or Dropbox
- [File Sharing](File-Sharing) — LAN file transfer and chat with nearby devices — no cloud required
- [Screen Capture](Screen-Capture) — Screenshots, screenshot annotation, screen recording, and WEBM → MP4 conversion
- [Binary Response Viewer](Binary-Response-Viewer) — Automatic rendering of images, video, audio, PDF, CSV, and SVG responses
- [Update Manager](Update-Manager) — Automatic background updates, manual checks, architecture badge, pre-release opt-in, and release history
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
- [SSE](SSE)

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

- **~80 tools** across read, execute, and write — covering Collections, Requests, Workflows, Databases, Browser, Scheduler, Mock Server, and more
- Works with Claude Desktop, Claude Code, Cursor, Windsurf, VS Code
- TLS/HTTPS support via mkcert for secure connections
- Tunnel support (ngrok, cloudflared) for remote AI agent access
- Connected clients tracking with disconnect capability
- Request-level logging with tool call timing

## What's New in v1.0

**Latest release candidate: v1.0.0-rc.6**

**Specifications** — a new sidebar section to edit your common files and manage your project documents: notes, specs, README, JSON/YAML/env config, CSV, SQL and snippets, kept as real files in `Documents/Rostyman/Specifications/`. Pretty / Compact formatting, Markdown Edit / Split / Preview with sticky headings, explicit Save only, and opt-in OS file associations (double-click opens the file even when Rostyman isn't running; uninstall restores your previous defaults). See [Specifications](Specifications).

**Screenshot annotation** — pen, highlighter, arrow, shapes, text, eraser and crop with undo/redo, right in the image viewer. Region capture is also much faster. See [Screen Capture](Screen-Capture#annotate-screenshots).

**Help shape Rostyman** — an occasional, optional feedback card asks what you'd like us to build next. It never asks about pricing; open it any time from **More → Shape Rostyman**.

**Updates** — the Updates tab shows whether you're on the x64 or ARM64 build, plus an **Include pre-release versions** toggle. First-launch prompts now appear one at a time, `.rostyman` imports select the default environment, and Sync from source is more reliable.

**Web Intelligence (Beta) — browser test runner** — record, replay, analyze, and assert against real browser sessions without leaving the app. 23 step types, self-healing selectors, per-step AI repair, visual regression, viewport matrix, Timeline view, Network panel, Console panel, and Cookie & Storage inspector (add + edit in place). _Beta: reliable on simple sites and localhost apps; complex SPAs, OAuth flows, and third-party sites may not record or replay correctly._

**Database client** — Rostyman is also a database client. Eight drivers (SQLite, PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, MongoDB, Redis, CockroachDB), ER diagram, EXPLAIN visualizer, schema diff, query history, AI SQL + schema analysis, and a one-click Generate CRUD API Collection from your schema.

**Cross-module integration** — every module connects to every other. A browser test can check your API and your database. A workflow can run a browser test. The scheduler can run browser tests on a cron. AI agents can trigger browser tests.

**Browser test headless CLI** (`rostyman-test`) — exit code 1 on failure, JUnit XML and JSON output, drop-in for GitHub Actions / Jenkins / GitLab CI.

**Export + import, 6 formats** — Playwright, Cypress, Puppeteer, WebdriverIO, Selenium Python, Selenium JavaScript. Auto-detect on import with a "Recognised N of M" summary.

**AI improvements** — AI History panel, AskContext picker, per-conversation MCP config, AI Console, AI in DB (Explain Query + schema analysis), AI in Scheduler (NL cron), AI in Mock Server (body generation), ~80 MCP tools.

**Security** — request protection (blocks private IPs via MCP/runner), DB read-only mode for AI, MCP token expiry + rotation, per-token rate limiting, external link validation, auto-update source verification.

**In-app support** — Submit bug reports and feature requests from a button in the sidebar. Reports go directly to the public issue tracker.

**18 languages — fully translated** — all 3,732 keys translated across all 18 languages. Every button, label, error message, and tooltip in all locales.

---

## Cloud Sharing

Share collections with teammates via Google Drive or Dropbox:

- Upload and generate shareable links
- Publish updates to keep the shared file current
- Automatic link validation on startup
- Deleted shares go to Trash for recovery

See [Cloud Storage](Cloud-Storage) for details.

## Support

- [Report a Bug](https://github.com/rostymanteam/rostyman/issues)
- [Release Notes](https://github.com/rostymanteam/rostyman/releases)
- [Documentation Site](https://rostyman.com)
