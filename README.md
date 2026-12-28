# 1:1 Tracker

A local, 100% self-contained, single-file HTML application (`1on1-tracker.html`) for technical supervisors to track 1:1 meetings, wins, blockers, issues, takeaways, follow-ups, and coaching topics—with zero installation, zero servers, and zero external dependencies.

## Quick Start (Windows 11 — Edge / Chrome)

1. Save `1on1-tracker.html` anywhere on your computer (for example, `Documents\1on1-Tracker\1on1-tracker.html`).
2. Double-click `1on1-tracker.html` to open it in **Microsoft Edge** or **Google Chrome**.
3. On the welcome screen, choose one of the following:
   - **Create New Data File:** Creates a fresh, human-readable `1on1-data.json` anywhere on your machine (including a local folder or a synced **OneDrive** folder) pre-populated with 36 technical supervisor discussion prompts.
   - **Open Existing Data File:** Links an existing `1on1-data.json` file.
   - **Try without linking a file:** Opens the app in browser-memory (`localStorage`) fallback mode with manual **Export JSON** / **Import JSON** controls.

## How File System Access API Linking Works

- **Auto-Save:** Once linked, every change you make is automatically written to your `.json` file after a short ~400 ms debounce—no repeated "Save As" prompts.
- **Storage Status Pill:** The top bar displays the connected filename and live status (`Saved`, `Saving...`, or `Disconnected`), plus quick buttons to force a save (`Ctrl+S`) or switch files.
- **One-Click Reconnect:** Your browser caches a reference to your last linked file in `IndexedDB`. When you close and reopen `1on1-tracker.html` later, click **Reconnect `[filename]`** on the welcome screen and approve the browser's one-time read/write permission prompt to pick up right where you left off.
- **Unsaved Changes Protection:** If edits are still pending when you try to close the tab, the browser will prompt you before leaving.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+K` | Open Global Search across team members, notes, follow-ups, and topics |
| `Ctrl+Enter` | Submit the active note composer or inline note edit |
| `Ctrl+S` | Force an immediate manual save to the linked `.json` file |
| `Esc` | Close the active modal or search palette |

## Backing Up, Moving, or Syncing Your Data

Because all your data lives in a single pretty-printed JSON file (e.g., `1on1-data.json`):

- **Instant Snapshot Backup:** Click the **Backup** button in the top bar at any time to download a timestamped copy (`1on1-backup-YYYY-MM-DD.json`).
- **Move or Rename the File:** Close the tab (or click the folder icon in the Storage Status Pill), move `1on1-data.json` to its new folder in File Explorer, and use **Open Existing Data File** to re-link it.
- **OneDrive / Cloud Sync:** You can store `1on1-data.json` inside your OneDrive folder so it backs up automatically across devices. Avoid editing the same file simultaneously on two PCs at the exact same second to prevent OneDrive conflict copies.
- **Markdown Exports:** Export an individual 1:1 session, a team member's complete history, or any filtered slice (for example, all `Wins` for a specific person for annual performance reviews) to a clean `.md` file.
