# gRPC

Rostyman includes a gRPC client supporting Unary, Server-Streaming, Client-Streaming, and Bidirectional-Streaming calls.

## Opening a gRPC Tab

1. Click **+** to open a new tab
2. Select **gRPC** from the protocol picker

## Setting Up the Endpoint

Enter the gRPC server address (e.g., `grpc://localhost:50051` or `grpcs://api.example.com`).

- Use `grpc://` for plaintext (insecure) connections
- Use `grpcs://` for TLS connections

## Importing Proto Files

gRPC requires a `.proto` file to know the service definition.

1. Click **Import Proto**
2. Pick a `.proto` file from disk

Rostyman parses the proto file and populates:

- **Service** dropdown — all service definitions in the file
- **Method** dropdown — all RPC methods in the selected service
- **Request editor** — pre-filled with the request message structure

Proto imports are saved per connection and restored when you reopen the tab.

## Request Editor

The request editor shows the request message as editable JSON. Fields are pre-filled with default values (0, empty string, false) based on the proto schema.

Variables (`{{envVar}}`) are resolved from the active environment at call time.

## Calling Methods

### Unary

Fill in the request and click **Send**. The response appears immediately in the response panel.

### Server Streaming

Click **Send**. Messages arrive in the response panel as they are streamed from the server. Click **Cancel** to end the stream.

### Client Streaming

Click **Start Stream**, then send multiple messages with the **Send** button. Click **Finish** to signal the end of the client stream. The server response appears after Finish.

### Bidirectional Streaming

Click **Start Stream** to open a two-way channel. Messages you send appear in the log alongside messages received from the server. Click **Finish** to close the client-side stream.

## Metadata (Headers)

Add gRPC metadata (equivalent to HTTP headers) in the **Metadata** tab:

```
authorization: Bearer {{apiKey}}
x-request-id: {{$uuid}}
```

Metadata supports `{{variables}}` and the same built-in variables (`$uuid`, `$timestamp`) as HTTP requests.

## Authentication

- **Bearer token** — add `authorization: Bearer <token>` in Metadata
- **TLS client certificates** — configure in Settings → Certificates

## Response Panel

- **Message** — response payload as formatted JSON
- **Metadata** — trailing metadata from the server
- **Status** — gRPC status code and message
- **Timing** — call duration

## Saving

Press **Ctrl+S** to save the gRPC call to your collection. Method, proto reference, request body, and metadata are all saved.
