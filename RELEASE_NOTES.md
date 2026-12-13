# Veyntic Desktop v1.0.9 Release Notes

> **Formerly Nexora Desktop** — now officially rebranded to **Veyntic** (*Vector × Kinetic × Optic*) with full bidirectional **iPhone / Android LocalSend v2 (forced mTLS `SslStream` + TLS 1.3 + X.509 v3 EKU)**, zero-app QR Code Web Drop, customizable receive folder, precision touchpad scrolling, and automatic Windows brand registration sync.

## What's New (v1.0.6 – v1.0.9 · English)

- **Forced mTLS `SslStream` LocalSend Client & X.509 v3 EKU Certs (`v1.0.9`)**:
  - Replaced `.NET HttpWebRequest` in the LocalSend outbound client with a direct `TcpClient` + `SslStream` HTTP/1.1 client using a forced `LocalCertificateSelectionCallback` so Windows SChannel never strips our self-signed CNG client certificate when connecting to iOS LocalSend (and bypasses system proxies completely).
  - Upgraded CNG RSA-2048 self-signed certificates with standard X.509 v3 `BasicConstraints` and `ExtendedKeyUsage (ServerAuth + ClientAuth)` extensions.
  - Automated GitHub Release publishing to sync `README.md`, `README.zh-TW.md`, and `RELEASE_NOTES.md` on every release.

- **Bidirectional iPhone LocalSend Fix (mTLS + TLS 1.3), Precision Touchpad Scrolling & Brand Sync (`v1.0.8`)**:
  - Fixed PC-to-iPhone transfers failing on newer LocalSend iOS versions (TLS 1.3 `certificate_required` / alert 116) by attaching Veyntic's self-signed X.509 certificate as the mTLS client certificate and enabling TLS 1.3 on both Windows and macOS.
  - Fixed overly sensitive / jumpy laptop precision touchpad scrolling inside Dynamic Island and Control Center by mapping `MouseWheel` deltas proportionally to smooth pixel offsets and accumulating collapsed-island volume scroll ticks.
  - Added automatic startup sync for Windows **Installed Apps** (`Uninstall` registry `DisplayName` / `DisplayVersion` / `Publisher`) and Start Menu / Desktop shortcuts (`Nexora Desktop.lnk` → `Veyntic Desktop.lnk`) so in-place updates reflect the new brand immediately.

- **Customizable LAN Drop Receive Folder (`v1.0.7`)**:
  - Added **Change Receive Folder** and **Reset Default** controls inside Dynamic Island on both Windows and macOS, displaying the active save path and persisting your choice across restarts for all incoming transfers (Veyntic, LocalSend, and QR Web Drop).

- **Native LocalSend v2 Interoperability (iPhone / Android ↔ Windows / macOS)**:
  - Built-in LocalSend v2 discovery (`224.0.0.167:53317`) and encrypted HTTPS TLS 1.2 server (`53317`, zero-dependency cached self-signed RSA-2048 X.509 cert via Windows CryptoAPI / macOS Security + Network.framework).
  - Open the free **LocalSend** app on iPhone or Android and your Veyntic PC / Mac appears automatically — transfer photos, videos, multi-files, zipped folders, and text/URLs both ways without changing any phone settings.
  - LocalSend phones automatically appear in the Veyntic Dynamic Island peer list with drag-and-drop and one-click send support; TCP Probe (`IP` / `IP:Port`) also falls back to LocalSend v2.
- **Zero-App QR Code Mobile Web Drop (`v1.0.6`)**:
  - Added a high-contrast **QR Code** card inside Dynamic Island on both Windows and macOS, multiplexed cleanly on the existing LAN Drop TCP port (`45877`) with no admin URL ACLs or extra firewall ports required.
  - Scan with iPhone / Android camera to open a LocalSend-inspired dark glass mobile web app (supports Add to Home Screen), streaming multi-file photo/video uploads, instant text-to-clipboard, and computer-to-phone download queue with one-time 8-char pairing token security.
  - Updated Windows one-click **Allow Firewall** helper to cover both Veyntic (`45876/45877`) and LocalSend (`53317`) ports.

## Previous Highlights (v1.0.2 – v1.0.5)

