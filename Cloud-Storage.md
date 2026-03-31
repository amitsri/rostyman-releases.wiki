# Cloud Storage

Rostyman lets you store and share collections in the cloud using Google Drive or Dropbox, while keeping your data local-first by default.

## Connecting a Cloud Provider

1. Open **Settings > Cloud Storage**
2. Click **Connect** next to Google Drive or Dropbox
3. Sign in with your account in the browser window that opens
4. Once connected, a green checkmark appears next to the provider name

You can connect multiple providers at the same time. Disconnect at any time from the same settings page.

## Sharing a Collection to the Cloud

1. Right-click a collection in the sidebar
2. Select **Share to Cloud**
3. Choose your connected cloud provider (Google Drive or Dropbox)
4. The collection is uploaded and a **shareable link** is generated
5. Copy the link and send it to your teammate

The shared file is a `.rostyman` file stored in a `Rostyman` folder in your cloud drive.

## Importing a Shared Collection

When a teammate shares a cloud link with you:

1. Click the link — it opens in Rostyman automatically (if the app is installed)
2. Or go to **File > Import** and paste the shared link
3. The collection is downloaded and added to your sidebar

You can also open shared `.rostyman` files directly from your Google Drive or Dropbox folder.

## Auto-Sync

When you share a collection to the cloud, Rostyman keeps it in sync:

- Changes you make locally are automatically uploaded
- The sync status is shown in the collection's context menu
- A notification appears when sync completes or if there's a conflict

## Managing Cloud Connections

In **Settings > Cloud Storage**, you can:

- **Connect / Disconnect** providers
- **View** which collections are synced to each provider
- **Revoke access** to remove Rostyman's permissions from your cloud account
- **Check quota** to see available storage space

## How Teammates Import Shared Links

1. The teammate receives the shareable link you copied
2. They click the link or paste it in **File > Import > From URL**
3. The collection appears in their sidebar, ready to use
4. If you update the collection later, they can re-import or use Source Watching to get notified of changes

## Tips

- Cloud Storage is optional — Rostyman works fully offline without it
- Shared collections include requests, folders, environments, and variables
- Vault secrets are **never** uploaded to the cloud for security
- You can share the same collection to multiple providers
