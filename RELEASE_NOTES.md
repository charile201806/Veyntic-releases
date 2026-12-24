# Veyntic Desktop v1.2.4 Release Notes

> **Reliable Now-Playing Media Title & Thumbnail Detection (Multi-Session SMTC + Browser Title Fallback)** — dual-platform update for Windows 11 x64 and macOS (Apple Silicon).

## What's New (`v1.2.4` · English)

- **Fixed "媒體播放中" Not Showing Song/Video Title (Windows 11)**:
  - Subscribed to `SessionsChanged` in `SmtcService` and added `SelectBestSession()` to prioritize actively `Playing` media sessions across `GetSessions()` instead of getting stuck on a paused background tab or null `GetCurrentSession()`.
  - Added automatic transient retry on `TryGetMediaPropertiesAsync()` COM errors or empty initial titles when switching YouTube tracks, plus throttled `2.5s` SMTC auto-refresh whenever WASAPI detects live audio playback without a resolved title.
  - Added a zero-overhead Win32 browser/player window-title fallback (`YouTube`, `YouTube Music`, `Spotify`, `Bilibili`, `Twitch`, `SoundCloud`, `VLC`, `PotPlayer`, supporting Chrome / Edge / Brave / Firefox / Opera / Arc) so song titles still display reliably even when browser hardware media keys / SMTC are disabled.

### Release Files (`v1.2.4`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Veyntic-Setup.exe` | Guided Windows installer for **Veyntic Desktop** |
| Windows 11 x64 | `VeynticDesktop-v1.2.4.zip` | Portable release — extract and run `Veyntic.exe` |
| Windows 11 x64 | `Veyntic-v1.2.4-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |
| macOS Apple Silicon | `Veyntic-macOS-arm64.dmg` | Drag-and-drop DMG (**Veyntic for Mac**) containing signed **`Veyntic.app`** |
| macOS Apple Silicon | `Veyntic-v1.2.4-macos-arm64-update.zip` + `update-macos.json` | Native SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v1.2.4 更新說明（繁體中文）

> **徹底修復動態島播放音樂／YouTube 時只顯示「媒體播放中」而不顯示歌名的問題** — Windows 11 x64 與 macOS Apple Silicon 雙平台同步更新！

## 本次更新亮點（`v1.2.4`）

- **修復 SMTC 多工作階段抓取遺漏與切歌瞬斷**：
  - `SmtcService` 補齊 `SessionsChanged` 監聽並改採 `SelectBestSession()` 主動掃描所有系統媒體工作階段，**優先鎖定正在「播放中」的來源**，不再因 Chrome／Edge／Spotify 存在多個暫停舊分頁而卡住不顯示歌名與封面。
  - 切歌瞬間若 WinRT SMTC 暫時拋出 `COMException` 或空標題，改為自動延遲重試（500ms）而不再直接清空狀態；當系統偵測到聲音播放但尚未取得標題時，每 2.5 秒自動重整 SMTC。
- **新增瀏覽器／播放器視窗標題零負擔備援**：
  - 即使瀏覽器關閉硬體媒體鍵或 SMTC 未回報，仍能自動從開啟中的 YouTube、YouTube Music、Spotify、Bilibili、Twitch、SoundCloud、VLC、PotPlayer 等視窗標題擷取乾淨曲名（自動去除瀏覽器後綴、Edge 設定檔與 `(2)` 通知數字）即時顯示於動態島膠囊。
