# Collections & Requests

## Collections

Collections organize your API requests into groups. Each collection can have:
- Folders and sub-folders
- Collection-level variables
- Collection-level auth (inherited by requests)
- Pre-request and post-response scripts
- An active environment

### Creating a Collection
- Click the `+` button in the sidebar
- Or press `Ctrl+Shift+N`

### Collection Features
- **Rename**: Right-click > Rename, or kebab menu
- **Duplicate**: Right-click > Duplicate
- **Delete**: Moves to Trash (restorable)
- **Favourite**: Right-click > Favourite (starred collections sorted to top)
- **Import**: Supports Postman, Insomnia, Hoppscotch, Thunder Client, Bruno, OpenAPI, cURL, HAR formats

## Requests

### HTTP Methods
GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS

### Request Builder Tabs
- **Params** — URL query parameters
- **Auth** — Authentication (Bearer, Basic, API Key, OAuth 2.0, Digest, AWS)
- **Headers** — Custom headers with auto-complete
- **Body** — Raw (JSON, XML, HTML, JS, Text), Form Data, URL Encoded, GraphQL, Binary
- **Scripts** — Pre-request and Post-response scripts
- **Cookies** — Request cookies
- **History** — Per-request history
- **Code** — Code snippet generation (30+ languages)
- **Examples** — Saved response examples
- **Settings** — Per-request timeout, SSL, redirect settings

### Response Viewer
- **Body** — Pretty (Monaco editor with folding), Raw, Preview
- **Headers** — Response + request headers with info tooltips
- **Tests** — Test results from post-response scripts
- **Code** — Response code snippets
- **Cookies** — Response cookies

## Request Types
- **HTTP** — standard API requests
- **GraphQL** — query editor with schema introspection
- **gRPC** — proto file import, unary + streaming
- **WebSocket** — real-time bidirectional communication
