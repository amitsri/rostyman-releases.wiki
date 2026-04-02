# Cloud Storage

Rostyman lets you share collections via Google Drive or Dropbox while keeping your data local-first by default.

## Connecting a Cloud Provider

1. Open **Settings > Cloud Storage**
2. Click **Connect** next to Google Drive or Dropbox
3. Sign in with your account in the browser window that opens (OAuth2 PKCE)
4. Once connected, a green checkmark appears next to the provider name

You can connect multiple providers at the same time. Disconnect at any time from the same settings page.

## Sharing a Collection to the Cloud

### From the Sidebar
1. Right-click a collection in the sidebar
2. Select **Share to Cloud**
3. Choose your connected cloud provider (Google Drive or Dropbox)
4. The collection is uploaded as a `.rostyman` file and a **shareable link** is generated
5. Copy the link and send it to your teammate

### From the Collection View
1. Open the collection (click it in the sidebar)
2. In the **Overview** tab, scroll to the **Share Sources** section
3. Click **Share to Cloud...**
4. Choose your provider

The shared file is stored in a `Rostyman` folder in your cloud drive.

## Publishing Updates

When you've made changes to a shared collection and want to update the cloud copy:

1. Open the collection's **Overview** tab
2. In the **Share Sources** section, find your cloud share
3. Click the **Publish** button
4. The existing cloud file is updated in-place — the shareable link stays the same

You can also publish from the **Share to Cloud** dialog, which shows the "Currently shared" section with an **Update shared file** button.

The **last published date** is displayed next to each cloud share so you can see when it was last updated.

## Share Sources Panel

The collection **Overview** tab shows all linked sources in the **Share Sources** section:

- **File sources** — linked local files used for import/sync
- **Cloud sources** — Google Drive or Dropbox shares

For each source, you can:
- **Copy** the URL or file path
- **Open** cloud links in your browser
- **Publish** to update the cloud file with latest changes (cloud sources only)
- **Remove** the source link (with confirmation; moves to Trash for recovery)

## Cloud Share Link Validation

Rostyman automatically checks if your cloud share links are still valid:

- Runs on **app startup** and periodically (same interval as source file watching)
- If a link returns an error (file deleted from cloud), a **warning notification** appears
- No false alarms for temporary network issues

## Importing a Shared Collection

When a teammate shares a cloud link with you:

1. Go to **File > Import** and paste the shared link in the URL tab
2. The collection is downloaded and added to your sidebar
3. Enable **Source Watching** to get notified when the owner publishes updates

## Removing a Cloud Share

You can remove a cloud share from:
- The **Share Sources** section in the collection view (trash icon)
- The **Share to Cloud** dialog (Remove button)

Removing a share:
- Unlinks the share reference from Rostyman
- Does **not** delete the file from your cloud storage
- The removed share goes to **Trash** and can be restored
- Anyone who already has the link can still access the file until you manually delete it from your cloud drive

## Tips

- Cloud Storage is optional — Rostyman works fully offline without it
- Shared collections include requests, folders, environments, and variables
- Vault secrets are **never** uploaded to the cloud
- One active cloud share per collection — remove and re-share to switch providers
- The shareable link is permanent as long as the file exists in your cloud storage
