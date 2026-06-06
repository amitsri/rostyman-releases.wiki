# Environments

Rostyman's variable system lets you reuse dynamic values — base URLs, tokens, IDs — across every request, and switch between Local / Dev / Staging / Prod with a single dropdown.

## Variable Scopes

There are four scopes, listed here from broadest to narrowest:

| Scope | Applies to | Where to manage |
|-------|-----------|-----------------|
| **Global variables** | All collections and workspaces (workspace-wide) | Globals panel |
| **Collection variables** | All environments within one collection | Environments tab → Collection Variables |
| **Environment variables** | One environment within one collection | Environments tab → pick an environment |
| **Built-in (dynamic) variables** | Everywhere, auto-generated | Used directly, no setup |

Environments are **collection-scoped** — each collection has its own set (e.g. Local, Dev, Staging, Prod). Environments from one collection are not visible in another collection's requests. Globals, by contrast, are **workspace-wide**.

## Resolution Order

When a request contains `{{name}}`, Rostyman resolves it in this priority order (highest wins):

```
Environment variable   (active environment for the collection — highest priority)
    ↑
Collection variable    (shared across all environments in the collection)
    ↑
Global variable / Vault (workspace-wide)
    ↑
Built-in dynamic var   ({{$randomUUID}}, {{$timestamp}}, … — lowest-priority fallback)
```

- User-defined variables are always checked before the built-in `{{$...}}` dynamic variables — a built-in can be overridden by defining your own variable of the same name.
- If the same name exists in multiple scopes, the higher-priority scope wins.
- If a variable is not found in any scope (and is not a built-in), it is left literally as `{{name}}`.

## Where Variables Work

`{{variable}}` tokens are substituted before a request is sent. They work in:

- URL, query parameter keys and values
- Header keys and values
- Raw request body
- Auth fields (token, username, password, API key, OAuth client ID/secret, etc.)
- Database connection fields (host, port, password, …)

Variable names are **case-sensitive**: `{{baseUrl}}` and `{{BaseUrl}}` are different.

### Autocomplete

Type `{{` in any field that supports variables and a dropdown lists all available variables with their current values and source. Arrow keys to navigate, **Enter** or **Tab** to insert.

## The Environments Tab

Click the **Globe icon** in the tab bar to open the Environments tab (a singleton — only one instance opens at a time).

1. Use the **collection picker** at the top to choose which collection's environments you're editing.
2. The left panel lists **Collection Variables** plus every environment in that collection.

### Creating an Environment

1. Click **+ New Environment** in the left panel
2. Type a name (`Local`, `Development`, `Staging`, `Production`, …)
3. Press **Enter**

Double-click an environment name to rename it inline; right-click for delete. You can also **duplicate** an environment (copies all its variables) and **move** or **copy** an environment to another collection.

### Variable Rows

Each variable row has:

| Column | Description |
|--------|-------------|
| ✓ | Enable/disable the variable without deleting it |
| Type | **Text** or **Secret** (masked) |
| Key | Variable name — used as `{{key}}` in requests |
| Initial Value | Default value, suitable for sharing |
| Current Value | Your local override — never shared |
| Delete | Remove the variable |

#### Initial Value vs Current Value

- **Initial Value** — the "safe" default, fine to share with your team (e.g. a staging URL).
- **Current Value** — your local override, only used on your machine (e.g. your personal API key).

Always put sensitive values (API keys, passwords) in **Current Value**.

### Collection Variables

Click **Collection Variables** in the left panel to edit values shared across all environments in the collection — the baseline that environment variables override. Typical uses: `baseUrl`, `apiVersion`, and other config that doesn't change between environments.

## Switching the Active Environment

Each open request tab has its own **environment selector dropdown** in the request builder tab strip. Pick an environment there.

Each tab tracks its own active environment — switching environments in one tab does not affect other tabs.

```
Collection Variables:
  baseUrl    = https://api.myapp.com
  apiVersion = v2

Environment: Staging
  baseUrl    = https://staging.api.myapp.com   ← overrides the collection var

Request URL: {{baseUrl}}/{{apiVersion}}/users  → resolves per active environment
```

## Secret Values & the Vault

- Mark a Collection or Environment variable as **Secret** type to mask its value in the UI (shown as `••••••`, revealable with the eye icon).
- The **Vault** stores workspace-wide secrets that resolve through the same `{{name}}` syntax (at global priority). Globals can also be flagged sensitive.

Use Secret/Vault values for credentials so they're masked in the UI and kept out of shared Initial Values.

## Dynamic (Built-in) Variables

Built-in variables generate a fresh value each time a request is sent — no setup, just use them directly:

| Variable | Description |
|----------|-------------|
| `{{$randomInt}}` | Random integer (0–999) |
| `{{$randomFloat}}` | Random float (0–1000, 2 decimals) |
| `{{$randomBoolean}}` | `true` or `false` |
| `{{$randomUUID}}` | UUID v4 |
| `{{$timestamp}}` | Current Unix timestamp (ms) |
| `{{$isoTimestamp}}` | Current ISO 8601 datetime |
| `{{$randomEmail}}` | Random email address |
| `{{$randomFirstName}}` | Random first name |
| `{{$randomLastName}}` | Random last name |
| `{{$randomUrl}}` | Random URL |
| `{{$randomIp}}` | Random IP address |

```json
{
  "id": "{{$randomUUID}}",
  "email": "{{$randomEmail}}",
  "name": "{{$randomFirstName}} {{$randomLastName}}",
  "createdAt": "{{$isoTimestamp}}"
}
```

## Setting Variables from Scripts

Pre-request and post-response scripts can set variables in any scope (see [Scripting](Scripting)):

```js
rm.environment.set('accessToken', 'abc123')   // environment variable
rm.collectionVariables.set('userId', '42')    // collection variable
rm.globals.set('sharedKey', 'value')          // global variable
```

Variables set in earlier scripts are available to later scripts and to the request itself.

## Tips

- Keep one variable name (`baseUrl`) across all environments and override only its value per environment — your requests never change.
- Use **Secret** type or the **Vault** for anything sensitive; put real credentials in **Current Value**, not Initial Value.
- Use a built-in like `{{$randomUUID}}` for idempotency keys or unique request IDs.

## See Also

- [Collections & Requests](Collections-and-Requests)
- [Authentication](Authentication) — every auth field supports `{{variables}}`
- [Scripting](Scripting) — set variables programmatically
