<div align="center">

# Procedia Studio

**100% Offline Windows Desktop App for Technical SOP Manuals, Machine Photo Guides & Full HD Auto-Zoom Videos**

*The free, zero-cloud alternative to Scribe, Tango, and Screen Studio — built for engineering, PLC/HMI automation, IT support, QA, and plant documentation.*

<p>
  <a href="https://github.com/MiqueasSilva/Procedia/releases/latest">
    <img src="https://img.shields.io/github/v/release/MiqueasSilva/Procedia?style=for-the-badge&color=38bdf8&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/MiqueasSilva/Procedia/releases">
    <img src="https://img.shields.io/github/downloads/MiqueasSilva/Procedia/total?style=for-the-badge&color=10b981&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20No%20Cloud-f59e0b?style=for-the-badge" alt="100% Offline" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Copyright-%C2%A9%202026%20Miqueas%20Silva-64748b?style=for-the-badge" alt="Copyright Miqueas Silva" />
  </a>
</p>

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.es.md">Español (Guía en Español)</a>
</p>

<p>
  <a href="https://github.com/MiqueasSilva/Procedia/releases/latest">
    <strong>Download Procedia Studio v2.0.0 for Windows &rarr;</strong>
  </a>
</p>

</div>

---

## Why Procedia Studio?

Most step-capture and screen-recording tools require monthly per-seat subscriptions and upload sensitive screenshots, internal IP addresses, and machine configurations to third-party servers. **Procedia Studio** runs completely locally on your Windows PC.

| Feature | Procedia Studio | Scribe / Tango | Screen Studio (macOS) |
|---|---|---|---|
| **100% Offline (No Cloud / No Account)** | ✅ Local storage & local password | ❌ Cloud-only | ⚠️ macOS-only |
| **Price** | ✅ Free (`All Rights Reserved` desktop build) | 💰 Monthly per user | 💰 Paid license |
| **Step-by-Step Click Capture + Windows OCR** | ✅ Native offline Windows OCR | ✅ Cloud OCR | ❌ Video only |
| **Mix Real Machine / Panel Photos + Custom Zoom Point** | ✅ Built-in | ❌ Not designed for plant photos | ❌ |
| **Continuous Video + Smooth Pointer Auto-Zoom** | ✅ Built-in 1080p studio | ❌ | ✅ |
| **Built-in Audio Recorder & Timeline Cutter (`Del` key + `Ctrl+Z`)** | ✅ Trim, split & sync voice per step | ❌ | ⚠️ Basic |
| **Export Formats** | PDF A4, Video (`.mp4`/`.webm`), Self-contained HTML, Markdown, `.sop.json` | Web link / Pro PDF | Video |
| **Platform** | Windows 10 / 11 (x64) | Browser extension / Desktop | macOS only |

> **App Interface Language:** The current UI is written in **Spanish** with clear icons and an interactive spotlight tour (`Paseo Interactivo`) so anyone can learn the workflow in 2 minutes.

---

## Download & Installation (Windows 10 / 11 — 64-bit)

1. Go to **[Releases (Latest)](https://github.com/MiqueasSilva/Procedia/releases/latest)**.
2. Choose one of the two official binaries:
   - **`ProcediaStudio_2.0.0_x64-setup.exe`** *(Recommended)* — Standard Windows installer with Start Menu / Desktop shortcuts and embedded WebView2 bootstrapper.
   - **`ProcediaStudio_2.0.0_Portable.exe`** — Single-file portable executable (no installation required).
3. Launch the app and set up your **local password** (stored only on your machine using SHA-256 + unique salt).

> **Windows Defender SmartScreen Note:** Because this independent release does not yet carry a paid commercial EV Code Signing certificate, Windows may display *"Windows protected your PC"* on first launch. Click **"More info" → "Run anyway"**, or verify the binary integrity using the SHA-256 checksums below.

### SHA-256 Checksums (`v2.0.0`)

Verify authenticity in PowerShell with `Get-FileHash <filename> -Algorithm SHA256`:

| File | SHA-256 |
|---|---|
| `ProcediaStudio_2.0.0_x64-setup.exe` | `ECD6C243441FC98EAEBFA89B49B79A50AE72E1124FA1A3AE26830BECC454B198` |
| `ProcediaStudio_2.0.0_Portable.exe` | `D7D411B67BE8C8C51FAD1F34E39BAE201B13AAFAAEF14478F537D839415398F4` |

---

## Core Capabilities

- **1. Step-by-Step SOP Capture (`Captura por Pasos`)**
  Automatically captures screenshots on every click or `Enter`, extracts button/field labels via **native Windows OCR**, lets you monitor active window / cursor screen / multi-monitor setups, and optionally records your microphone with live level metering.
- **2. Continuous Video + Pointer Auto-Zoom (`Video + Foco de Puntero`)**
  Records screen + cursor coordinates and click timestamps so you can add, move, resize, or delete smooth zoom focus blocks in the built-in 1080p editor.
- **3. Real Plant / Machine Photos (`Manual con Fotos Reales`)**
  Create manuals from real camera photos of control cabinets, PLCs, HMIs, or machinery, and optionally click **"Marcar Punto de Zoom"** on a specific terminal or button to generate a detail crop.
- **4. Full Annotation & Privacy Canvas**
  Draw arrows, highlight boxes, numbered badges, and **blur rectangles** to hide passwords, IP addresses, or confidential client info, plus structured Safety Warning / Technical Note / Prerequisite callouts.
- **5. Internal Video & Audio Sync Studio**
  When a step manual includes voice recording, Procedia opens its Full HD timeline studio so you can split audio at the playhead, delete unwanted cuts with the **`Delete` (`Supr`)** key, adjust step durations, or undo with **`Ctrl + Z`**. If no voice was recorded, video exports directly out of the app.
- **6. Project Organization, Interactive Tour & One-Click Sharing**
  Group manuals and videos by project folders, filter by date range or type, run the built-in **Interactive Spotlight Tour**, and export to **A4 PDF**, **1080p MP4/WebM**, **Self-contained HTML**, **Markdown + `./assets`**, or share via **WhatsApp Web** / **Outlook**.

---

## Global Recording Hotkeys

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + S` | Capture manual step |
| `Ctrl + Shift + P` | Pause / resume recording & microphone |
| `Ctrl + Shift + X` | Stop recording and open editor |
| `Supr` / `Delete` | Remove selected audio or zoom segment in timeline |
| `Ctrl + Z` | Undo changes in step/audio/video studio |

*(All shortcuts, OCR language, and capture scope can be customized in Preferences).*

---

## Copyright & License

**© 2026 MS · Miqueas Silva** — All rights reserved.  
See [LICENSE](LICENSE) for full terms.
