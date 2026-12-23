<p align="center">
  <img src="assets/veyntic-icon.svg" alt="Veyntic Desktop Logo" width="96" height="96" />
</p>

<h1 align="center">Veyntic Desktop</h1>

<p align="center">
  <a href="README.md">English</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="RELEASE_NOTES.md">Release Notes</a>
</p>

**Veyntic Desktop** (`v1.1.1`, formerly *Nexora Desktop*) is a lightweight, native **Windows 11 x64 & macOS (Apple Silicon)** productivity hub. Crafted with pure native WPF on Windows and SwiftUI / AppKit on macOS (zero bloated third-party runtimes), Veyntic combines Acrylic / vibrancy glass, 1px specular borders, 9 curated themes, and instant 5-language switching into a unified **Dynamic Island Hub**, **Cross-Device LAN Drop**, **Offline Real-Time Speech Translation**, **Local Ollama AI & Macro Pipelines**, **Enhanced Clipboard & File Stash**, and **System Self-Healing Tools**.

---

## Installation

Download from the [Latest GitHub Release](https://github.com/charile201806/Veyntic-releases/releases/latest):

### Windows 11 x64
> Uses Windows 11's built-in `.NET Framework 4.8` (Build 22000 or later) — no extra runtime required.

- **Option 1: Windows Installer (Recommended)**
  1. Download [**Nexora-Setup.exe**](https://github.com/charile201806/Veyntic-releases/releases/latest/download/Nexora-Setup.exe) (filename kept for seamless auto-update compatibility).
  2. Double-click to launch the **Veyntic Desktop** setup wizard (no admin privileges required).
     - *If Windows SmartScreen appears*: click **More info** → **Run anyway** (see [SmartScreen Notice](#windows-smartscreen-notice)).
  3. Follow the prompts to install and create **Veyntic Desktop** Start Menu / Desktop shortcuts.
- **Option 2: Portable Version**
  1. Download **`NexoraDesktop-v1.1.1.zip`** from [GitHub Releases](https://github.com/charile201806/Veyntic-releases/releases/latest).
  2. Extract the entire ZIP to a non-system folder (e.g., `D:\Tools\Veyntic\`) and keep `Nexora.exe` + `Nexora.exe.config` together.
  3. Double-click `Nexora.exe` to launch **Veyntic Desktop**.

### macOS (Apple Silicon M1 / M2 / M3 / M4, macOS 13+)
1. Download [**Nexora-macOS-arm64.dmg**](https://github.com/charile201806/Veyntic-releases/releases/latest/download/Nexora-macOS-arm64.dmg).
2. Open the DMG (**Veyntic for Mac**) and drag **`Veyntic.app`** into **Applications**.
3. Open **Veyntic** from Applications and allow the requested local network / audio / accessibility permissions once (preserved permanently across future updates via stable code signing).

### Optional: Local AI (Ollama), Offline Speech & Browser Extension
To keep downloads lightweight, large AI and speech models are stored separately (`%LOCALAPPDATA%\Nexora\Models\` on Windows; `~/Library/Application Support/Nexora/Models/` on macOS — preserved seamlessly when upgrading from Nexora):
- **Local Ollama AI**: Install [Ollama](https://ollama.com/) (`http://127.0.0.1:11434`), then open **Preferences → Environment Check & Models** (or **AI Studio**) in Veyntic. Optional Gemini or OpenAI API keys are encrypted locally (Windows DPAPI / macOS Keychain).
- **Offline Real-Time Captions**: Open **Live Captions** and click **Install Fast ASR Engine** to set up SenseVoiceSmall / Sherpa-ONNX or `whisper.cpp` (Metal accelerated on Apple Silicon).
- **YouTube / Spotify Bilingual Sync (Chrome & Edge)**: Open **Live Captions → Open Extension Folder**, enable **Developer mode** in `chrome://extensions` or `edge://extensions`, and click **Load unpacked**.

### Updating & Uninstalling
- **One-Click In-Place Auto-Update**: Click **Check for Updates** or the green Dynamic Island badge to apply a SHA-256 verified in-place update — all settings, downloaded models, and macOS permissions remain intact.
- **Uninstall (Windows)**: Go to **Windows Settings → Apps → Installed apps → Veyntic Desktop → Uninstall** (or delete the extracted folder for portable mode).
- **Uninstall (macOS)**: Quit Veyntic from the menu bar and move `Veyntic.app` from `/Applications` to Trash.

---

## Core Highlights

### 1. Cross-Device LAN Drop (Windows ↔ macOS ↔ iPhone / Android)
- **Native LocalSend v2 Interoperability (HTTPS TLS)**: Automatically discovers and exchanges photos, videos, files, folders, and text with the free **LocalSend** app on **iPhone / iPad / Android** over LAN Multicast (`224.0.0.167:53317`) and encrypted HTTPS (`53317`) with cached self-signed RSA-2048 X.509 certificates — no mobile configuration changes needed.
- **Zero-App Mobile QR Web Drop**: Built-in mobile web app multiplexed on the existing LAN Drop port (`45877`) with high-contrast QR Code and one-time pairing token — scan with an iPhone or Android camera to stream photos/files/text both ways without installing any mobile app.
- **Zero-Config Multi-Channel Discovery**: Auto-starts in the background with directed subnet broadcast across all active IPv4 interfaces, limited broadcast, LAN Multicast (`239.255.45.87`), instant unicast `discover` replies, and **TCP Probe** (`IP` or `IP:Port`, auto-fallback to LocalSend) for strict corporate/campus Wi-Fi networks.
- **Beyond Single Files**: Send **multiple files**, **entire folders** (auto-zip & safe Zip-Slip-protected unzip), **instant text / URLs**, and **current clipboard content** (screenshots, images, links, or copied files) with drag-and-drop onto peer cards and a **Recent Received** quick-copy/open history.
- **Encrypted Clipboard Sync**: Optional AES-256-CBC cross-device clipboard sync with persistent device pairing IDs and one-click Windows Firewall rule setup (covering ports `45876/45877` & `53317`).

### 2. Dynamic Island Hub (Windows 11 & macOS)
- **Fluid Hover & Dialog Lock**: Hover the top edge pill to expand (auto-hides in fullscreen games), customize collapse speed (`0–600 ms`), and keep the Island locked open while selecting files/folders or transferring items.
- **Quick Gestures & Built-in Tools**: Scroll volume, middle-click media play/pause, live audio waveforms, Top-Edge File Dropzone (Offline OCR, lossless WebP, PDF merge), Screen Pin (`Alt + Shift + P`), Color Picker & Pixel Ruler, Region Screen Recorder (GIF / MP4), Focus Pomodoro, Window Layout Snapshots, and Session Persistence.

### 3. Offline Real-Time Speech Translation (`whisper.cpp` / SenseVoice)
- **Privacy-First Local ASR**: Captures system playback audio or microphone locally via `whisper.cpp` (Apple Silicon Metal / Windows) or Sherpa-ONNX (SenseVoiceSmall) without uploading audio.
- **Bilingual Live Captions & Streaming Sync**: Real-time original + translated captions, `.md` / `.txt` transcript export, Ollama summarization, and Chrome/Edge bilingual subtitle & lyrics sync for YouTube, YouTube Music, and Spotify.

### 4. Local Ollama AI & Macro Pipelines
- **Local-First AI Studio**: Native [Ollama](https://ollama.com/) integration (plus optional OpenAI & Gemini APIs), streaming chat, Local RAG document Q&A, and automatic idle VRAM unloading (`VramGuard`).
- **One-Click AI Macro Pipelines**: Chain multi-step prompts (*Summarize → Notes*, *Translate + Key Terms*, *Code Debug*, or custom pipelines).

### 5. Enhanced Clipboard & System Self-Healing
- **Searchable 30-Item Clipboard History**: Instant filtering, category tabs, ★ Pin to Top, and automatic API key / secret masking with optional 60-second auto-clear.
- **System Self-Healing**: Force-quit hung apps (core OS process protected), unlock locked file handles (`rstrtmgr.dll` on Windows / `lsof` on macOS), scheduled shutdown/sleep countdown pill, and anonymized diagnostics export.

---

## Default Keyboard Shortcuts & Languages

- **Instant 5-Language Switching (No Restart)**: Go to **Preferences → Appearance & Language** for **Auto**, **English**, **繁體中文**, **简体中文**, **日本語**, and **한국어**.
- **Expand / Collapse Dynamic Island**: `Ctrl + Alt + N` (Win) / `⌥ + ⌘ + N` (macOS)
- **Command Palette**: `Ctrl + Alt + K` (Win) / `⌥ + ⌘ + K` (macOS)
- **Control Center**: `Ctrl + Alt + Space` (Win) / `⌥ + ⌘ + Space` (macOS)
- **Pin Screen Region / Offline OCR (Windows)**: `Alt + Shift + P` / `Alt + S`
- **Pause / Resume Overlays**: `Ctrl + Alt + Shift + F10` (Win) / `⌥ + ⌘ + ⇧ + F10` (macOS)

---

## Windows SmartScreen Notice

Because **Veyntic Desktop** is an independent free release without a commercial EV code-signing certificate, Windows Defender SmartScreen may display **"Windows protected your PC"** on first launch:
1. Verify the file's `SHA-256` hash against the checksum published on the [GitHub Release page](https://github.com/charile201806/Veyntic-releases/releases/latest).
2. Click **"More info"** → **"Run anyway"** to launch Veyntic Desktop.

---

## Issues & Feedback

Found a bug or have a feature request? Please open an issue on [GitHub Issues](https://github.com/charile201806/Veyntic-releases/issues) with reproduction steps, OS version, and (optionally) an anonymized diagnostic report from **Environment Check & Models → Export Diagnostics**.
