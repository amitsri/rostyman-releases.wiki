# Plugins

Rostyman supports plugins for extending its capabilities — currently database drivers.

## Plugin Types

| Type | File Extension | What it adds |
|------|---------------|-------------|
| Database Driver | `.db-driver.js` | A new database connection type |

## Installing a Plugin

### From the Community Registry

1. Open **Databases** in the sidebar
2. Click the **puzzle icon** (Driver Manager)
3. Switch to the **Community Registry** tab
4. Browse or search for a driver
5. Click **Install**

The driver appears in the connection wizard immediately.

### From a File

1. Open **Databases → Driver Manager**
2. Click **Install from File**
3. Pick a `.db-driver.js` file

### From the Sidebar More Menu

Open the sidebar **More** popup (bottom of the left rail) → **Plugins** to manage all installed plugins.

## Building a Database Driver Plugin

Open **Driver Manager** → **Export Template** to download a starter `.db-driver.js` file. The template includes:

- Manifest (name, version, icon)
- Connection config schema (fields shown in the connection wizard)
- `connect(config)` — open the connection
- `query(sql, params)` — execute SQL and return rows
- `schema()` — return the table/collection list for the schema browser
- `disconnect()` — close the connection

Drivers run in a sandboxed Node.js process. They have access to `require()` for Node built-ins and npm packages bundled with the file.

## Developer Mode

Enable **Developer Mode** in Settings → Advanced to:

- Reload a plugin without restarting Rostyman
- See plugin errors in the DevTools console
- Load plugins from a folder that Rostyman watches for changes

## Community Registry

The Community Registry at [registry.rostyman.com](https://registry.rostyman.com) lists community-contributed drivers. Anyone can submit a driver via the registry site — it goes through a basic review before being listed.

## Removing a Plugin

Open **Driver Manager** → find the plugin → click **Remove**. Any connections using that driver are disconnected. The connection config is preserved so you can reinstall the driver later.
