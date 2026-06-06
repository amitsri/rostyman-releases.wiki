# SSE (Server-Sent Events)

Rostyman supports Server-Sent Events for testing streaming APIs that push real-time updates from the server over a single, long-lived HTTP connection — live notifications, log tailing, price feeds, progress updates, and AI/LLM streaming completions.

SSE is **unidirectional**: the server streams events to the client; the client doesn't send messages back over the same connection. Each event has an optional `event:` type, a `data:` payload (string or JSON), and an optional `id:`.

There are **two ways** to use SSE in Rostyman.

## 1. Dedicated SSE request

A first-class request type (like WebSocket or MQTT) with its own tab and a persistent Connect/Disconnect lifecycle. Best for long-lived or never-ending streams you want to save and re-run.

### Creating an SSE request
1. Click the **+** button in the tab bar → **SSE**
2. Or use the New Request dialog and select **SSE**
3. Or right-click a collection → **Add Request → SSE**

The tab shows an **SSE** badge with a connection-status dot.

### Request
- **Method** — pick **GET** (standard) or **POST** (for APIs that take a request body, e.g. AI/LLM services). A **Body** tab appears when POST is selected.
- **URL** — the SSE endpoint. Environment variables (`{{variable}}`) work in the URL, params, headers, and body.
- **Params / Headers** — add query params and custom headers. The transport always sends `Accept: text/event-stream`, `Cache-Control: no-cache`, and `Connection: keep-alive` for you (shown as read-only auto-headers); add `Authorization` and others in the **Headers** tab.
- **Settings** — toggle **SSL certificate verification** and set a **connection timeout** (0 = stream indefinitely).

### Connect / Disconnect
- Click **Connect** to open the stream — a status dot (gray → yellow → green) and a connection timer appear.
- Events arrive **live** in the event log as the server pushes them.
- Click **Disconnect** (the same button) to close the stream.

### Saving
Press **Ctrl+S** (**Cmd+S** on macOS) to save into a collection. The method, URL, params, headers, and body are persisted. The event log is session-only.

## 2. Auto-detect on an HTTP request

You can also stream SSE from a normal **HTTP request** without choosing the SSE type. Send a GET or POST whose response is `Content-Type: text/event-stream` (for AI APIs, `"stream": true` in the body usually triggers this), and Rostyman switches the response **Body** panel to the same live event log automatically. Best for quick, ad-hoc checks and finite streams.

## Event Log

The live event log (used by both modes) shows events newest-first:
- **Event type badge** — color-coded `event:` value (e.g. `message`, `ping`, `content_block_delta`)
- **Data preview** — truncated first line of the `data:` payload
- **Timestamp** — millisecond precision, useful for measuring streaming latency
- **Expand** a row to see the full payload in a Monaco editor with JSON/Text toggle, beautify, copy, and in-editor search
- **Search box** filters events by type or content in real time
- Status entries frame the stream: **Connected to `<url>`** and **Connection closed**

## Tips

- SSE is one-way — if you need to send messages back after connecting, use **[WebSocket](WebSocket)** or **[Socket.IO](Socket-IO)**.
- For AI providers, `"stream": true` in the POST body is the standard way to request an SSE response.
- Store API keys and base URLs in environments and reference them with `{{variable}}` to switch providers without editing requests.
- Public test stream: `https://stream.wikimedia.org/v2/stream/recentchange` (live Wikimedia edits).
