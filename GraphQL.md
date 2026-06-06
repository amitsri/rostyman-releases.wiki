# GraphQL

Rostyman includes a full-featured GraphQL client with schema introspection, query editor, and variables.

## Opening a GraphQL Tab

1. Click **+** to open a new tab
2. Select **GraphQL** from the protocol picker

Or add a new request to a collection and change the protocol to **GraphQL**.

## Setting Up the Endpoint

Enter the GraphQL endpoint URL (e.g., `https://api.example.com/graphql`).

Add any required headers (authentication, content-type) in the **Headers** tab.

## Schema Introspection

Click **Fetch Schema** (or the refresh icon) to introspect the endpoint. Rostyman:

- Loads the full type system
- Powers autocomplete in the query editor
- Displays the schema explorer in the right panel

The schema is cached per endpoint and refreshed on demand.

## Query Editor

Write your query in the Monaco editor with:

- **Autocomplete** — field names, argument names, and types from the live schema
- **Inline documentation** — hover over a field to see its description and type
- **Syntax highlighting** — queries, mutations, and subscriptions
- **Error highlighting** — invalid fields and type mismatches shown inline

Press **Ctrl+Enter** or click **Run** to execute.

## Variables

Click the **Variables** tab to add JSON variables referenced in your query:

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    name
    email
  }
}
```

```json
{ "id": "123" }
```

Variables support `{{envVariable}}` tokens — resolved from the active environment at send time.

## Subscriptions

For GraphQL subscriptions over WebSocket (`ws://` or `wss://`):

1. Write a subscription query
2. Click **Subscribe**
3. Messages arrive in the response panel as they are published
4. Click **Unsubscribe** to end the stream

## Response Panel

The response shows:

- **Data** — the `data` field rendered as formatted JSON
- **Errors** — any errors from the `errors` array
- **Extensions** — performance hints (timing, tracing) if the server returns them
- **Raw** — the full JSON response

## Auth

GraphQL requests use the same auth system as HTTP requests — set Bearer, API key, Basic, or OAuth2 in the **Auth** tab. Auth set at the collection or folder level is inherited.

## Saving

Press **Ctrl+S** to save the query and variables to your collection.
