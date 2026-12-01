# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Docker Compose (recommended for Linux/headless)
docker compose up -d

# Install dependencies for local run
npm install

# Start the server (default: ~/Movies, port 3000)
npm start

# Start with a specific video folder and/or port
VIDEO_PATH="/Volumes/MyDrive/Movies" npm start
PORT=8080 VIDEO_PATH="/Volumes/HDD/Videos" npm start
```

There is no test suite or linter configured.

## Architecture

This is a minimal Node.js app: `server.js` (Express backend), `db.js` (SQLite persistence via `node:sqlite`), and `public/` frontend (vanilla JS, no build step).

**`db.js`**:
- SQLite database wrapper using built-in `node:sqlite` (`data.db`, WAL mode enabled).
- Manages `favorites`, `hidden_videos` (NFC-normalized paths) and `playback_state` tables.
- Provides functions for reading/updating favorites and playback positions with subsecond accuracy.

**`server.js`** exposes routes:
- `GET /api/videos` — walks `VIDEO_PATH` recursively via `buildTree()` and returns a JSON folder tree (folders before files, Japanese-aware natural sort) along with `platform` and `hasNativePicker`. Hidden files/dirs (`.` prefix) and non-MP4 files are excluded.
- `GET /api/browse-directories?path=<path>` — returns subdirectories, parent directory, current path, and platform-specific shortcuts for the Web folder picker modal.
- `POST /api/select-folder` — updates in-process `VIDEO_PATH`. Accepts JSON `{ path }` for direct/Web picker updates across all platforms, or falls back to an AppleScript `choose folder` dialog via `osascript` on macOS when no path is provided.
- `GET /api/favorites` — returns JSON array of favorite video paths from SQLite.
- `POST /api/favorites/toggle` — toggles favorite state for a path in SQLite.
- `POST /api/favorites/sync` — batch adds favorites (for automatic migration from browser `localStorage`).
- `GET /api/hidden` — returns JSON array of hidden video paths.
- `POST /api/hidden` — sets hidden state with JSON `{ path, hidden: boolean }` (files are never deleted; they are only hidden in the UI).
- `GET /api/playback` — returns playback state (`path` and `time`) for specified path or the most recently played video.
- `POST /api/playback` — updates/upserts playback position in SQLite.
- `GET /video?path=<relative>` — streams the requested MP4 with HTTP Range support (single range, suffix ranges, 416 on unsatisfiable) for browser seeking. `resolveVideoPath()` prevents directory traversal (realpath check) and only serves `.mp4` files with no hidden (`.`-prefixed) path segments.
- A Host-header allowlist middleware (DNS rebinding protection) rejects requests unless the host is an IP literal, `localhost`, `*.local`, the machine's hostname, or listed in `ALLOWED_HOSTS` (comma-separated env var).
- `express.static('public')` serves the frontend.

**`public/index.html`** is a self-contained SPA:
- Fetches `/api/videos` and `/api/favorites` on load, renders a collapsible folder tree in the sidebar.
- Features a built-in Web Folder Picker modal allowing directory navigation and selection on headless/Linux and Mac environments (with an option to invoke macOS Finder dialog when available).
- Plays videos via `<video src="/video?path=…">` with Range requests handled natively by the browser.
- Automatically saves playback position to SQLite via throttled `POST /api/playback` (and mirrors to `localStorage`). On load/reload nothing is auto-played (the empty "左の一覧から動画を選んでください" state is shown); selecting a video resumes from its saved position.
- Migrates any legacy `localStorage` favorites/playback data to SQLite on first load.
- A sticky search bar at the top of the sidebar filters the tree client-side by file name (partial match, NFKC + case-insensitive) and a "★ のみ" favorites-only toggle; `applyFilter()` hides non-matching files/empty folders via `.filter-hidden` and auto-expands folders while `.filtering` is active. It re-runs after tree render and favorite changes.
- The sidebar width is drag-resizable via a CSS grid resizer column and can be toggled open/closed via the header button or Ctrl+B / Cmd+B (state and width persisted in localStorage).
- Custom skip buttons: ⏪60s, ⏪30s, 30s⏩, 60s⏩ (note: button labels say 60s/30s but the IDs say rewind30/rewind10 — the labels are the actual skip amounts).
- Supports opening videos in a new tab via the `↗ 別タブで開く` button or the `↗` icon beside each video.
- A hover `非表示` / `表示` label beside each video toggles its hidden state. Hidden videos are excluded from the tree by default; the `非表示` filter button shows only hidden videos (combinable with search and ★ のみ). Folders whose files are all hidden are hidden too.

**`public/player.html`** is a minimal player page for opening videos in a separate tab:
- Fullscreen-style video with audio muted by default.
- Custom skip buttons: ⏪60s, 60s⏩.
- Receives `path` and optional `t` (seconds) query parameters, fetches initial time from SQLite if `t` omitted, and saves playback progress to SQLite via `POST /api/playback`.

## Cross-platform support

The server runs on macOS, Linux (Ubuntu, etc.), and other Node.js 22.5+ environments.
- Directory browsing and folder switching works via the Web UI modal without needing desktop GUI access.
- On macOS, native Finder folder selection dialog is optionally available alongside the Web modal.
