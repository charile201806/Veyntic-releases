# Veyntic Desktop v1.1.1 Release Notes

> **Liquid Dynamic Island Animation Overhaul, Wired Ethernet LAN Drop Discovery, Web Drop HTTP Range Resume & Security Hardening** — major dual-platform update for Windows 11 x64 and macOS (Apple Silicon).

## What's New (`v1.1.1` · English)

- **True Liquid-Morph Dynamic Island & Motion Overhaul (Windows 11)**:
  - Replaced the fixed-size Windows 11 DWM Acrylic box on Dynamic Island and tray flyouts with a true per-pixel transparent layered morphing shell (`AllowsTransparency = true`).
  - Dynamic Island now physically blooms from the top `112×10` pill (`r=5px`) into the full `610×440` (`r=26px`) glass island with decoupled X/Y liquid spring physics, synchronized dual-layer vector ambient shadows, continuous 4-edge 1px specular border, progress-coupled content reveal, and smooth pill retraction on dismiss.
  - Switching between standard tabs (`610×440`) and Chat (`656×552`) now smoothly morphs the shell in place with zero `SetWindowPos` snap.
  - Added a sliding active tab indicator, directional tab crossfade/slide, collapsed-pill hover breathing, Hub page slide/fade, Command Palette open/close transitions, and smoothly fading `FluentReveal` cursor glow.
- **Wired Ethernet LAN Drop & LocalSend Discovery Fix**:
  - Explicitly bound `SocketOptionName.MulticastInterface` (`IP_MULTICAST_IF`) on outgoing multicast sockets in both `LanDropService` and `LocalSendCompat` so multi-NIC / wired Ethernet PCs send multicast packets on physical adapters.
  - Added fast parallel TCP `/24` unicast subnet fallback scanning (probing Veyntic `45877` & LocalSend `53317`) to bypass home routers that isolate multicast/broadcast between wired Ethernet and Wi-Fi.
- **Security, Resume, Performance & Localization Upgrades**:
  - **CaptionBridgeServer (H1 & M1)**: Removed wildcard CORS `*` and `Allow-Private-Network: true`; strictly validates extension `Origin` and loopback `Host`, and parses HTTP headers/bodies using exact raw UTF-8 byte offsets.
  - **Web Drop (M2 & L4)**: Added HTTP `Range` resumable download support (`206 Partial Content` / `416`) and per-IP sliding-window auth rate limiting (`429 Too Many Requests`).
  - **Local RAG (M3 & L1)**: Deduplicates by normalized `SourcePath` and caches tokenized chunk frequencies in memory.
  - **Auto-Updater & URLs (L3)**: Escapes `%` in generated `.bat` scripts and unified all Windows & macOS manifest URLs directly to `charile201806/Veyntic-releases`.
  - **macOS Browser Extension (M5)**: Synced macOS extension to v1.0.1 with Dynamic Island bridge support.
  - **Localization (M4 & L2)**: Filled all 13 missing English LAN/Web Drop keys and expanded Japanese/Korean UI entries.
- **New Features**:
  - Configurable **Gemini Live Translate model** in Preferences (defaults to `models/gemini-4-live-translate`).
  - Instant **Clipboard Color Swatch Preview** pill on Dynamic Island when copying `#HEX` or `rgb(...)` color codes.
  - **Low-Battery Motion Saver**: automatically simplifies animations when unplugged at ≤ 20% battery and restores full spring physics when plugged in.

### Release Files (`v1.1.1`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Nexora-Setup.exe` | Guided Windows installer for **Veyntic Desktop** |
| Windows 11 x64 | `NexoraDesktop-v1.1.1.zip` | Portable release — extract and run `Nexora.exe` |
| Windows 11 x64 | `Nexora-v1.1.1-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Nexora-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Nexora-v1.1.1-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.1.1 更新說明（繁體中文）

> **真流體動態島動畫全面重構、有線網卡桌機快傳探索修復、Web Drop 斷點續傳與多項安全／效能升級** — Windows 11 x64 與 macOS Apple Silicon 雙平台同步更新！

## 本次更新亮點（`v1.1.1`）

- **真流體形變動態島與全介面微動畫重構（Windows 11）**：
  - 移除動態島與浮動面板受限於 Win11 固定尺寸 DWM 方框的限制，改採透明分層形變畫布：外殼、5px↔26px 圓角、雙層純向量環境陰影與四邊 1px 微光邊框皆從頂端 `112×10` 細長藥丸平滑綻放與流暢收回。
  - 導入分軸流體彈簧物理（橫向先展開、縱向柔和落位），內層內容依展開進度優雅浮現且零排版抖動；一般分頁（`610×440`）切換「對話」（`656×552`）直接原地平滑形變不跳視窗。
  - 同步升級動態島滑動式分頁膠囊指示條、左右方向性轉場、收合態細線懸停呼吸感、主工作台換頁滑入、`Ctrl+K` 指令搜尋進出動畫與 `FluentReveal` 游標微光淡入淡出。
- **徹底修復有線網卡桌機快傳找不到裝置**：
  - 在 `LanDropService` 與 `LocalSendCompat` 明確指定 `IP_MULTICAST_IF`（`MulticastInterface`），避免多網卡／WSL／VPN 桌機將多播封包誤送至虛擬網卡。
  - 新增輕量平行 `/24` **TCP 單播掃描備援**（同時探測 Veyntic `45877` 與 LocalSend `53317`），繞過家用路由器對有線 LAN ↔ Wi-Fi 多播與廣播的隔離封鎖。
- **安全性、斷點續傳、RAG 快取與跨平台對齊**：
  - **CaptionBridgeServer（H1／M1）**：移除全域 CORS `*` 與 `Allow-Private-Network: true`，嚴格驗證瀏覽器擴充 `Origin` 與本機 `Host`；HTTP 請求改以純位元組偏移解析，修正 UTF-8 分段掉字幕問題。
  - **Web Drop（M2／L4）**：支援 HTTP `Range` 斷點續傳下載（`206 Partial Content`／`416`）並加入單 IP 配對碼速率限制（`429 Too Many Requests`）。
  - **本地 RAG（M3／L1）**：改以正規化 `SourcePath` 去重，並快取 chunk 斷詞頻率大幅加速查詢。
  - **更新器與網址統一（L3）**：自動跳脫 `.bat` 內的 `%`，並將 Windows 與 macOS 更新清單網址全面統一指向 `charile201806/Veyntic-releases`。
  - **macOS 瀏覽器擴充（M5）與多語翻譯（M4／L2）**：macOS 擴充同步升級至 v1.0.1 動態島橋接；補齊全部 13 條缺漏之 LAN／Web Drop 英文翻譯並擴充日韓詞庫。
- **實用新功能**：
  - **可設定 Gemini Live Translate 模型**：於偏好設定自訂模型名稱（預設 `models/gemini-4-live-translate`）。
  - **剪貼簿色碼即時預覽膠囊**：複製 `#HEX` 或 `rgb(...)` 色碼時動態島即時彈出對應色票預覽。
  - **低電量自動簡化動畫**：筆電未插電且電量 ≤ 20% 時自動簡化動畫省電，插電立即恢復完整物理彈簧手感。
