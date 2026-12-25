[English](README.md) | [ภาษาไทย](README.th.md)

<p align="center">
  <img src="assets/logo.png" alt="NowSpin Logo" width="110" />
</p>

<h1 align="center">NowSpin v2 — Tactile Music Widget for Windows 11</h1>

<p align="center">
  <strong>Lightweight, Frosted-Clear Desktop Music Widget Powered by Tauri v2, Rust &amp; Native Windows SMTC</strong>
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9N1MC4HW7R8V">
    <img src="https://img.shields.io/badge/Microsoft_Store-Download_Now-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft Store" />
  </a>
  <a href="https://nowspin.netlify.app">
    <img src="https://img.shields.io/badge/Website-nowspin.netlify.app-F97316?style=flat-square&logo=netlify&logoColor=white" alt="Website" />
  </a>
  <img src="https://img.shields.io/badge/Tauri-v2-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri v2" />
  <img src="https://img.shields.io/badge/Rust-Core_Backend-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Windows_11-SMTC_%26_Win32-0078D6?style=flat-square&logo=windows11&logoColor=white" alt="Windows 11" />
</p>

> **Closed-Source Showcase:** NowSpin is live on the **[Microsoft Store](https://apps.microsoft.com/detail/9N1MC4HW7R8V)** and **[nowspin.netlify.app](https://nowspin.netlify.app)**. The underlying source code is kept in a private repository to protect intellectual property; a full code walkthrough is available upon request during internship interviews.

---

## Overview

**NowSpin** (`v2.0.0`) is a native, local-first **Windows 11 floating music widget** built with **Tauri v2 (Rust)** and **React 19**. It connects directly to **Windows System Media Transport Controls (SMTC)** via WinRT—working seamlessly with **Spotify, YouTube Music, Apple Music, Chrome, Edge, TIDAL, and VLC** with **zero logins, zero API keys, and zero background servers**.

### Key Highlights
- **Universal Windows SMTC Integration (`smtc.rs`):** Event-driven WinRT listener that updates track info, playback state, seek timeline, and album art automatically across desktop players and browsers—no polling loops.
- **4 Tactile GPU-Accelerated Skins:**
  - **Minimal Glass (Free):** Airy frosted card with crossfading artwork, hover cover controls, and unobstructed progress scrubber.
  - **Dynamic Pill (Pro):** Sleek top-edge capsule that expands smoothly downward on hover or track changes.
  - **Vinyl Turntable (Pro):** Matte album sleeve, sliding micro-grooved spinning record, and an articulated tonearm that lifts and drops between tracks.
  - **Retro Cassette (Pro):** Translucent smoked-acrylic shell with dual rotating toothed spools, tinted paper label, and integrated tape scrubber.
  *(Includes a 3-minute daily live desktop preview of all Pro skins before unlocking.)*
- **Glass Tones, Adaptive Ambient Glow & 6-Point Snap:** Instant `Clear / Dark / Light` switching for any wallpaper, palette-matched ambient glow orbs, and multi-monitor DPI-aware corner/edge snapping.
- **Native Win32 Power Modes:**
  - **Desk Showcase:** Pins directly to your desktop wallpaper so it survives `Win+D`.
  - **Ghost Mode:** True click-through overlay (`WS_EX_TRANSPARENT`) with guaranteed global shortcut recovery (`Ctrl+Alt+M`) and System Tray toggle.
  - **Fullscreen Auto-Hide:** Uses `SHQueryUserNotificationState` to hide automatically during fullscreen games and video playback.
- **Daily Driver Controls & Zero-Idle-RAM Settings:** Mouse-wheel system volume control with translucent floating Volume HUD (Core Audio), Ignore Apps blacklist, and a compact `400×580` Settings window destroyed on close to free memory immediately.

---

## App & UI Walkthrough

### 1. Hero Vinyl Turntable on Desktop
Matte album sleeve with a sliding grooved vinyl record and animated tonearm, blending softly with adaptive album-palette glow on dark Windows 11 wallpapers.

![NowSpin Vinyl Turntable Hero](assets/hero-showcase.png)

### 2. Four Tactile Skins — Free & Pro Lifetime
Switch instantaneously between **Minimal Glass**, **Dynamic Pill**, **Vinyl Turntable**, and **Retro Cassette** with pure CSS GPU animations that pause cleanly when playback pauses.

![NowSpin Four Skins Showcase](assets/four-skins.png)

### 3. Compact Settings Utility Studio & Inline Volume HUD
Manage behavior modes (`Top Island`, `Desk Showcase`, `Ghost Mode`), skin previews, glass tones, and screen snap anchors from a lightweight utility window that releases its WebView resources on close.

![NowSpin Settings and Widget](assets/settings-studio.png)

### 4. Crisp Legibility on Light & Pastel Wallpapers
The **Light** glass tone tunes text contrast, borders, and surface depth automatically so the widget stays effortless to read on bright desktop setups.

![NowSpin Light Desktop Mode](assets/light-desktop.png)

---

## System Architecture

```mermaid
flowchart LR
    subgraph OS["Windows 11 Media & Audio"]
        PLAYERS["Spotify · YouTube Music\nApple Music · Chrome · Edge · VLC"]
        SMTC["Windows SMTC\n(WinRT Media_Control)"]
        AUDIO["Core Audio Endpoint\n(Default Volume)"]
        SHELL["Win32 Shell / DWM\n& Notification State"]
    end

    subgraph Rust["Tauri v2 Rust Core (src-tauri/src/)"]
        SMTC_RS["smtc.rs\nEvent-Driven Listener"]
        CACHE["color.rs\nblake3 + lru ArtCache"]
        WIN["window_mgr.rs\nWin+D / Ghost Mode / Snap"]
        VOL["volume.rs & fullscreen.rs\nVolume + Auto-Hide"]
        LIC["store_license.rs\nMSIX Durable Add-on"]
    end

    subgraph UI["React 19 + TypeScript + Zustand"]
        WIDGET["WidgetShell & 4 Skins\n(GPU CSS + Scrubber + HUD)"]
        SETTINGS["SettingsApp Window\n(400×580, Destroyed on Close)"]
    end

    PLAYERS --> SMTC
    SMTC --> SMTC_RS
    SMTC_RS --> CACHE
    AUDIO <--> VOL
    SHELL <--> WIN
    SHELL --> VOL
    SMTC_RS -->|"Tauri Events"| WIDGET
    CACHE -->|"Custom Protocol"| WIDGET
    VOL <-->|"IPC Commands"| WIDGET
    LIC --> WIDGET
    SETTINGS <-->|"Config Patch IPC"| WIN
    WIN --> WIDGET
```

---

## Engineering Challenges & Solutions

| Challenge | Engineering Solution |
| :--- | :--- |
| **Eliminating Base64 Album Art IPC Bloat** | Implemented an in-memory `ArtCache` in `color.rs` keyed with **`blake3`** hashing and **`lru`** eviction, serving decoded artwork to the WebView over a custom Tauri HTTP protocol instead of serializing large Base64 strings through IPC. |
| **Win32 Desktop Pinning & Safe Click-Through** | Used Win32 windowing in `window_mgr.rs` to pin the widget behind normal apps while surviving `Win+D` (**Desk Showcase**), paired `WS_EX_TRANSPARENT` click-through (**Ghost Mode**) with a guaranteed `Ctrl+Alt+M` recovery shortcut and Tray toggle so users can never be locked out. |
| **Zero-Polling Efficiency & Fullscreen Awareness** | Connected directly to event-driven WinRT SMTC callbacks, paused CSS GPU animations when tracks pause or hide, detected fullscreen apps via `SHQueryUserNotificationState`, and destroyed the Settings WebView on close for minimal idle footprint. |
| **Microsoft Store MSIX Durable Add-on Licensing** | Integrated `Windows::Services::Store` in `store_license.rs` to unlock `NowSpin Pro Lifetime` (`9P63WWSSC5TT`) natively with zero custom backend servers, cleanly stripping developer license toggles in Store release builds. |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Native Backend** | **Rust**, **Tauri v2**, `windows` crate (`0.61` WinRT SMTC, Win32 DWM/GDI, Core Audio, `Services_Store`), `blake3`, `lru`, `image` |
| **Frontend UI** | React 19, TypeScript 5.8, Tailwind CSS v4, Zustand 5, Lucide React, Vite 8 |
| **Desktop Integrations** | System Tray, Global Shortcuts (`Ctrl+Alt+M`), Autostart, Persistent Store, Single Instance |
| **Distribution** | [Microsoft Store (`9N1MC4HW7R8V`)](https://apps.microsoft.com/detail/9N1MC4HW7R8V) (Packaged x64 MSIX), Netlify ([nowspin.netlify.app](https://nowspin.netlify.app)) |

---

<p align="center">
  <sub>© 2026 NowSpin · <a href="https://apps.microsoft.com/detail/9N1MC4HW7R8V">Microsoft Store</a> · <a href="https://nowspin.netlify.app">Website</a> · <a href="README.th.md">อ่านเอกสารภาษาไทย</a></sub>
</p>
