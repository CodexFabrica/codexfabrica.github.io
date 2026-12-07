---
repo_public: true
published: true
title: "Amp3"
date: 06-12-2026
dev_stage: "stable release"
distribution: "open-source"
product_type: "desktop-app"
layout: page
description: "An ultra-lightweight native Windows MP3 player (~4MB RAM, ~0% CPU)"
tagline: "Ultra-lightweight native MP3 player — ~4MB RAM, ~0% CPU, zero dependencies"
product_logo: "/assets/images/amp3.png"
repository: "aleaicv/Amp3"
tags: [mp3, audio, music-player, windows, lightweight, c, open-source]
---

**Amp3** is an ultra-lightweight native Windows desktop app to play `.mp3` music, written in pure C11 and Win32 GDI with zero third-party dependencies. Choose a folder and its subfolders automatically become playlists.

Music was not made to consume 10% of your RAM—Amp3 consumes only ~4 MB of RAM and ~0% CPU, with no unnecessary features.

## Key Features

- **Folder Tree with Subfolder Playlists**: Choose any folder (or drag-and-drop a folder or `.mp3` onto the window). Subfolders act as expandable inline playlists (`▸`/`▾`) with a dedicated **▶ Play** button to play just that playlist.
- **Root Playback Includes Subfolders**: Playing from the root folder queues all `.mp3` files recursively across subfolders; playing inside a subfolder plays only that playlist.
- **Welcome Page with Recent Folders**: Lists the last 3 opened folders on startup with one-click reopen or removal. Click **Amp3** in the top bar anytime to return home.
- **Location-Aware Now Playing**: Tracks inside subfolders display clearly as `Subfolder/Song` (for example, `Rock/Classic/classic_deep`).
- **Minimalistic Controls & Integrated Title Bar**: Native Windows chrome is replaced with a clean top ribbon, single-song repeat (**Repeat / Repeat: 1**), zero-CPU `waveOutSetVolume` mute + slider, elapsed/duration timers, and an interactive blue seek bar.
- **Sorting & Themes**: Toggle between **Sort: A-Z** (natural alphabetical) and **Sort: Date** (newest first), and switch instantly between **White** and **Dark** themes.
- **Remembers Preferences**: Saves recent folders, theme, sort mode, repeat toggle, volume, and window size in `mp3player.ini`.
- **Configurable Edition (`Amp3_settings.exe`)**: Optional build with a **Settings** gear menu (saved to `amp3_settings.ini`) letting you toggle individual features—volume slider, timers, subfolder playlists, sorting, theme switcher, repeat, and recents—skipping unused GDI objects, timers, and scans when disabled.

## Measured Footprint (Windows x64)

- **Executable Size**: ~102.5 KB standalone `.exe` (with embedded multi-size `.ico`, zero external DLLs)
- **Memory (Private Working Set)**: ~3.6 MB idle, ~5.6 MB during active MP3 playback
- **CPU Usage**: `0.00%` when paused/idle; ~0.78% of a single core (~0.05% total system CPU) during decoding and playback

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` / Media Play-Pause | Play / Pause |
| `N` / Media Next | Next song |
| `P` / Media Prev | Previous song |
| `R` | Toggle Repeat single song |
| `M` | Mute / unmute volume |
| `+` / `-` | Volume up / down (5%) |
| `S` | Toggle Sort (`A-Z` / `Date`) |
| `T` | Toggle Theme (`White` / `Dark`) |
| `H` | Home (welcome page with recent folders) |
| `Ctrl+O` | Choose folder |
| `Esc` | Close Settings (`Amp3_settings.exe`) |
| `Up` / `Down` + `Enter` | Navigate list; expand/collapse folder, play song, or toggle setting |
| `Right` / `Left` | Expand / collapse selected folder |

## Build from Source

Requires MinGW-w64 GCC (`gcc` in `PATH`). Clone the repository and run the build script to compile both `Amp3.exe` and `Amp3_settings.exe`:

```powershell
git clone https://github.com/aleaicv/Amp3.git
cd Amp3
.\build.ps1
```

Or via Command Prompt:

```bat
build.bat
```

Run directly, or pass a music folder path as an argument:

```powershell
.\Amp3.exe "C:\Path\To\Music"
.\Amp3_settings.exe "C:\Path\To\Music"
```
