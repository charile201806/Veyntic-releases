# Veyntic Desktop v2.0.3 Release Notes

> **Major v2.0.0 Upgrade — Lightweight Native Modular Core, Concave Meniscus + Liquid Glass Dual Themes, Preemptive Event Bus, System HUD, Lossless File Shelf, Quick Mirror & 10-Chapter Offline User Guide.**

## What's New (`v2.0.0` · English)

- **Ultra-Lightweight Modular Core (0% Idle CPU)**:
  - Removed local Ollama & Local RAG dependencies completely; cloud BYOK (OpenAI / Gemini) is now opt-in and off by default while preserving existing encrypted keys.
  - Added seamless `v1.3.0 → v2.0.0` settings migration (`Schema 2`) preserving speech model paths and preferences, plus unified `IVeynticModule` / `VeynticModule` on-demand lifecycle.
- **Visual Redesign, Spring Physics & Preemptive Event Bus**:
  - Added Concave Meniscus top-edge geometry, Enhanced OLED Pure Black (default) + optional Liquid Glass with automatic fallback under fullscreen games / battery saver / reduce transparency, and a 4-tier P0–P3 Preemptive Event Bus.
- **System HUD & Notification Capsule**:
  - Volume / mute / brightness / Bluetooth transient HUDs, collapsed pill scroll-for-volume alongside `Shift + Scroll` track skip, and Notification Capsule with app mute list.
- **Bidirectional Lossless File Shelf, Calendar Countdown, Quick Mirror & In-App User Guide**:
  - Zero-copy path-reference File Shelf with missing-file cleanup and native `CF_HDROP` / `NSDraggingSession` drag-out.
  - Local 10-minute calendar countdown with one-click Zoom / Meet / Teams join, on-demand Quick Mirror (releases camera immediately after 0.5s blur), and a 10-chapter bilingual offline In-App User Guide with read-only health checks.

### Release Files (`v2.0.0`)
| Platform | File | Description |
| :--- | :--- | :--- |
| Windows 11 x64 | `Veyntic-Setup.exe` | Guided Windows installer for **Veyntic Desktop v2.0.0** |
| Windows 11 x64 | `VeynticDesktop-v2.0.0.zip` | Portable release — extract and run `Veyntic.exe` |
| Windows 11 x64 | `Veyntic-v2.0.0-light-update.zip` + `update.json` | Lightweight SHA-256 verified in-place auto-update package |

---

# Veyntic Desktop v2.0.3 更新說明（繁體中文）

> **v2.0.0 重大升級 — 底層瘦身與按需模組載入、貼邊凹耳＋雙主題引擎、四層搶佔式事件匯流排、系統 HUD、無損檔案暫存架、快速照鏡子與 10 大章節離線說明中心！**

## 本次更新亮點（`v2.0.0`）

- **底層瘦身與模組按需載入**：徹底移除本機 Ollama 與 Local RAG，雲端 BYOK 改為預設關閉（完整保留舊加密金鑰）；支援 `v1.3.0 → v2.0.0` 無痛遷移，關閉任一模組即釋放背景執行緒與本地 Port。
- **視覺大改版與四層事件匯流排**：新增貼邊凹耳三次貝茲曲線外型、強化 OLED 純黑（預設）／Liquid Glass 液態玻璃（自動降級保護）與 P0–P3 搶佔式事件匯流排（待機 0% CPU）。
- **系統 HUD 與通知膠囊**：支援音量／靜音／亮度／藍牙瞬態 HUD、收合膠囊滾輪調主音量（保留 `Shift + 滾輪` 切歌互不衝突），以及通知膠囊來源代表色與 App 靜音名單。
- **雙向無損檔案暫存架、行程倒數、快速照鏡子與離線使用說明中心**：零複製路徑參照暫存架（失效偵測＋原生拖出）、本機行事曆 10 分鐘微進度環與一鍵開會、點擊才啟動且失焦 0.5 秒立即熄燈的快速照鏡子，以及 10 大章節繁中／英文離線使用說明中心（含唯讀權限健康檢查）。