- **Official Rebrand to Veyntic & New Kinetic Prism "V" Icon (`v1.0.4`–`v1.0.5`)**:
  - Rebranded Windows & macOS UI, Dynamic Island, Hub, installer, shortcuts (`Veyntic Desktop.lnk` / `Veyntic.app`), macOS DMG volume (`Veyntic for Mac`), system permission prompts, and all 5 localizations to **Veyntic**.
  - Replaced all app icons with a 1024px supersampled kinetic prism **"V"** + floating Dynamic Island optical capsule (16–256px Windows ICO/PNG + 1024×1024 macOS Retina `AppIcon.icns`).
  - **Zero-Loss Smooth Migration**: Preserves existing user preferences, downloaded AI/speech models, macOS TCC permissions (stable code signing), cross-device LAN Drop protocol compatibility, and in-place auto-update links.
- **Cross-Device LAN Drop Overhaul & Multi-Type Transfer (`v1.0.2`)**:
  - Fixed LAN device discovery on Wi-Fi / multi-NIC networks: background auto-start on launch, directed subnet broadcast per active IPv4 interface + limited broadcast + LAN Multicast (`239.255.45.87`) + instant unicast `discover` reply, **TCP Probe** (`IP` / `IP:Port`) for broadcast-restricted networks, persistent device pairing IDs, one-click Windows Firewall rule setup, and macOS `NSLocalNetworkUsageDescription`.
  - Expanded beyond single files: **multi-file batch transfer**, **entire folder auto-zip & Zip-Slip-safe unzip**, **instant text / URL / clipboard image & file sharing** (no pairing needed), drag-and-drop onto peer cards, and **Recent Received** quick-copy/open history.
- **Dynamic Island Picker Lock & macOS Local Directory Access (`v1.0.3`)**:
  - Fixed Dynamic Island auto-collapsing and dismissing file/folder pickers when the cursor leaves the Island on both Windows and macOS; the Island stays locked open during selection and active transfers.
  - Fixed macOS `NSOpenPanel` defaulting to iCloud / being hidden behind the Island panel by declaring Desktop, Documents, Downloads, and Removable Volumes access descriptions, defaulting to the local home folder, and raising picker window focus properly.

