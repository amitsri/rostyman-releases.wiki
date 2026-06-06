# File Sharing

Rostyman includes a peer-to-peer file sharing and messaging system for devices on the same local network — no cloud, no account, no file size limits.

## Opening File Sharing

Click the **Share** (devices) icon in the sidebar.

## How Discovery Works

Rostyman broadcasts its presence over mDNS (multicast DNS). Any device on the same LAN that has Rostyman running appears in your Devices list automatically — no IP addresses to enter.

All connections use TLS 1.3 with a self-signed certificate generated on first launch. Transfers are encrypted end-to-end on your local network.

## Device Identity

Each installation gets a stable hardware ID (derived from BIOS UUID on Windows, IOPlatformUUID on macOS, or machine-id on Linux). This ID persists across workspace switches — your contacts and history follow you even if you change workspaces.

## Sending Files

1. Click a device in the Devices list
2. Click the **paper clip** icon or drag a file into the chat
3. The recipient sees an approval prompt — they must accept before the transfer begins
4. A progress bar tracks the transfer; large files are sent as a ZIP

## Chat

Each device has a chat thread. Send text messages alongside or instead of files. Messages support:

- Plain text
- File attachments (shown as cards with progress)
- Emoji reactions — hover any message and click the smiley to react

## Groups

Create groups to message multiple devices at once:

1. Click **+ New Group** in the Devices panel
2. Select the devices to include
3. Name the group

Group messages are delivered to all online members.

## Offline Message Queuing

If a device is offline when you send a message, the message is queued and delivered automatically when the device comes back online (up to 5 retries over 24 hours).

## Device Settings

Tap the **Settings** icon in the device row to:

- Rename the device's display name
- View the hardware ID
- Block the device (stops incoming transfers and messages)

## Security Notes

- File transfers require explicit approval from the recipient — no auto-accept
- All traffic is TLS 1.3 encrypted within your LAN
- Rostyman never sends file data through any cloud service
- The "goodbye" broadcast when you go offline removes your presence from other devices' lists immediately
