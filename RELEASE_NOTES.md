# Veyntic Desktop v1.2.0 Release Notes

> **Dynamic Island Capsule Redesign, Deep Cross-Platform Stability Audit & Wired/Wi-Fi LAN Drop Overhaul** — major dual-platform update for Windows 11 x64 and macOS (Apple Silicon).

## What's New (`v1.2.0` · English)

- **Dynamic Island Media Capsule Redesign & WPF Motion Polish (Windows 11 & macOS)**:
  - Redesigned the collapsed media/audio capsule after Apple Dynamic Island / Alcove aesthetics (`256×32` media pill, `CornerRadius=16`, deep `#F507080B` glass fill with subtle `#22FFFFFF` hairline): leading `22×22` squircle real album artwork (or dark-glass glyph fallback), clean single-line SemiBold title, and a single right-side 5-bar waveform dynamically tinted from the track's artwork dominant color.
  - Eliminated window jitter, clipped menus, and premature auto-dismiss: added `GetGUIThreadInfo` Aero Snap drag guard, crisp DPI-aware `BitmapCache`, `2200ms` hotkey entry grace window, hover re-expand cancellation during dismiss, and proper `WS_EX_NOACTIVATE` text-input activation.
  - Fixed high-contrast active chips (`p.primaryText`) and async AI/translation request race guards on macOS, plus `.onChange(of: reducedMotion)` animation hygiene.
- **Wired Ethernet ↔ Wi-Fi LAN Drop, LocalSend v2 & Web Drop Overhaul (Windows & macOS)**:
  - **macOS LocalSend Deadlock Fix**: Moved `NWListener` and `NWConnection` onto a dedicated `listenerQueue` (eliminating the serial-queue startup deadlock), fixed `streamChunkedToFile` 100% CPU loop on incomplete EOF, stripped `::ffff:` IPv4-mapped prefixes, and set TLS cert validity to 365 days (Apple 398-day compliance).
  - **Windows LocalSend TLS 1.3 → TLS 1.2 Fallback**: Automatic TLS fallback on both client and server `SslStream`, plus `MulticastTimeToLive = 4`, expanded virtual/VPN NIC filtering, and `CancellationToken` socket abort on all transfers so stalled connections never lock the UI.
  - **Persistent TCP Peer Keepalive & `/24` Subnet Fallback**: Both Windows and macOS now proactively refresh TCP-discovered peers before the 25s expiry and run fast parallel `/24` subnet fallback scans so wired Ethernet desktops ↔ Wi-Fi laptops stay connected reliably.
  - **Web Drop**: Both Windows and macOS now support `HEAD` + HTTP `Range` resumable downloads (`206`/`416`), per-IP auth rate limiting (`429`, cleared on token rotation), and same-subnet campus/enterprise LAN access.
- **Core Services, AI Bridges & Auto-Updater Hardening**:
  - Fixed `SmartPowerManager` infinite EPP apply/restore loop (`|DC`/`|AC` suffix stripping) and PID reuse verification.
  - Hardened `LiveCaptionSync`, `SherpaStreamingEngine`, `GeminiLiveTranslateEngine`, `ClipboardHistoryService`, `LocalRagStore`, `SessionStateStore`, and `AutoUpdater` (both Windows `.bat` delayed-expansion path safety and macOS `Veyntic.app` / `CFBundleExecutable` detection + `SIGPIPE`-safe launcher).

### Release Files (`v1.2.0`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Nexora-Setup.exe` | Guided Windows installer for **Veyntic Desktop** |
| Windows 11 x64 | `NexoraDesktop-v1.2.0.zip` | Portable release — extract and run `Nexora.exe` |
| Windows 11 x64 | `Nexora-v1.2.0-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Nexora-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Nexora-v1.2.0-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.2.0 更新說明（繁體中文）

> **動態島收合膠囊全面重新設計、雙平台全模組深度除錯掃描，以及有線／Wi-Fi 跨裝置快傳徹底修復** — Windows 11 x64 與 macOS Apple Silicon 雙平台同步更新！

## 本次更新亮點（`v1.2.0`）

- **動態島收合媒體膠囊重新設計與動畫穩定化（Windows 11 & macOS）**：
  - 參考 Apple Dynamic Island 與 Alcove 精簡比例重繪收合態媒體膠囊（`256×32`、全圓角 `16px`、深邃黑曜玻璃 `#F507080B` 與細微高光邊框）：左側顯示 `22×22` 圓角實景專輯封面（自動取主色），中央單行 SemiBold 曲名，右側保留單組 5 條跟隨封面主色跳動的精緻音波條，徹底告別擁擠與雙側重複波形。
  - 修復動畫抖動、介面元件消失與游標誤觸收合：加入 `GetGUIThreadInfo` 避免拖曳視窗貼齊時誤觸檔案吸盤、導入高 DPI `BitmapCache`、快捷鍵展開給予 `2200ms` 游標進入寬限期、補齊輸入框焦點切換與右鍵選單深色毛玻璃樣式。
  - 同步修復 macOS 高對比按鈕文字顏色、非同步翻譯／對話競態保護與減少動態效果切換。
- **徹底修復有線桌機 ↔ Wi-Fi 筆電快傳、LocalSend 與 Web Drop（雙平台）**：
  - **macOS LocalSend 啟動死鎖與無限迴圈修復**：將 `NWListener`／`NWConnection` 移至獨立佇列徹底解除啟動死鎖、修正分段上傳中斷時 CPU 滿載問題、去除 `::ffff:` 位址前綴，並將自簽憑證效期調整為 365 天以符合 Apple TLS 規範。
  - **Windows LocalSend 與區域快傳重構**：雙向加入 TLS 1.3 → TLS 1.2 自動降級容錯、設定 `MulticastTimeToLive = 4`、擴大虛擬／VPN 網卡過濾清單，並為所有傳收 Socket 綁定取消逾時與網路切換重連，防止卡死。
  - **TCP 裝置續約與 `/24` 子網快速備援掃描**：雙平台皆主動於 25 秒逾時前續約 TCP 探索到的裝置（有線桌機不再過 25 秒消失），並以平行 `/24` TCP 探測繞過路由器對有線 ↔ Wi-Fi 廣播的隔離。
  - **Web Drop 雙平台對齊**：macOS 與 Windows 同步支援 `HEAD`、HTTP `Range` 斷點續傳（`206`/`416`）、單 IP 配對碼速率限制（`429`）與校園／企業同子網存取。
- **核心服務、AI 橋接與自動更新器深度加固**：
  - 修復 `SmartPowerManager` 電源效能設定（EPP）因 `|DC`/`|AC` 字尾造成的無限套用迴圈與 PID 驗證。
  - 全面加固 `LiveCaptionSync`、`SherpaStreamingEngine`、`GeminiLiveTranslateEngine`、`ClipboardHistoryService`、`LocalRagStore`、`SessionStateStore` 與雙平台 `AutoUpdater`（修正路徑含 `!`、`Veyntic.app` 偵測與背景更新腳本 `SIGPIPE` 問題）。
