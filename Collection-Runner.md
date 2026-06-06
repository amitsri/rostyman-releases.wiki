# Collection Runner

The Collection Runner lets you execute all requests in a collection (or a specific folder) sequentially, with optional data-driven iteration from a CSV or JSON file.

## Opening the Runner

1. Right-click a collection or folder in the sidebar
2. Select **Run Collection**

Or open the **Runner** tab from the top tab strip.

## Basic Run

1. Select the collection or folder to run
2. Pick an **Environment** (optional) for variable resolution
3. Set **Iteration Count** — how many times to repeat the full run (default 1)
4. Set **Delay** — pause in milliseconds between requests (default 0)
5. Click **Run**

## Data-Driven Testing

Provide a **Data File** (CSV or JSON) to drive multiple iterations with different variable values per iteration.

### CSV Format

```csv
username,password,expected_status
admin,secret,200
user1,wrong,401
```

Each row becomes one iteration. Column headers map directly to variable names.

### JSON Format

```json
[
  { "username": "admin", "password": "secret", "expected_status": 200 },
  { "username": "user1", "password": "wrong",  "expected_status": 401 }
]
```

Variables from the data file are available in requests and test scripts as `{{username}}`, `{{password}}`, etc.

## Results

After the run completes, the results panel shows:

- Pass / fail count per request
- Response status and time per iteration
- Test assertions inline (each `rm.test()` call shows ✓ or ✗)
- Total duration

Export results as:
- **JSON** — full structured results for CI parsing
- **JUnit XML** — for Jenkins, GitHub Actions, or GitLab CI
- **CSV** — for spreadsheet analysis

## Options

| Option | Description |
|--------|-------------|
| **Stop on First Failure** | Halt the run when any test fails |
| **Keep Variable Values** | Preserve variables set by scripts between requests |
| **SSL Certificate Verification** | Disable to test against self-signed certs |

## CLI Runner (`rosty-cli`)

The same runner is available from the command line as `rosty-cli` — useful for CI/CD. It ships bundled with the desktop app (added to PATH by the installer) and runs requests through the **same engine cores** as the GUI, so a collection behaves identically in both.

```bash
# Run a native .rostyman or Postman v2.1 export
rosty-cli run my-collection.rostyman --environment Staging

# Run a collection straight from the database (CI server)
rosty-cli run "Users API" --db-path /shared/rostyman.db --workspace Production \
  --reporters cli,junit --reporter-junit-export results.xml --bail

# List collections saved in the database
rosty-cli list --workspace Staging
```

**Full app parity** — the CLI supports all 14 auth types (Bearer, Basic, API Key, OAuth 2.0, OAuth 1.0, Digest, AWS SigV4, NTLM, Hawk, JWT Bearer, Akamai EdgeGrid, ASAP, inherit), dynamic variables, a cookie jar, raw-body Content-Type, and the full `rm.*` / `pm.*` script API. It also honors TLS controls (`--insecure`), redirect controls (`--max-redirects` / `--no-follow-redirects`), proxies (`--proxy`, HTTP/HTTPS/SOCKS5), mTLS client certificates, and per-workspace request settings.

**Key flags:** `--environment`, `--iteration-data`, `--iteration-count`, `--delay-request`, `--timeout`, `--bail`, `--insecure`, `--max-redirects`, `--no-follow-redirects`, `--proxy`, `--reporters`, `--reporter-json-export`, `--reporter-junit-export`, `--globals`, `--db-path`, `--workspace`, `--version`, `--help`.

**Exit codes:** `0` = all passed, `1` = one or more failures, `2` = runtime error.

## See also

- [Collections & Requests](Collections-and-Requests) — building the collection
- [Scripting](Scripting) — writing `rm.test()` assertions
