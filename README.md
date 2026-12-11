<div align="center">

# ⇄ LocalDrop

**Send files between your PC and phone over your own Wi-Fi or hotspot.**
No internet. No cables. No app to install on the phone.

![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-45-47848F?style=flat-square&logo=electron&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?style=flat-square&logo=socket.io&logoColor=white)
![Offline](https://img.shields.io/badge/works-100%25%20offline-c8ff3d?style=flat-square&labelColor=14121f)

<img src="docs/screenshots/pairing-light.png" alt="LocalDrop pairing screen" width="720">

</div>

---

## Why LocalDrop?

Moving a video or a batch of photos from a phone to a PC usually means cloud uploads, USB cables, or chat apps that compress your files. LocalDrop skips all of that:

1. Open LocalDrop on the PC. It shows a **QR code** and a **6-digit code**.
2. Scan the QR with the phone camera. The phone opens LocalDrop in its browser. Nothing to install.
3. Drag files in. They travel directly between your devices over the local network and never touch the internet.

It works in both directions (PC → phone and phone → PC), with several files at once.

## Features

| | |
|---|---|
| **Two-way transfer** | PC ↔ iPhone or Android, multiple files at once |
| **Easy pairing** | QR code, 6-digit code, or a copied link |
| **Password protection** | Optional password (scrypt-hashed); 5 wrong tries lock the connection |
| **Expiring codes** | Pairing code refreshes every 5 minutes while nobody is connected |
| **Live progress** | Per-file speed and time left, overall progress, pause, cancel, retry |
| **Resilient** | Chunked uploads retry automatically and resume after short Wi-Fi drops |
| **Both connection types** | Same Wi-Fi router, or a phone hotspot with no router at all |
| **Auto-save on PC** | Received files go to `Downloads\LocalDrop` (changeable) |
| **Activity history** | Recent transfers with an "Open folder" shortcut |
| **Dark mode** | Light, dark, or follow Windows |
| **Accessible** | Keyboard friendly, labelled progress bars, reduced-motion support |
| **Private by design** | No accounts, no analytics, no external requests, fonts and QR library bundled |

<div align="center">
<img src="docs/screenshots/transfers-dark.png" alt="Transfers in dark mode" width="560">
&nbsp;
<img src="docs/screenshots/phone.png" alt="Phone layout" width="170">
</div>

## Download (end users)

Grab the latest `LocalDrop-Windows-App.zip` from the [**Releases**](../../releases) page, extract it, and double-click `LocalDrop.exe`. No Node.js or command line needed.

> **Windows Firewall:** on first launch Windows asks whether to allow LocalDrop. Choose **Allow access** (Private networks), otherwise the phone cannot connect.

## Quick start (developers)

Requirements: **Node.js 20+** and npm.

```bash
git clone https://github.com/sahi19484/LocalDrop.git
cd LocalDrop
npm install

npm run app      # open the desktop app (Electron)
npm start        # or run only the server: http://localhost:3001
```

### Build the Windows installer

Run this **on a Windows machine**:

```bash
npm run dist
```

Output in `dist/`:

- `LocalDrop-Setup-<version>.exe`: installer with desktop and Start menu shortcuts
- `LocalDrop-Portable-<version>.exe`: single file, no install

> Building the NSIS installer on Linux or macOS needs Wine. Building on Windows is the simplest path.

## How to use

1. Connect the PC and phone to the **same Wi-Fi**, or turn on the phone **hotspot** and join it from the PC.
2. Open LocalDrop on the PC.
3. Scan the QR code with the phone camera and tap the link, **or** open `http://<pc-address>:3001` on the phone and type the 6-digit code.
4. Choose or drag files on either device. Receiving devices get a **Save** button (the PC saves automatically).

**iPhone tips:** keep Safari open with the screen on while sending (iOS pauses background tabs). Saved files appear in **Files → Downloads**.

## How it works

```
┌────────────── PC ───────────────┐            ┌──── Phone (browser) ────┐
│  Electron window (UI)           │            │  Same web UI over HTTP  │
│  Express + Socket.IO server ◄───┼── Wi-Fi ───┼──► http://<pc-ip>:3001  │
│  Temp storage for in-flight files│           └─────────────────────────┘
└─────────────────────────────────┘
```

- **Server** (`server.js`): Express serves the UI; Socket.IO handles sessions, device list, live progress and connection health. If port 3001 is busy it picks the next free port.
- **Sessions:** the first device creates a session with a random 6-digit code. Each device gets a private token. After a short disconnect a device can resume its session (2-minute grace period).
- **Transfers:** files are cut into chunks (64/256/512 KB, default 256 KB) and uploaded with `PUT /chunk/...`. Each chunk is streamed to disk at its byte offset, so large files never sit in memory. Failed chunks retry with backoff and continue where they stopped.
- **Receiving:** the other device downloads from `GET /download/...`. On the desktop app, Electron saves the file straight into the chosen folder.
- **Cleanup:** temporary files are deleted when everyone leaves the session or the app quits.

## Project structure

```
LocalDrop/
├── main.js            Electron main process (window, auto-save, folder dialogs)
├── preload.js         Safe bridge between the window and the main process
├── server.js          Express + Socket.IO server (pairing, chunk upload, download)
├── public/
│   ├── index.html     UI markup
│   ├── app.js         UI logic (plain JavaScript, no framework or build step)
│   ├── style.css      Styles, light and dark themes
│   ├── fonts/         Bundled font (works offline)
│   └── vendor/        Bundled QR code library
├── build/icon.png     App icon
├── docs/screenshots/  README images
└── package.json       Scripts and electron-builder config
```

## Tech stack

Electron · Node.js · Express · Socket.IO · plain HTML/CSS/JavaScript · `qrcode-generator` · electron-builder

## Security and privacy

- Nothing leaves your local network, and there is no telemetry.
- Traffic on the local network is plain HTTP (not encrypted). On shared networks such as cafés or hotels, turn on the **password** before pairing.
- Passwords are hashed with scrypt and compared in constant time. Session tokens are random 128-bit values. Join attempts are limited to 5 wrong tries per connection.
- The Electron window runs with `contextIsolation` and `sandbox` on, `nodeIntegration` off, and blocks navigation away from the local page.

## Troubleshooting

| Problem | Fix |
|---|---|
| Phone can't open the page | Allow LocalDrop in Windows Firewall (Private networks). Make sure both devices are on the same network. |
| Works on the PC but not the phone on café or guest Wi-Fi | Many public networks block device-to-device traffic. Use the phone hotspot instead. |
| QR code points to the wrong address | Open **Connection details** and pick the right network (Wi-Fi or Hotspot). |
| Transfer stalls on iPhone | Keep Safari in the foreground with the screen on. |
| Code says "expired" | Codes refresh every 5 minutes. Use the newly shown code, or press **New code**. |

## Known limitations

- The Windows desktop app is the supported build. Dev mode (`npm run app`) runs anywhere Node and Electron run; installers are configured for Windows only.
- The `.exe` is not code-signed, so Windows SmartScreen may show a warning ("More info → Run anyway").
- The in-page camera scanner is intentionally absent: browsers block camera access on plain `http://` addresses. Use the phone's camera app.
- No end-to-end encryption and no checksum verification yet.

## Roadmap

- [ ] SHA-256 verification of received files
- [ ] "Allow this device?" approval prompt
- [ ] Send text and links between devices
- [ ] Folder drag and drop
- [ ] Installer that adds the Windows Firewall rule automatically
- [ ] Code signing and auto-update
- [ ] macOS build

## License

Copyright © 2026 Sahil Mungara. All rights reserved. See [LICENSE](LICENSE).
