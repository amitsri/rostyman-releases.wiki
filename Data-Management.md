# Data Management

All data is stored locally in a SQLite database. Nothing is sent to the cloud.

## Data Location

**Settings > Data > Data storage location**

By default, data is stored in your system's app data folder. You can change it to:
- iCloud Drive
- Google Drive
- Dropbox
- OneDrive
- External SSD or USB drive

The app will restart after changing the location. If the custom drive is disconnected, the app falls back to the default location.

## Backup & Restore

### Backup
**Settings > Data > Create Backup**

Exports your entire database (collections, environments, settings, history, themes, vault secrets) to a single `.db` file.

### Restore
**Settings > Data > Restore Backup**

Select a previously saved backup file. The app validates it's a valid database, replaces the current data, and restarts.

### Factory Reset
**Settings > Data > Reset App**

Permanently deletes all data and restores the app to its first-run state. Requires typing "RESET" to confirm.

## Trash

Deleted items go to Trash and can be restored. All 7 entity types are trashable:
- Collections, Folders, Requests, Environments
- Workflows, Scheduler Jobs, Mock Servers

After deleting, a toast with **Undo** button appears for 6 seconds. Permanent delete from Trash requires confirmation.

## Vault Security

Vault secrets are encrypted with **AES-256-GCM**. The encryption key is stored in your OS keychain (Windows DPAPI / macOS Keychain). See your vault key in **Vault > Settings**.
