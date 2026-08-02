# Nano OS

A tiny desktop operating system that runs entirely in your browser. No installs, no servers — just one HTML file.

## How to open it in Chrome

**Option 1 — Double-click (easiest)**
1. Open File Explorer and go to this folder (`Nano-os`).
2. Double-click `index.html` — it will open right in Chrome.

**Option 2 — Drag & drop**
1. Open Chrome.
2. Drag `index.html` from your file manager and drop it onto the Chrome window.

**Option 3 — Address bar**
1. Open Chrome and press `Ctrl + L` (Windows) or `Cmd + L` (Mac).
2. Type the file path, e.g. `C:\Users\you\Nano-os\index.html` (Windows) or `file:///home/you/Nano-os/index.html` (Linux/Mac), and press Enter.

**Option 4 — Local server (recommended for later projects)**
1. Open a terminal in this folder.
2. Run `python3 -m http.server 8000` (or `npx serve`).
3. In Chrome, go to `http://localhost:8000`.

## Features

- Desktop with app icons (double-click to open)
- Draggable, maximizable, minimizable windows
- Start menu + taskbar with live clock
- Apps: **Files**, **Notepad**, **Calculator**, **Terminal**, **Settings**, **About**
- Right-click the desktop to change wallpaper
- Terminal commands: `help`, `echo`, `date`, `ls`, `wallpaper`, `clear`, `exit`, `about`

## Tip

Press `Ctrl + Shift + I` in Chrome and look at the **Console** tab — if anything ever misbehaves, error messages appear there.
