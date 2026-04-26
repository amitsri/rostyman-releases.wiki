# Databases

Connect to SQL, document, and key-value databases directly inside Rostyman — query, browse, and verify data without switching tools.

## Supported Databases

| Database | Notes |
|----------|-------|
| PostgreSQL | Includes CockroachDB, Supabase, Neon, Amazon RDS |
| MySQL | Includes MariaDB, PlanetScale, Amazon Aurora |
| SQLite | Local `.db` / `.sqlite` files |
| Microsoft SQL Server | Includes Azure SQL |
| MongoDB | Atlas, local, connection-string URI |
| Redis | Standalone, Sentinel, Upstash |
| CockroachDB | PostgreSQL wire protocol |
| MariaDB | MySQL wire protocol |
| Community drivers | Install `.db-driver.js` plugins or browse the Community Registry |

---

## Connecting

### New Connection

1. Click **Databases** in the left sidebar
2. Click **+** → pick a database type
3. Fill in host, port, database, username, password
4. **Test Connection** → **Save**

### Connection String URI

Toggle **Use connection string** to paste a full URI (`postgres://user:pass@host:5432/db`, `mongodb+srv://...`, etc.) instead of filling individual fields.

### SSH Tunnel

Enable **SSH Tunnel** to route the connection through a jump host. Supports password or private key (`.pem` / `.ppk`) authentication. Works with all database types.

### Environment Variables

Any field supports `{{variable}}` tokens — resolved from globals, vault, and active environment at connect time:

```
Host: {{db_host}}   Port: {{db_port}}   Password: {{db_password}}
```

Switch between dev/staging/prod by changing your active environment.

---

## The Database Tab

### Schema Browser

Left panel — tree of tables and views with column names, data types, nullable flags, and primary keys. Right-click a table for: Browse data, Count rows, Select first 100, Copy table name, Export CSV, Import data.

Search box filters by table or column name. Live schema powers SQL autocomplete.

### Query Editor

Monaco editor with SQL/MongoDB intellisense from the live schema.

| Action | How |
|--------|-----|
| Run | **Run** button or `Ctrl+Enter` |
| Stop | **Stop** button |
| Format SQL | **Format** or `Ctrl+Shift+F` |
| AI assist | **AI Assist** → describe in plain English → `Enter` |

**Destructive query guard** — queries containing `DROP`, `TRUNCATE`, unfiltered `DELETE`, or `ALTER TABLE DROP` require typing `confirm` to unlock the Run button.

#### AI Query Assistant

Type a plain-English description and press Enter to generate SQL. The assistant inserts the query into the editor — it never runs automatically.

### Results Panel

- Column type badges on each header
- Multi-column sort (click → Shift+click to add)
- Row detail panel (click a row)
- Export: CSV, JSON, SQL INSERTs, Markdown table
- EXPLAIN tab for query execution plans (PostgreSQL, MySQL, SQLite)

### Browse Tab

Paginated table data with column filter, multi-column sort, and inline cell editing. Changes queue in a preview bar until **Commit changes** or **Discard**. Requires a primary key for editing.

### Import Data

Right-click table → **Import data…** → drag a `.csv` or `.json` file. Rostyman matches columns by header name and runs bulk INSERTs.

---

## Query History & Saved Queries

- **History** tab — every query run is saved per connection with SQL, duration, row count, and status. Click to reload and rerun.
- **Saved** tab — save queries with a name and description for reuse across sessions.

---

## DB Projects

Organize connections into a **Project → Group → Connection** hierarchy:

- Click the **FolderGit** toggle in the sidebar header to switch to Projects view
- **+ Project** icon creates a new project (colored dot, collapsible)
- Hover a project → **+** to add a group
- Click the **folder icon** on any connection to assign it to a group
- Double-click a project or group name to rename inline

View mode is saved across restarts. Connections work identically inside or outside a project.

---

## Linked Contexts — DB Verify Tab

Add a **DB Verify** tab to any HTTP request to verify responses against live data:

1. Open an HTTP request tab → click **DB Verify**
2. Select a connection and write a SQL query
3. Enable **Auto-run after each request**

After each HTTP request, the query runs and compares the row count against the JSON array length of the response body. Useful for confirming `POST /users` created a matching DB row.

---

## DB Query Node in Workflows

Drag **DB Query** from the Workflow node palette to run SQL as a workflow step:

- Select a connection, write SQL, set a **Result variable** name
- Result is stored as a JSON array of row objects (e.g., `{{dbRows}}`)
- Subsequent nodes can read or assert on the variable

---

## Driver Manager

Open via the **puzzle icon** in the Databases sidebar header.

- **Bundled drivers** — always available, ship with the app
- **Plugin drivers** — install `.db-driver.js` files; click **Export Template** to get a starter
- **Community Registry** — browse `registry.rostyman.com` and install drivers in one click

---

## Tips

- Use **connection string mode** for cloud databases (Neon, Supabase, PlanetScale) that provide a ready-made URI.
- **SSH Tunnel** works with all database types — connect to databases behind a bastion host.
- **DB Projects** are cosmetic; they don't affect connection behavior.
- The **feature guide** (BookOpen icon in the sidebar header) gives a 5-step interactive tour.
