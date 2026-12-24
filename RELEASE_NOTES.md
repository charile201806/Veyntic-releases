# Veyntic Desktop v1.2.1 Release Notes

> **Full Veyntic Binary & Package Rename (Seamless Auto-Migration)** + all v1.2.0 Dynamic Island redesign, LAN Drop / LocalSend overhaul, and cross-platform stability fixes.

## What's New (`v1.2.1` · English)

- **Official Veyntic Binary & Release File Naming (Windows 11 & macOS)**:
  - Renamed all release artifacts and Windows executables from legacy `Nexora*` to **`Veyntic.exe`**, **`Veyntic-Setup.exe`**, **`VeynticDesktop-v1.2.1.zip`**, **`Veyntic-v1.2.1-light-update.zip`**, **`Veyntic-macOS-arm64.dmg`**, and **`Veyntic-v1.2.1-macos-arm64-update.zip`**.
  - **Seamless In-Place Migration**: Upgrading from any older `Nexora.exe` via in-app "Check for Updates" or `Veyntic-Setup.exe` automatically switches to `Veyntic.exe`, updates Desktop/Start Menu shortcuts and Windows startup entries, cleans up leftover `Nexora.exe` files, and preserves 100% of user settings, API keys, models, and macOS TCC permissions.
- **Includes All v1.2.0 Highlights**:
  - Apple Dynamic Island / Alcove style collapsed media capsule (`22×22` squircle album artwork, single right-side color-adaptive 5-bar waveform, crisp spacing).
  - Zero-jitter WPF animation fixes, Aero Snap guard, and `WS_EX_NOACTIVATE` text input fix.
  - macOS LocalSend startup deadlock fix, Windows TLS 1.3→1.2 fallback, `/24` subnet fallback scan, TCP peer keepalive, Web Drop `HEAD` + HTTP `Range` resume & rate limiting, and core service hardening.

### Release Files (`v1.2.1`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Veyntic-Setup.exe` | Guided Windows installer for **Veyntic Desktop** |
| Windows 11 x64 | `VeynticDesktop-v1.2.1.zip` | Portable release — extract and run `Veyntic.exe` |
| Windows 11 x64 | `Veyntic-v1.2.1-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Veyntic-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Veyntic-v1.2.1-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.2.1 更新說明（繁體中文）

> **全平台正式改用 Veyntic 檔案命名（無縫自動遷移）** — 完整包含 v1.2.0 動態島收合膠囊重新設計、有線／Wi-Fi 快傳大修與雙平台深度除錯！

## 本次更新亮點（`v1.2.1`）

- **全平台主程式、安裝檔與發佈壓縮包正式更名為 `Veyntic`**：
  - Windows：`Veyntic.exe`、`Veyntic.exe.config`、`Veyntic-Setup.exe`、`VeynticDesktop-v1.2.1.zip`、`Veyntic-v1.2.1-light-update.zip`。
  - macOS：`Veyntic-macOS-arm64.dmg`、`Veyntic-v1.2.1-macos-arm64-update.zip`（內含固定簽章 `Veyntic.app`）。
  - **舊版無縫平滑遷移**：無論是從舊版 `Nexora.exe` 直接按「檢查更新」原地升級，或執行 `Veyntic-Setup.exe` 覆蓋安裝，皆會自動切換至 `Veyntic.exe`、自動更新桌面／開始選單捷徑與開機自啟項目並清除殘留舊檔，原本的所有設定、API 金鑰、已下載模型與 macOS 系統權限 100% 保留。
- **完整包含 `v1.2.0` 重大更新**：
  - 動態島收合媒體膠囊重設（`22×22` 圓角實景封面、單側 5 條封面取色音波、清爽單行曲名）。
  - 修復動畫抖動、介面元件消失、Aero Snap 誤觸吸盤與右鍵選單樣式。
  - 修復 macOS LocalSend 啟動死鎖與分段上傳滿載、Windows TLS 1.3→1.2 降級、雙平台有線桌機 ↔ Wi-Fi `/24` 掃描與 TCP 裝置續約、Web Drop `HEAD`＋`Range` 斷點續傳與核心服務穩定性。
