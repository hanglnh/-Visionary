# Visionary 更新日誌 (Changelog)

這份文件詳細記錄了 Visionary 專案在開發過程中的所有大小更新、Bug 修復與介面微調。

## [2026-05 ~ 2026-06] - 效能與細節優化衝刺期

### 🎨 介面與使用者體驗微調 (UI/UX Tweaks)
- **文字與錯字修正**：
  - 將導覽列的「About Us」精簡回俐落的 **「About」**。
  - 修正上傳區塊的錯字，將「Browser Files」更正為正確的 **「Browse Files」**。
- **按鈕佈局調整**：
  - 將重新開始的按鈕名稱從「Start Over」改回原本的 **「Clear」**。
  - 將自訂色票上傳區塊移至預設濾鏡下方並置中，並**修復了曾不小心遺失的「Base LUT (基準色票)」下載按鈕**，將其重新放置於上傳按鈕旁邊。
- **行動版排版最佳化**：
  - 移除手機版上傳區塊 (Upload Box) 強制的 4:3 比例限制，改用彈性上下留白 (`py-12`)，徹底解決在窄螢幕手機上文字被過度擠壓換行的問題。
  - 將手機版上傳區塊內的提示文字稍微放大（`text-xl` 升級為 `text-2xl`），增強易讀性。
- **載入進度提示 (Loading State)**：
  - 在影像右上角的「AFTER」標籤旁新增了**動態的讀取圈圈 (Spinner)**。當使用者網路較慢，正在從雲端下載高品質 3D LUT 色票時，會有明確的載入提示，消除了使用者的等待焦慮。

### 🚀 WebGL 核心引擎與穩定度 (Core Stability)
- **非同步無縫降級機制 (Seamless Fallback)**：
  - 解決了線上版套用社群濾鏡時「偶爾會出現全黑畫面」的 Bug。現在在 3D LUT 圖片下載完成前，系統會先以極速的 CSS 基礎濾鏡「墊檔」，下載完成後再瞬間無縫切換為高品質 WebGL 渲染。
- **GPU 記憶體防護 (Context Loss Recovery)**：
  - 針對記憶體較小的手機或 iOS Safari 瀏覽器，新增了 `webglcontextlost` 與 `webglcontextrestored` 監聽器。若顯示卡因為記憶體不足強制關閉畫布，系統會精準攔截並自動降級回 CSS 濾鏡，**保證 0 閃退、0 黑圖**。
- **非同步解碼防空紋理 (Race Condition Fix)**：
  - 全面導入 `Image.decode()` API。強制確保高解析度的原圖在送進 WebGL 運算前已 100% 解碼完畢，徹底解決因渲染時間差導致的黑圖問題。
- **嚴格的錯誤邊界 (Error Boundaries)**：
  - 在 `webgl-lut.js` 中加入嚴謹的 `try...catch` 與 `gl.getError()` 檢查，並且強制校驗傳入的 LUT 圖片必須是標準的 `512x512`。任何不符合硬體極限 (`MAX_TEXTURE_SIZE`) 的操作都會被攔截並安全降級。

### 💾 資料與後端 (Data & Backend)
- **搜尋分頁 Bug 修復**：
  - 解決了「使用者自己上傳的王家衛濾鏡突然不見」的疑雲。將 Explore 社群牆的單次載入上限 (`PAGE_SIZE`) **從 12 筆大幅提高到 50 筆**，解決了因為舊貼文被擠到第二頁，導致本地端搜尋框 (Client-side Search) 搜不到的問題。
- **資料庫清理**：
  - 移除了名為「test」的測試用社群貼文，維持 Explore 牆的整潔。

### 💻 跨平台深度優化 (Cross-Platform Windows Optimization)
- **頂級字體覆蓋**：
  - 引入了 Google Fonts 的 **「Inter」** 字體，並強制設為全域字體。徹底覆蓋了 Windows 預設較粗糙的 Segoe UI，讓 Windows 使用者也能享受如 Mac 般滑順現代的文字渲染。
- **Firefox 捲軸美化**：
  - 針對 Windows 上的 Firefox 瀏覽器，加入了 `scrollbar-width: thin; scrollbar-color: #27272a #09090b;` 規則，消滅了破壞暗黑質感的粗白預設捲軸。
- **原生沉浸式視窗 (WCO)**：
  - 在 `manifest.json` 中啟用了 `"display_override": ["window-controls-overlay"]`。當 Windows 使用者將此網站安裝為 PWA (桌面應用程式) 時，系統會隱藏傳統的白色標題列，打造出與原生修圖軟體無異的沉浸式體驗。
