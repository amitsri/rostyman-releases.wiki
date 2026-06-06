# WebSocket

Rostyman includes a full WebSocket client for testing real-time connections.

## Opening a WebSocket Tab

1. Click **+** to open a new tab
2. Select **WebSocket** from the protocol picker

## Connecting

1. Enter the WebSocket URL (e.g., `ws://localhost:3000/ws` or `wss://api.example.com/live`)
2. Add any required **Headers** (e.g., `Authorization: Bearer token`)
3. Click **Connect**

The status indicator turns green when the connection is established.

## Sending Messages

- Type a message in the input box at the bottom
- Choose the message format: **Text**, **JSON**, or **Binary** (base64)
- Press **Send** or hit Enter

### JSON Beautifier

If you select **JSON** format, the input box has a format button that pretty-prints the JSON for easier editing. The message is sent as a compact JSON string.

## Message Log

The message log shows all sent and received frames in real time:

| Column | Description |
|--------|-------------|
| Direction | ↑ sent / ↓ received |
| Timestamp | Time the frame was sent or received |
| Type | Text or Binary |
| Size | Payload size in bytes |
| Payload | Message content (click to expand) |

- Click any message to see the full payload
- **Copy** — copies the payload to clipboard
- **Filter** — filter the log by direction (sent / received) or by text search

## Authentication

Set headers in the **Headers** tab before connecting:

```
Authorization: Bearer {{apiKey}}
```

Variables in headers are resolved from the active environment.

## Environments

All WebSocket URLs and header values support `{{variables}}` — switch environments to test different endpoints without changing the tab.

## Connection Events

The log also captures connection events:

- `[CONNECTED]` — connection established
- `[DISCONNECTED]` — connection closed (with code and reason)
- `[ERROR]` — connection error

## Reconnect

After a disconnect, click **Reconnect** to re-establish the connection with the same URL and headers.

## Saving

Press **Ctrl+S** to save the WebSocket connection to your collection. Saved connections appear in the sidebar alongside HTTP requests.
