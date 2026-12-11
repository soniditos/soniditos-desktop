<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://soniditos.com/desktop">
  <img src="docs/hero.webp" width="100%" alt="Soniditos Desktop: the desktop app for open.soniditos.com with its own control bar">
</a>

<h1 align="center">Soniditos Desktop</h1>

<p align="center"><b>Official desktop client for <a href="https://open.soniditos.com">open.soniditos.com</a>.</b></p>

<p align="center">
  <a href="https://soniditos.com/desktop"><img src="https://img.shields.io/badge/web-soniditos.com%2Fdesktop-b7bdf8?style=flat-square" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Electron-42-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron 42">
  <a href="https://github.com/soniditos/soniditos-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/soniditos/soniditos-desktop?style=flat-square&label=download" alt="Latest release"></a>
</p>

## What it is

A desktop app, built with Electron, that opens [open.soniditos.com](https://open.soniditos.com) in its own window, with a custom control bar, the site's theme kept in sync and the current song on your Discord profile.

## Features

- **Custom control bar** with built-in window and navigation buttons (back, forward, reload).
- **Automatic theme**: detects the site's light or dark theme and adapts the window instantly.
- **Current song** shown in the title bar, with its cover.
- **Discord Rich Presence**: shows what you are listening to on your Discord profile, with cover art and a direct link to the song.
- **Single instance**: if the app is already open, it is brought to the front instead of opening another window.
- **System tray icon** to show or quit the app.
- **Automatic updates** from GitHub Releases.

## Getting started

### Installation

Download the Windows installer (`Soniditos-Setup-<version>.exe`) from [**Releases**](https://github.com/soniditos/soniditos-desktop/releases/latest), run it and you're done.

The app **updates automatically** when a new version is available.

### Development

Requirements: Node.js 18+ and npm 9+.

```bash
git clone https://github.com/soniditos/soniditos-desktop.git
cd soniditos-desktop
npm install
npm start
```

| Command | Description |
|---|---|
| `npm start` | Starts in development mode |
| `npm run build` | Builds the installer locally without publishing (into `dist/`) |
| `npm run release` | Builds and publishes to GitHub Releases (reads the token from a `.env`) |
| `npm run icon` | Regenerates all icons from `src/assets/tray-icon.png` |

## How it works

```
soniditos-desktop/
├── src/
│   ├── main.js             # Main process: window, views, IPC, theme, RPC, auto-update
│   ├── controls.html       # Custom title bar (40 px BrowserView)
│   ├── preload.js          # IPC bridge between main.js and controls.html (contextBridge)
│   ├── splash-dark.html    # Splash screen, dark theme
│   ├── splash-light.html   # Splash screen, light theme
│   ├── config.json         # Discord RPC configuration (Client ID and texts)
│   └── assets/             # App and system tray icons
├── build/
│   └── installer.nsh       # NSIS installer customization (Windows)
└── package.json
```

**Window and views.** The main window has no native frame (`frame: false`). Two `BrowserView`s are mounted on it:

| View | Position | Content |
|---|---|---|
| `controlsView` | Fixed 40 px at the top | `controls.html`: window controls, navigation and current song |
| `contentView` | The rest | `https://open.soniditos.com` |

**Theme synchronization.** The site exposes `data-theme-id` on the `<html>` element: `"1"` for dark, `"2"` for light. When the page loads, a `MutationObserver` is injected that caches the value in `window.__sntThemeId`. A 300 ms interval reads that cache and, if it has changed, adjusts the window's `backgroundColor` and the CSS class of `controls.html`.

**Discord Rich Presence.** It reads `navigator.mediaSession` (title, artist, album, cover) and the playback time directly from the DOM every second. The presence includes the cover as an image and a button that links to the song on open.soniditos.com.

**Automatic updates.** `electron-updater` checks GitHub Releases 3 seconds after startup. The download is silent and the installation runs automatically on exit. When the update is ready, the tray menu shows the option to restart and install it.

## License

[MIT](LICENSE) © 2026

---

<p align="center">Made by <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/en/">Portfolio</a> · <a href="https://virtuanista.github.io/en/p/sondesk/">Project page</a></p>
