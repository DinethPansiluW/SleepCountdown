<div align="center">
  <img src="images/icon.png" alt="Sleep Countdown Logo" width="110" height="110" />
  <h1>Sleep Countdown</h1>
  <p><strong>A fast, lightweight Windows desktop sleep timer that automatically puts your computer to sleep when the countdown reaches <code>00:00</code> and exits cleanly.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Version-2.4.4-0ea5e9?style=for-the-badge" alt="Version 2.4.4" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0284c7?style=for-the-badge&logo=windows" alt="Windows 10/11" />
    <img src="https://img.shields.io/badge/Built%20With-Electron%20%2B%20React%20%2B%20TypeScript-1e293b?style=for-the-badge" alt="Electron + React + TypeScript" />
    <img src="https://img.shields.io/badge/License-Apache--2.0-22c55e?style=for-the-badge" alt="License Apache-2.0" />
  </p>
</div>

---

## Overview

**Sleep Countdown** is a sleek, dark-themed Windows utility built for effortless automated sleep scheduling. Whether you are stepping away from your desk, finishing a download, or falling asleep to media, Sleep Countdown counts down with a smooth 60fps progress gauge, puts your PC to sleep right at `00:00`, and closes itself immediately so your screen stays completely clean when you wake your laptop back up.

---

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <strong>Main Countdown Dashboard</strong><br /><br />
      <img src="images/dashboard.jpg" alt="Main Countdown Dashboard" width="100%" />
    </td>
    <td align="center" width="33%">
      <strong>Time Editor Modal</strong><br /><br />
      <img src="images/time-editor.jpg" alt="Time Editor Modal" width="100%" />
    </td>
    <td align="center" width="33%">
      <strong>About &amp; Developer Info</strong><br /><br />
      <img src="images/about-dialog.jpg" alt="About Dialog" width="100%" />
    </td>
  </tr>
</table>

---

## Key Features

- **Instant Launch & Lightweight Footprint**: Optimized single-instance Electron launcher with V8 bytecode caching and a compact `~1.3 MB` application archive for rapid startup on double-click.
- **Automated Windows Sleep + Clean Exit**: Executes Windows system suspend (`rundll32.exe powrprof.dll,SetSuspendState 0,1,0`) at `00:00` and exits the app simultaneously—so the countdown dashboard never lingers after waking your computer.
- **60fps Dynamic Progress Ring**: Smooth color-interpolated arc transitioning from vibrant green (`100%`) to amber gold (`50%`) to red (`0%`) around a clear `MM:SS` tabular display.
- **Instant Time Editing (`MM:SS`)**: Click directly on the timer or press **`E`** to set any custom duration (minimum `00:03`).
- **Default Muted Audio with Persistent Memory**: Starts silently muted by default; toggling audio unmuted/muted and editing your preferred duration are automatically saved across sessions.
- **Zero-Elevation Per-User Installer**: Configured with `asInvoker` execution level—installs cleanly into user AppData with no UAC Administrator prompt.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :---: | :--- |
| **`Space`** | Pause or Resume the active countdown |
| **`E`** | Cancel the timer and open the Time Editor modal |
| **`Esc`** | Cancel and reset the timer (or close open modals) |
| **`Enter`** | Apply new time inside the Time Editor |

---

## Installation & Usage

### Option 1: Download Ready-to-Use Windows Build
1. Go to the [**Releases**](../../releases) page.
2. Download **`Sleep Countdown Setup 2.4.4.exe`** (or extract the `.zip` archive).
3. Run the installer—shortcuts are created automatically on your Desktop and Start Menu.

### Option 2: Build from Source (Windows)

**Prerequisites:** [Node.js](https://nodejs.org/) (v20+ recommended)

```bash
# 1. Clone the repository
git clone https://github.com/DinethPansiluW/Sleep-Countdown.git
cd Sleep-Countdown

# 2. Install dependencies (clean, 0 audit vulnerabilities)
npm install

# 3. Run the desktop app locally
npm start

# 4. Build Windows installer & standalone executables into release/
npm run dist
```

After `npm run dist` completes, find your packaged executables inside the **`release/`** folder:
- `release/Sleep Countdown Setup 2.4.4.exe` — One-click Windows NSIS installer
- `release/win-unpacked/Sleep Countdown.exe` — Unpacked desktop executable with merged multi-resolution icon

---

## Tech Stack

- **Desktop Runtime:** Electron `45` (IPC bridge, single-instance lock, native sleep execution)
- **Frontend UI:** React `19`, TypeScript, Tailwind CSS `v4`, Lucide Icons
- **Bundler & Packaging:** Vite `8`, `electron-builder`, `resedit` (automated PE icon injection)

---

## Developer

Created by **Dineth Pansilu Wickramasinghe** (`@DinethPansiluW`)

- **GitHub:** [@DinethPansiluW](https://github.com/DinethPansiluW)
- **LinkedIn:** [Dineth Pansilu](https://www.linkedin.com/in/dinethpansiluw)
- **Telegram:** [@DinethPansiluW](https://t.me/DinethPansiluW)
- **Facebook:** [@DinethPansiluW](https://facebook.com/DinethPansiluW)
- **Instagram:** [@DinethPansiluW](https://instagram.com/DinethPansiluW)

---

<p align="center"><sub>© 2026 Dineth Pansilu Wickramasinghe · Licensed under the Apache-2.0 License</sub></p>
