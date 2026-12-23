<p align="center">
  <img src="assets/veyntic-icon.svg" alt="Veyntic Desktop Logo" width="96" height="96" />
</p>

<h1 align="center">Veyntic Desktop v1.1.1</h1>

<p align="center">
  <a href="README.md">English</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="RELEASE_NOTES.md">發佈說明</a>
</p>

**Veyntic Desktop**（原 *Nexora Desktop*）是專為 **Windows 11 x64 與 macOS（Apple Silicon）** 打造的原生輕量桌面效率中樞。Windows 採純原生 WPF、macOS 採原生 SwiftUI / AppKit 開發（零肥大第三方框架），結合毛玻璃視覺、1px 微光邊框、9 套主題色票與免重啟五語系即時切換，將**動態島**、**跨裝置極速快傳（LAN Drop）**、**離線語音即時字幕與翻譯**、**本地 Ollama AI 對話與巨集工作流**、**智慧剪貼簿**與**系統自我修復工具組**整合於超低記憶體佔用的常駐體驗之中。

---

## 安裝方式

前往 [GitHub Releases 最新版本頁面](https://github.com/charile201806/Veyntic-releases/releases/latest) 下載：

### Windows 11 x64
> 直接使用系統內建 `.NET Framework 4.8`（Windows 11 Build 22000 以上），無需額外安裝執行環境。

- **方式一：Windows 安裝程式（推薦）**
  1. 下載 [**Nexora-Setup.exe**](https://github.com/charile201806/Veyntic-releases/releases/latest/download/Nexora-Setup.exe)（為維持舊版平滑升級相容保留原下載檔名）。
  2. 雙擊啟動 **Veyntic Desktop** 安裝精靈（免系統管理員權限，升級會自動替換舊捷徑為 **Veyntic Desktop**）。
     - *若出現 Windows SmartScreen 藍色提示*：請點擊 **「其他資訊」→「仍要執行」**（詳見下方說明）。
  3. 啟動後跟隨動態島 3 步驟新手引導即可上手。
- **方式二：免安裝版（解壓即用）**
  1. 下載 **`NexoraDesktop-v1.1.1.zip`** 並完整解壓至非系統保護資料夾（例如 `D:\Tools\Veyntic\`）。
  2. 確認 `Nexora.exe` 與 `Nexora.exe.config` 位於同一資料夾，雙擊 `Nexora.exe` 即可啟動 **Veyntic Desktop**。

### macOS（Apple Silicon M1 / M2 / M3 / M4，macOS 13 以上）
1. 下載 [**Nexora-macOS-arm64.dmg**](https://github.com/charile201806/Veyntic-releases/releases/latest/download/Nexora-macOS-arm64.dmg)。
2. 打開映像檔（**Veyntic for Mac**），將 **`Veyntic.app`** 拖曳至「應用程式（Applications）」資料夾。
3. 開啟 **Veyntic** 並依指示授予區域網路／音訊／輔助使用權限（採用固定程式碼簽章憑證，往後原地更新將永久保留授權、免重複勾選）。

### 選配：本地 AI（Ollama）、離線語音字幕與瀏覽器擴充功能
為保持主程式下載輕量，大型 AI 與語音模型獨立存放於 `%LOCALAPPDATA%\Nexora\Models\`（Windows）或 `~/Library/Application Support/Nexora/Models/`（macOS），從舊版 Nexora 升級完全免重抓模型：
- **本地 Ollama AI**：安裝 [Ollama](https://ollama.com/)（`http://127.0.0.1:11434`），再於 Veyntic 開啟 **「環境健檢與模型管理」** 或 **「AI 工作台」** 即可使用；亦支援自備 Gemini／OpenAI API 金鑰（Windows DPAPI / macOS 鑰匙圈本機加密）。
- **離線即時語音字幕**：於 **「即時字幕」** 點擊一鍵安裝 SenseVoiceSmall／Sherpa-ONNX 或 `whisper.cpp`（macOS 內建 Metal GPU 加速）。
- **YouTube／Spotify 同步雙語字幕（Chrome / Edge）**：於 **「即時字幕 → 開啟擴充功能資料夾」**，在瀏覽器擴充功能頁啟用「開發人員模式」後載入未封裝項目即可。

### 升級與解除安裝
- **一鍵原地自動更新**：點擊動態島綠色更新徽章或「檢查更新」，即可進行 SHA-256 校驗之輕量原地升級，所有個人設定、模型與權限完整保留。
- **解除安裝**：Windows 至 **設定 → 應用程式 → Veyntic Desktop → 解除安裝**；macOS 結束 Veyntic 後將 `/Applications/Veyntic.app` 移至垃圾桶即可。

---

## 核心功能亮點

### 1. 跨裝置極速快傳（LAN Drop，Windows ↔ macOS ↔ iPhone / Android 全面互通）
- **原生相容 LocalSend v2 協定（含 HTTPS 加密）**：iPhone / Android 只要裝免費開源的 **LocalSend App**，一打開就會在同 Wi-Fi 下自動與 Veyntic 電腦互相發現（UDP Multicast `224.0.0.167:53317` + 內建原生自簽 RSA-2048 HTTPS 加密），免改手機設定即可雙向快傳照片、影片、檔案、資料夾與文字／網址。
- **免裝 App 手機掃碼快傳（Web Drop）**：動態島內建高對比 **QR Code** 與一次性 8 碼配對碼，直接與現有 TCP 埠單埠分流（免管理員權限、免額外開埠）；沒裝 App 的 iPhone / Android 相機一掃即可透過深色毛玻璃行動網頁雙向互傳多張照片、大檔影片與文字。
- **四通道自動探索 + TCP 雙向探測**：啟動即於背景常駐，透過所有作用中 IPv4 介面定向子網廣播、有限廣播、區域網路多播（`239.255.45.87`）與 `discover` 單播即時回覆毫秒級發現裝置；遇到會封鎖廣播的公司／學校 Wi-Fi，也可輸入 `IP`（或 `IP:Port`）點「探測加入」直連 Veyntic 或 LocalSend 裝置。
- **不只傳單一檔案**：支援**多檔案批次傳送**、**整個資料夾自動壓縮傳送與安全解壓還原**、**免配對快速傳送文字／網址／目前剪貼簿（截圖圖片、文字、檔案）**、拖曳檔案至裝置卡片即傳，並附「最近收到項目」一鍵複製／開啟。
- **跨裝置加密剪貼簿同步與防火牆助手**：支援持久化裝置配對 ID、AES-256-CBC 加密文字／5 MB 內圖片自動同步，Windows 端內建一鍵「放行防火牆」按鈕（同步放行 `45876/45877` 與 LocalSend `53317`）。

### 2. 動態島中樞（Dynamic Island，Windows 11 & macOS）
- **流體懸停與選檔防收合**：游標移至頂端膠囊平滑展開（全螢幕遊戲自動隱身防干擾），可自訂收合時間（`0～600 ms`），並在開啟選檔／選資料夾對話框與傳檔期間全程鎖定動態島絕不誤關。
- **全能效率工具箱**：滾輪調音量、中鍵切歌、即時音頻波形、頂端檔案拖放區（離線 OCR、無損 WebP、多圖合併 PDF）、螢幕框選釘圖（`Alt + Shift + P`）、取色器與像素標尺、快速區域錄影（GIF / MP4）、專注番茄鐘、多螢幕視窗快照與跨重啟狀態持久化。

### 3. 離線語音即時字幕與雙語翻譯（whisper.cpp / SenseVoice）
- 擷取系統播放音訊或麥克風於本機離線辨識中、英、日、韓文，不將語音上傳雲端；支援即時雙語翻譯、逐字稿匯出（`.md` / `.txt`）、本地 AI 重點摘要，以及 YouTube / Spotify 同步雙語字幕與時間軸歌詞。

### 4. 本地 Ollama AI 對話、Local RAG 與串聯工作流
- 原生整合本機 [Ollama](https://ollama.com/) 與選配 OpenAI／Gemini，支援串流對話、本地文件知識庫問答（Local RAG）、閒置自動釋放 VRAM（`VramGuard`）與一鍵多步驟 AI 巨集管線。

### 5. 智慧剪貼簿管理與系統自我修復
- **30 筆剪貼簿歷史**：即時搜尋、五分類篩選、★ 釘選置頂、自動偵測並遮罩 API Key／私鑰與 60 秒自動清除保護。
- **系統自我修復**：安全強制結束無回應程式（內建核心程序白名單）、解除檔案／資料夾佔用鎖定、定時關機／睡眠倒數微膠囊與一鍵匿名診斷報告匯出。

---

## 預設快捷鍵與多語系切換

- **即時免重啟五語系切換**：前往 **「偏好設定 → 外觀與語言」** 自由切換「自動」、「繁體中文」、「English」、「简体中文」、「日本語」與「한국어」。
- **展開／收合動態島**：`Ctrl + Alt + N`（Win）／`⌥ + ⌘ + N`（macOS）
- **全域指令搜尋**：`Ctrl + Alt + K`（Win）／`⌥ + ⌘ + K`（macOS）
- **控制中心**：`Ctrl + Alt + Space`（Win）／`⌥ + ⌘ + 空白鍵`（macOS）
- **螢幕釘圖／離線 OCR（Windows）**：`Alt + Shift + P` ／ `Alt + S`
- **暫停／恢復覆蓋層**：`Ctrl + Alt + Shift + F10`（Win）／`⌥ + ⌘ + ⇧ + F10`（macOS）

---

## Windows SmartScreen 提示說明

由於 **Veyntic Desktop** 為獨立開發之免費公開版本，尚未購買商業 EV 程式碼簽章憑證，首次執行可能出現「Windows 已保護您的電腦」提示：
1. 建議先於 [GitHub Release 頁面](https://github.com/charile201806/Veyntic-releases/releases/latest) 比對檔案 `SHA-256` 雜湊值。
2. 確認無誤後，點擊 **「其他資訊」→「仍要執行」** 即可正常啟動。

---

## 問題回報與建議

歡迎前往 [GitHub Issues](https://github.com/charile201806/Veyntic-releases/issues) 回報問題或提出建議，並附上重現步驟、系統版本與匿名診斷報告（會自動遮罩 API Key 與個人路徑）。
