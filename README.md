# Nano OS

A tiny desktop operating system that runs entirely in your browser. No installs, no servers — just one HTML file.

> 📱 On a phone? Scroll down to [Phone users](#phone-users).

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

## Phone users

The page is a single self-contained HTML file, so it works on a phone too. Two ways:

**Option A — Live URL via GitHub Pages (recommended, permanent)**
1. Open GitHub on your phone: `https://github.com/jadhavatharva210/Nano-os/settings/pages`
2. Under **Source**, choose **Deploy from a branch**.
3. Branch: `arena/019fc3b7-nano-os` · Folder: `/ (root)` → **Save**.
4. Wait ~1 minute, then open:
   **`https://jadhavatharva210.github.io/Nano-os/`**
   Works in Chrome on any device, and you can share the link with anyone.

**Option B — Download the file and open it locally (instant, no setup)**
1. On your phone, grab `index.html` from this repo (or the file viewer you're using).
2. *Android:* open Chrome → `chrome://downloads` → tap `index.html` — it renders right in Chrome. (Or open it from your file manager and pick Chrome.)
3. *iPhone/iPad:* save it to the **Files** app → tap it to preview → share button → **Open in Chrome**.

**Option C — Local server (computer only)**
1. `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.

## Features

- Desktop with app icons (double-click to open)
- Draggable, maximizable, minimizable windows
- Start menu + taskbar with live clock
- Apps: **Files**, **Notepad**, **Calculator**, **Terminal**, **Settings**, **About**
- Right-click the desktop to change wallpaper
- Terminal commands: `help`, `echo`, `date`, `ls`, `wallpaper`, `clear`, `exit`, `about`

## Tip

Press `Ctrl + Shift + I` in Chrome and look at the **Console** tab — if anything ever misbehaves, error messages appear there.