### Release Files (`v1.0.9`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Nexora-Setup.exe` | Guided Windows installer for **Veyntic Desktop** (auto-replaces legacy shortcuts) |
| Windows 11 x64 | `NexoraDesktop-v1.0.9.zip` | Portable release — extract and run `Nexora.exe` |
| Windows 11 x64 | `Nexora-v1.0.9-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Nexora-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Nexora-v1.0.9-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.0.9 更新說明（繁體中文）

> **Windows 與 macOS 雙平台完整升級**：徹底改寫 Windows LocalSend 外發連線為原生強制 mTLS `SslStream`＋X.509 v3 EKU 憑證（完整打通電腦傳檔與文字給新版 iPhone LocalSend），並整合精準觸控板捲動、自訂收檔資料夾與發佈自動同步 GitHub 首頁說明！

## 本次更新亮點（v1.0.6 – v1.0.9）

- **徹底修復 Windows → iPhone LocalSend 傳檔與文字（`v1.0.9`）**：
  - 改用自控的 `TcpClient` + `SslStream`（搭配強制 `LocalCertificateSelectionCallback`），徹底解決 `.NET HttpWebRequest` 被 Windows SChannel 過濾掉未信任自簽客戶端憑證而遭 iPhone LocalSend 斷線的問題，並完全避開系統 Proxy 干擾。
  - 為 Windows CNG RSA-2048 自簽憑證補齊標準 X.509 v3 `BasicConstraints` 與 `ExtendedKeyUsage（ServerAuth + ClientAuth）` 擴充欄位。
  - 發佈流程升級：每次發佈皆自動同步最新 `README.md`、`README.zh-TW.md` 與 `RELEASE_NOTES.md` 至公開倉庫首頁。

- **修復電腦 → 手機 LocalSend 傳檔、觸控板精準捲動與應用程式名稱自動同步（`v1.0.8`）**：
  - **修復電腦無法傳給 iPhone LocalSend**：因應新版 iPhone LocalSend 強制要求 TLS 1.3 雙向憑證認證（mTLS），Windows 與 macOS 端同步加上外發客戶端憑證附掛與 TLS 1.3 支援，雙向傳檔全面暢通。
  - **動態島觸控板精準像素捲動**：修正筆電精準式觸控板在 WPF 動態島中「一下滑太多、一下太少」的問題，改為依 `Delta` 等比例像素微移並加上收合態音量滾輪累積防暴衝。
  - **自動同步 Windows 應用程式名稱與捷徑**：透過原地更新升級後，啟動時自動將 Windows「已安裝的應用程式」名稱／版號與開始選單、桌面舊捷徑（`Nexora Desktop`）同步更新為 **`Veyntic Desktop`**。

- **自訂收檔資料夾（`v1.0.7`）**：
  - Windows 與 macOS 動態島「跨裝置快傳」新增 **「變更收檔資料夾」** 與 **「還原預設路徑」**，即時顯示目前儲存路徑並永久記憶，涵蓋電腦互傳、iPhone / Android LocalSend 與掃碼網頁收到的所有檔案。

- **原生相容 LocalSend v2 協定（iPhone / Android ↔ Windows / macOS 自動發現與雙向快傳）**：
  - 內建 LocalSend v2 區域網路多播探索（`224.0.0.167:53317`）與原生自簽 RSA-2048 X.509 **HTTPS TLS 加密伺服器**（Windows 採 CryptoAPI 原生簽發快取、macOS 採 `NWListener` + `Security` 框架，零第三方相依）。
  - iPhone 只要從 App Store 免費安裝 **LocalSend**，打開就能直接自動偵測同 Wi-Fi 下的 Veyntic Windows / Mac，免改手機加密設定即可雙向互傳照片、影片、多檔案、資料夾與文字／網址。
  - 探索到的 iPhone / Android 會直接出現在動態島「同 Wi-Fi 鄰近裝置」卡片清單，支援直接拖曳檔案傳給手機；「探測加入」輸入手機 IP 亦自動備援探測 LocalSend。
- **加碼：免裝 App「QR Code 手機掃碼快傳（Web Drop）」**：
  - 動態島新增高對比 **QR Code** 掃碼區（Windows 原生 `MinimalQrCode`、macOS 原生 `CoreImage`），與現有 LAN Drop TCP 埠單埠分流（免系統管理員權限、免另開新埠），僅限同區網私有 IP 搭配 8 碼一次性配對碼存取。
  - 親友沒裝 App 時，直接用 iPhone / Android 相機掃碼即可開啟深色毛玻璃行動網頁（支援加入主畫面），支援多選照片／影片大檔串流上傳電腦、文字秒傳電腦剪貼簿，以及電腦拖放檔案／資料夾／剪貼簿推送至手機下載。
  - Windows 一鍵「放行防火牆」同步升級放行 `45876/45877` 與 LocalSend `53317`（UDP/TCP）。

## 歷代重要更新（v1.0.2 – v1.0.5）

- **正式更名為「Veyntic」並換裝全新極光稜鏡「V」圖標（`v1.0.4`–`v1.0.5`）**：
  - Windows 與 macOS 雙端介面、動態島、工作台、安裝程式、捷徑（`Veyntic Desktop`）、macOS 套件（`Veyntic.app` / `Veyntic for Mac` DMG）、系統權限說明與五語系詞庫全面更名為 **Veyntic**。
  - 全新 1024px 超採樣渲染之**向量稜鏡「V」＋ 頂部懸浮動態島光學膠囊**圖標，涵蓋 Windows 全解析度 16–256px 圖標與 macOS 1024×1024 Retina `AppIcon.icns`。
  - **平滑無痛升級**：既有偏好設定、已下載之 AI／語音模型、macOS 固定簽章權限、跨裝置快傳互通協定與自動更新來源皆 100% 保留。
- **跨裝置快傳（LAN Drop）徹底修復與多類型傳輸升級（`v1.0.2`）**：
  - 徹底解決同 Wi-Fi 找不到裝置問題：啟動即背景常駐探索、升級四通道探索（各作用中網卡定向子網廣播＋有限廣播＋`239.255.45.87` 多播＋`discover` 單播即時回覆）與 **TCP 雙向「探測加入」**、持久化配對裝置 ID、Windows 一鍵「放行防火牆」與 macOS 區域網路權限宣告。
  - 不只傳單一檔案：新增**多檔批次傳送**、**整個資料夾自動打包與安全解壓還原**、**免配對快速傳送文字／網址／目前剪貼簿（截圖、圖片、文字或檔案）**、拖曳至裝置卡片即傳與「最近收到項目」快捷複製／開啟。
- **雙端動態島選檔防收合 & macOS 本機目錄存取修正（`v1.0.3`）**：
  - 修復 Windows 與 macOS 開啟選檔／選資料夾視窗時，滑鼠移出動態島導致動態島收合並連帶關閉選檔窗的問題；選檔與傳檔期間全程鎖定動態島保持展開。
  - 修復 macOS 選檔窗預設跳入 iCloud 或被動態島遮擋的問題：補齊桌面／文件／下載／外接磁碟權限宣告、預設開啟本機家目錄並置頂顯示選檔視窗。
