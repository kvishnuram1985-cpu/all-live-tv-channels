# World TV (உலக டிவி)

A lightweight, bilingual (**Tamil / English**) live TV app for **Windows** and **Android** that lets you watch **11,400+ free, publicly available TV channels** from around the world (including **100+ Tamil channels**, 250 countries, major global & Indian languages, and 31 categories) using the open-source [`iptv-org`](https://github.com/iptv-org/iptv) directory.

No Python, Node.js, Electron, Android Studio, or Gradle is required to run or rebuild this project.

---

## Features

- **11,400+ Free Live Channels** — Tamil, India, and worldwide channels sorted by **country**, **language**, and **category** (News, Movies, Entertainment, Sports, Music, Kids, Documentary, Religious, Education, etc.)
- **Built-in CORS-Free HLS Proxy** — Local loopback HTTP server (`127.0.0.1`) fetches `.m3u8` playlists and rewrites relative segment/key URLs on the fly so streams play smoothly without browser CORS or mixed-content errors (toggle **Proxy / Direct** anytime)
- **Bilingual UI (தமிழ் / EN)** — One-click switch between Tamil and English
- **Favorites & Recently Watched** — Saved persistently on your device
- **Custom Playlists (`+ M3U சேர் / Add M3U`)** — Load any legal `.m3u` / `.m3u8` URL, local file, or direct stream URL
- **Player Controls** — Quality selector (`Auto` / detected HLS resolutions), Previous/Next channel, Volume/Mute, Picture-in-Picture, Theater Mode, Fullscreen, Grid/List view, and instant search
- **DASH Detection** — Detects `.mpd` (MPEG-DASH) streams that HLS.js cannot play and shows a clear message to skip or open in VLC
- **Tiny Single-File Builds**
  - `WorldTV-Portable.exe` (~295 KB) — All web assets gzip-embedded inside one standalone executable
  - `WorldTV-Setup.exe` (~372 KB) — Graphical Windows installer (no admin required)
  - `WorldTV.apk` (~317 KB) — Signed Android APK (Android 7.0–15 / API 24–34)

---

## Pre-built Downloads (`dist/`)

| File | Platform | Description |
| :--- | :--- | :--- |
| `dist/WorldTV-Setup.exe` | Windows 10/11 | Single-file installer. Installs to `%LOCALAPPDATA%\Programs\WorldTV\`, creates Desktop & Start Menu shortcuts, registers an uninstaller in Windows Installed Apps, and launches the app. |
| `dist/WorldTV-Portable.exe` | Windows 10/11 | Single-file portable app. Double-click to run directly with zero installation or extra folders. |
| `dist/WorldTV.apk` | Android 7.0+ | Signed APK (v2 + v3 signature scheme). Install directly on an Android phone/tablet. |
| `dist/WorldTV-Source.zip` | All | Complete Windows + Android source code archive (excludes build caches and signing keystore). |

### Installing on Windows
1. Double-click **`WorldTV-Setup.exe`** (or run **`WorldTV-Portable.exe`** directly).
2. If Windows SmartScreen warns *"Windows protected your PC"* (because the file is not commercially code-signed), click **More info → Run anyway**.
3. Requires Microsoft Edge or Google Chrome (pre-installed on Windows 11).

### Installing on Android
1. Copy **`WorldTV.apk`** to your phone and open it.
2. When prompted, allow **"Install unknown apps"** for your file manager or browser.
3. Open **World TV** from your app drawer. Tap fullscreen on the video player to rotate into landscape immersive mode.

---

## Project Structure

```text
world-tv/
├── src/
│   ├── WorldTV.cs               # Windows backend (TcpListener HTTP server, M3U parser, HLS proxy, embedded resource loader)
│   └── Setup.cs                 # Windows Setup installer GUI (WinForms, shortcut creation, uninstall registration)
├── www/                         # Shared frontend UI (used by both Windows and Android)
│   ├── index.html               # App layout & modals
│   ├── styles.css               # Dark cinema theme & responsive design
│   ├── app.js                   # HLS.js player, search, filters, favorites, recents, custom M3U, keyboard shortcuts
│   ├── hls.min.js               # Bundled HLS.js v1 library
│   └── logo.png                 # 256×256 app logo
├── android/                     # Native Android APK project (no Gradle required)
│   ├── AndroidManifest.xml      # App metadata, permissions, cleartext config (minSdk 24, targetSdk 34)
│   ├── src/com/worldtv/app/
│   │   ├── MainActivity.java    # Hardware-accelerated WebView, landscape fullscreen, file chooser, keep-screen-on
│   │   └── LocalServer.java     # Embedded Java HTTP server & CORS-free HLS proxy mirroring WorldTV.cs
│   ├── res/
│   │   ├── mipmap-*/            # Launcher icons (mdpi–xxxhdpi)
│   │   ├── values/              # App name & dark theme styles
│   │   └── xml/                 # network_security_config.xml (allows HTTP loopback + IPTV streams)
│   ├── assets/www/              # Synced copy of www/ bundled inside the APK
│   └── build-apk.ps1            # Compiles, repacks (uncompressed resources.arsc + forward slashes), aligns & signs APK
├── make-icon.ps1                # Generates multi-size build/icon.ico & www/logo.png
├── build.ps1                    # One-click rebuild script for WorldTV-Portable.exe & WorldTV-Setup.exe
├── dist/                        # Shareable outputs (.exe, .apk, .zip)
└── README.md
```

---

## Rebuilding from Source

### 1. Rebuild Windows EXEs

Requires **Windows 10/11** (uses the built-in `.NET Framework 4.x` compiler at `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`):

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

This generates:
- `build\icon.ico` and `www\logo.png` (if missing)
- `dist\WorldTV-Portable.exe`
- `dist\WorldTV-Setup.exe`

#### Installer CLI Flags (`WorldTV-Setup.exe`)
- `--silent` or `/S` — Silent install without GUI
- `--dir="C:\Custom\Path"` — Custom install directory
- `--no-shortcuts` — Skip Desktop & Start Menu shortcuts
- `--no-reg` — Skip Windows Uninstall registry entry
- `--no-launch` — Do not launch after installation

### 2. Rebuild Android APK

Requires **JDK 17** (`javac`, `keytool`, `java`) and **Android SDK Build-Tools + Platform 34** (`aapt2`, `d8`, `zipalign`, `apksigner`). Update `$toolsDir` in `android\build-apk.ps1` if your SDK is stored elsewhere, or ensure `javac` and `ANDROID_HOME` are configured:

```powershell
powershell -ExecutionPolicy Bypass -File .\android\build-apk.ps1
```

Output: `dist\WorldTV.apk` (aligned with `zipalign -f -p 4`, `resources.arsc` stored uncompressed for Android 11+, signed with v2 & v3 schemes).

---

## Keyboard Shortcuts (Windows)

| Key | Action |
| :--- | :--- |
| `Space` / `K` | Play / Pause |
| `F` | Toggle Fullscreen |
| `M` | Mute / Unmute |
| `↑` / `↓` (or `PageUp` / `PageDown`) | Previous / Next Channel |
| `/` | Focus Search Box |
| `Esc` | Close Modal / Exit Theater Mode |

---

## Troubleshooting

- **A channel won't play / keeps loading** — Some public IPTV streams go offline or are geo-restricted. Click **Retry**, toggle **Proxy / Direct** mode, or skip to the **Next Channel**.
- **DASH (`.mpd`) channels** — Browser/WebView HLS.js does not play `.mpd` streams natively. Open the copied URL in **VLC** (Windows/Android) or pick another channel.
- **No channels appear on startup** — Check your internet connection and click the **Refresh** button in the top bar. Cached playlists are stored locally in `%APPDATA%\WorldTV\cache` (Windows) or the app cache directory (Android).
- **Uninstall on Windows** — Use **Windows Settings → Apps → Installed apps → World TV**, or run `%LOCALAPPDATA%\Programs\WorldTV\Uninstall.ps1`.

---

## Legal & Privacy Notice

- This app does **not** host, store, or re-broadcast copyrighted paid TV channels. It only indexes free, publicly available streams provided by the community-maintained [`iptv-org`](https://github.com/iptv-org/iptv) project.
- Paid/encrypted subscription channels are not included unless you add your own legal `.m3u` / `.m3u8` playlist via **+ M3U சேர் / Add M3U**.
- All settings, favorites, recents, and custom playlists are stored locally on your device — no analytics, accounts, or tracking.
