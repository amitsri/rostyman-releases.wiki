# Screen Capture

Rostyman includes a built-in screen capture tool for taking screenshots, recording your screen, and converting recordings to MP4 — no third-party software required (FFmpeg optional for MP4 export).

## Opening the Capture Toolbar

- Click the **Camera** icon in the sidebar
- Or press a capture shortcut (all customizable in **Settings → Screen Recording**, fired while Rostyman is focused):
  - Screenshot (default `Ctrl+Alt+S`) — opens the picker, or captures immediately if the "Capture immediately" toggle is on.
  - Start recording (default `Ctrl+Alt+R`).
  - **Capture full screen (default `Ctrl+Alt+F`)** — instantly grabs the whole display under the cursor with no picker. Because it needs no mouse interaction, it's ideal for capturing hover-only menus, dropdowns, and tooltips that disappear when you move the mouse.

A floating toolbar appears on top of all windows (always-on-top, Win11 halo-free).

## Screenshot Modes

| Mode | What it captures |
|------|-----------------|
| **Region** | Drag to select an area |
| **Window** | Click a window to capture it |
| **Full Screen** | Captures the entire display |

After capture, the screenshot is saved to the default screenshots folder and a notification lets you open the file or copy it to clipboard.

## Screen Recording

1. Click the **Record** button in the floating toolbar
2. Select the capture source (region, window, or full screen)
3. Optional: enable **Microphone** to include audio
4. Click **Start Recording**
5. Click **Stop** in the toolbar when done

Recordings are saved as `.webm` files.

## Annotate Screenshots

Open any screenshot from the Media sidebar and click the **pen** icon in the image viewer.

| Tool | What it does |
|------|--------------|
| **Pen** / **Highlighter** | Freehand ink; the highlighter is translucent |
| **Arrow**, **Rectangle**, **Ellipse** | Drag to draw |
| **Text** | Click to type; choose font, size and bold. Click to select, drag to move, double-click to edit, **Delete** removes it. Drag the corner handle to set a wrap width |
| **Eraser** | Removes whole strokes you touch |
| **Crop** | Drag the area to keep |

Undo / redo work for every step. When you're done: **Copy** to the clipboard, **Save as copy**, or **Overwrite** the original.

Region capture is also faster — the selection overlay appears almost instantly, even on 4K and multi-monitor setups.

## Convert to MP4

If [FFmpeg](https://ffmpeg.org) is installed on your system, a **Convert to MP4** button appears in the recording result notification and in the Sent Files list:

1. Click **Convert to MP4**
2. Choose quality, resolution, and audio settings
3. Click **Convert** — progress and FFmpeg output are shown live

The MP4 is saved to the Downloads folder with a unique name. If FFmpeg is not installed, Rostyman shows platform-specific install instructions.

## Settings

- **Default save folder** — where screenshots and recordings are stored
- **Microphone source** — which audio input to use
- **Recording quality** — bitrate preset for recordings

Access via Settings → Screen Capture.
