[English](README.md) | [ภาษาไทย](README.th.md)

<p align="center">
  <img src="assets/logo.png" alt="NowSpin Logo" width="110" />
</p>

<h1 align="center">NowSpin v2 — Tactile Music Widget for Windows 11</h1>

<p align="center">
  <strong>วิดเจ็ตเพลงลอยบนหน้าจอ Windows 11 น้ำหนักเบา ดีไซน์กระจกฝ้า พัฒนาด้วย Tauri v2, Rust และ Windows SMTC</strong>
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

> **Closed-Source Showcase:** แอปนี้เปิดดาวน์โหลดจริงแล้วบน **[Microsoft Store](https://apps.microsoft.com/detail/9N1MC4HW7R8V)** และเว็บไซต์ **[nowspin.netlify.app](https://nowspin.netlify.app)** ซอร์สโค้ดหลักเก็บอยู่ใน Private Repository เพื่อป้องกันการคัดลอกโดยไม่ได้รับอนุญาต สามารถขอดู Code Walkthrough เพิ่มเติมได้ในรอบสัมภาษณ์ครับ

---

## ภาพรวมโปรเจกต์

**NowSpin** (`v2.0.0`) คือ **วิดเจ็ตแสดงเพลงบนเดสก์ท็อป Windows 11** แบบ Local-First พัฒนาด้วย **Tauri v2 (Rust)** คู่กับ **React 19** เชื่อมต่อตรงกับ **Windows System Media Transport Controls (SMTC)** ผ่าน WinRT จึงรองรับ **Spotify, YouTube Music, Apple Music, Chrome, Edge, TIDAL และ VLC** ได้ทันที **ไม่ต้องล็อกอิน ไม่ต้องใช้ API Key และไม่มีเซิร์ฟเวอร์ภายนอก**

### จุดเด่นหลัก
- **รองรับ Windows SMTC โดยตรง (`smtc.rs`):** รับสัญญาณเปลี่ยนเพลง สถานะเล่น/หยุด แถบเวลา และปกอัลบั้มแบบ Event-Driven โดยไม่ใช้ลูป Polling สิ้นเปลืองทรัพยากร
- **4 สกินเคลื่อนไหวลื่นด้วย GPU:**
  - **Minimal Glass (Free):** การ์ดกระจกฝ้าพร้อมอนิเมชันสลับปกเพลง ปุ่มควบคุมบนปก และแถบเลื่อนเวลาเพลง
  - **Dynamic Pill (Pro):** แคปซูลขอบจอบนที่กางลงอย่างนุ่มนวลเมื่อวางเมาส์หรือเปลี่ยนเพลง
  - **Vinyl Turntable (Pro):** ซองแผ่นเสียงพร้อมแผ่นไวนิลมีร่องที่เลื่อนออกมาหมุน และแขนเข็มที่ยก-วางจริงเมื่อเปลี่ยนเพลง
  - **Retro Cassette (Pro):** ตลับเทปอะคริลิกใสสีควันบุหรี่ แกนม้วนคู่หมุนตามจังหวะ ป้ายกระดาษไล่สีตามปก และแถบกรอเทป
  *(มีโหมดทดลองใช้สกิน Pro สดบนหน้าจอได้ฟรีวันละ 3 นาที)*
- **Glass Tones, Adaptive Ambient Glow & 6-Point Snap:** สลับโทน `Clear / Dark / Light` ให้กลมกลืนกับทุกวอลเปเปอร์, แสงออร่าปรับสีตามปกเพลง และปักมุม/ขอบจอ 6 ตำแหน่งรองรับหลายหน้าจอและ DPI
- **โหมดหน้าต่างระดับ Win32:**
  - **Desk Showcase:** ปักติดไว้กับวอลเปเปอร์ ไม่หายเมื่อกด `Win+D`
  - **Ghost Mode:** คลิกทะลุตัววิดเจ็ตได้ (`WS_EX_TRANSPARENT`) พร้อมคีย์ลัดปลดล็อก **`Ctrl+Alt+M`** และเมนู System Tray กันผู้ใช้กดติดล็อก
  - **Fullscreen Auto-Hide:** ซ่อนอัตโนมัติขณะเล่นเกมหรือดูวิดีโอเต็มจอผ่าน `SHQueryUserNotificationState`
- **ประหยัดแรมและใช้งานสะดวก:** หมุนลูกกลิ้งเมาส์ปรับเสียงระบบพร้อม Volume HUD, กรองแอปที่ไม่ต้องการ (Ignore Apps) และหน้าตั้งค่า `400×580` ที่ทำลาย WebView ทันทีเมื่อปิดเพื่อคืน RAM ทั้งหมด

---

## ตัวอย่างหน้าตาแอป (App Walkthrough)

### 1. Hero Vinyl Turntable บนหน้าจอเดสก์ท็อป
ซองแผ่นเสียงพร้อมแผ่นไวนิลหมุนและแขนเข็ม เสริมแสง Ambient Glow ที่ปรับสีตามปกอัลบั้มแบบนุ่มนวลบนพื้นหลังมืดของ Windows 11

![NowSpin Vinyl Turntable Hero](assets/hero-showcase.png)

### 2. สกินทั้ง 4 แบบ (Free & Pro Lifetime)
สลับใช้งานได้ทันทีระหว่าง **Minimal Glass**, **Dynamic Pill**, **Vinyl Turntable** และ **Retro Cassette** โดยอนิเมชัน GPU จะหยุดอัตโนมัติเมื่อหยุดเล่นเพลง

![NowSpin Four Skins Showcase](assets/four-skins.png)

### 3. หน้าตั้งค่ากะทัดรัด & Volume HUD
เลือกโหมดหน้าต่าง (`Top Island`, `Desk Showcase`, `Ghost Mode`), สกิน, โทนกระจก และตำแหน่งปักหน้าจอ 6 จุดได้จากหน้าต่างเดียวที่คืนหน่วยความจำทันทีหลังปิด

![NowSpin Settings and Widget](assets/settings-studio.png)

### 4. คมชัดทั้งบนวอลเปเปอร์สีสว่างและสีเข้ม
โทน **Light Glass** ปรับคอนทราสต์ข้อความ ขอบกระจก และความใสให้อ่านสบายตาแม้บนหน้าจอเดสก์ท็อปสีขาวหรือพาสเทล

![NowSpin Light Desktop Mode](assets/light-desktop.png)

---

## สถาปัตยกรรมระบบ (System Architecture)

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

## โจทย์ทางวิศวกรรมและแนวทางแก้ไข

| โจทย์ / ปัญหา | แนวทางแก้ไข |
| :--- | :--- |
| **ลดภาระ IPC จากการส่งรูปปกอัลบั้มแบบ Base64** | สร้าง `ArtCache` ในหน่วยความจำ (`color.rs`) ใช้ **`blake3`** ทำ hash และ **`lru`** จัดการแคช แล้วส่งรูปให้ WebView ผ่าน Custom HTTP Protocol ของ Tauri แทนการแปลง Base64 ผ่าน IPC |
| **ปักหน้าต่างทน `Win+D` และโหมดคลิกทะลุที่ปลอดภัย** | ใช้ Win32 API ใน `window_mgr.rs` ทำ **Desk Showcase** ให้รอดจาก `Win+D` และทำ **Ghost Mode** (`WS_EX_TRANSPARENT`) คู่กับคีย์ลัดปลดล็อก `Ctrl+Alt+M` และ System Tray เพื่อให้กดออกได้เสมอ |
| **ประหยัด CPU/GPU และซ่อนอัตโนมัติตอนเล่นเกม** | ใช้ Event-Driven WinRT SMTC แทน Polling, หยุด CSS animation ทันทีเมื่อ pause, เช็กโหมดเต็มจอด้วย `SHQueryUserNotificationState` และทำลายหน้าต่าง Settings เมื่อปิดเพื่อไม่กิน RAM |
| **ระบบซื้อครั้งเดียวบน Microsoft Store (MSIX)** | เชื่อมต่อ `Windows::Services::Store` ใน `store_license.rs` เพื่อตรวจสิทธิ์ `NowSpin Pro Lifetime` (`9P63WWSSC5TT`) โดยไม่ต้องมีเซิร์ฟเวอร์ และตัดสวิตช์สำหรับ Dev ออกจากบิลด์ Store ทั้งหมด |

---

## เทคโนโลยีที่ใช้ (Tech Stack)

| ชั้นระบบ | เทคโนโลยี |
| :--- | :--- |
| **Native Backend** | **Rust**, **Tauri v2**, `windows` crate (`0.61` WinRT SMTC, Win32 DWM/GDI, Core Audio, `Services_Store`), `blake3`, `lru`, `image` |
| **Frontend UI** | React 19, TypeScript 5.8, Tailwind CSS v4, Zustand 5, Lucide React, Vite 8 |
| **Desktop Integrations** | System Tray, Global Shortcuts (`Ctrl+Alt+M`), Autostart, Persistent Store, Single Instance |
| **Distribution** | [Microsoft Store (`9N1MC4HW7R8V`)](https://apps.microsoft.com/detail/9N1MC4HW7R8V) (Packaged x64 MSIX), Netlify ([nowspin.netlify.app](https://nowspin.netlify.app)) |

---

<p align="center">
  <sub>© 2026 NowSpin · <a href="https://apps.microsoft.com/detail/9N1MC4HW7R8V">Microsoft Store</a> · <a href="https://nowspin.netlify.app">เว็บไซต์</a> · <a href="README.md">View English Documentation</a></sub>
</p>
