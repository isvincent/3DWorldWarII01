# 第二次世界大戰・戰情室（WWII War Room）

一個在瀏覽器裡執行的 **3D 互動歷史教學網頁**。學生走進 1940 年代的盟軍戰情室，看標圖桌上的世界地圖隨 1937–1945 年的時間演進改變顏色，配合部隊、艦隊、飛機與箭頭動畫，自動導覽 23 個二戰關鍵事件。

- 純前端單頁：`index.html` 一個檔案即可執行，不需要安裝或建置
- 支援 **RWD**（手機直式／橫放、平板、筆電、大螢幕投影）
- 支援 **PWA**（可安裝到桌面或手機主畫面，首次開啟後可離線使用）

---

## 功能特色

| 類別 | 內容 |
| --- | --- |
| 3D 場景 | Three.js 建立的戰情室：標圖桌、膠帶加固的窗戶、窗外城市與探照燈、吊燈、吊扇、沙包、檔案櫃、宣傳海報 |
| 世界地圖 | 真實國界資料，依日期上色：軸心國、軸心佔領區、同盟國、蘇聯（1941.6 前）、盟軍佔領區、中立國；以太平洋為中心不切斷 |
| 動態部隊 | 逐漸伸長的攻勢箭頭、轉動砲塔的戰車、航行的艦隊與航艦、螺旋槳轉動的飛機、爆炸與原子彈蕈狀雲 |
| 儀表與顯示器 | 大螢幕（事件標題與各國軍機產量長條圖）、三個指針儀表、翻牌日期、雷達掃描、示波器（顯示實際音訊波形）、電傳打字機、時鐘 |
| 互動人物 | 參謀長、2 位標圖員、情報官、後勤官、氣象官、無線電員、雷達員、衛兵：點擊後會轉身揮手並解說目前事件；標圖員會走到事件位置用長桿推動標記 |
| 互動器材 | 雷達、無線電（以摩斯電碼發送年份）、電話、地球儀、空襲警報器、電傳打字機、吊扇 |
| 教學內容 | 23 個事件（1937 盧溝橋事變 → 1945 聯合國成立），每則都有說明、「影響」與「想一想」討論問題 |
| 聲音 | Tone.js 合成的背景音、摩斯電碼、雷達聲、爆炸、空襲警報、勝利號角；可開啟中文語音旁白（Web Speech API） |
| 自動播放 | 自動切換事件與鏡頭運鏡；可調速度 0.75× / 1× / 1.5× / 2×；開旁白時會等旁白念完才換下一則 |

## 操作方式

| 裝置 | 操作 |
| --- | --- |
| 電腦 | 左鍵拖曳旋轉、滾輪縮放、右鍵拖曳平移；點人物與器材互動；點地圖圖釘跳到該事件 |
| 手機／平板 | 單指旋轉、雙指縮放；「全景」按鈕回到整體視角；資訊卡與儀表板可收合 |
| 鍵盤 | `空白鍵` 播放／暫停、`←` `→` 上／下一個事件、`H` 回到全景 |

## 專案結構

```
ww2-war-room/
├── index.html             # 首頁：完整程式（HTML + CSS + JavaScript 模組）
├── manifest.webmanifest   # PWA 設定（名稱、圖示、顯示模式、主題色）
├── sw.js                  # Service Worker：離線快取
├── icons/
│   ├── icon.svg           # 向量圖示（瀏覽器分頁）
│   ├── icon-192.png       # App 圖示 192×192
│   ├── icon-512.png       # App 圖示 512×512
│   ├── maskable-512.png   # Android 可遮罩圖示（內容在安全區內）
│   └── apple-touch-icon.png  # iPhone／iPad 主畫面圖示 180×180
├── .nojekyll              # 讓 GitHub Pages 直接提供檔案，不經過 Jekyll
├── .gitignore
└── README.md
```

## 使用的技術

| 套件 | 版本 | 用途 | 來源 |
| --- | --- | --- | --- |
| [Three.js](https://threejs.org/) | 0.160.0 | 3D 幾何、光源、陰影、鏡頭、OrbitControls | jsDelivr |
| [Tone.js](https://tonejs.github.io/) | 14.8.49 | 音效合成與波形分析 | cdnjs |
| [topojson-client](https://github.com/topojson/topojson-client) | 3.1.0 | 解析世界地圖資料 | jsDelivr |
| [world-atlas](https://github.com/topojson/world-atlas) | 2.0.2 | 1:110m 世界國界資料 | jsDelivr |
| Noto Sans TC／Noto Serif TC | — | 中文字型 | Google Fonts |
| Web Speech API | — | 中文語音旁白 | 瀏覽器內建 |

所有函式庫都從 CDN 載入，專案本身不需要 `npm install`。

## 本機執行

網頁使用 ES Module 和 Service Worker，**不能直接雙擊 `index.html` 開啟**（`file://` 會被瀏覽器擋下），請用任一種本機伺服器：

```powershell
# Python
python -m http.server 8777
```

```powershell
# Node.js
npx serve .
```

再用瀏覽器開啟 <http://localhost:8777>（或終端機顯示的網址）。也可以用 VS Code 的 Live Server 擴充功能。

## 上傳到 GitHub 並用 GitHub Pages 發布

1. 在 GitHub 建立新的儲存庫（例如 `ww2-war-room`）。
2. 把本資料夾的所有檔案上傳（網頁上傳：**Add file → Upload files**，記得包含 `icons/` 資料夾與 `.nojekyll`）。或用指令：

   ```powershell
   git init
   git add .
   git commit -m "WWII war room: 3D interactive lesson with RWD and PWA"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/ww2-war-room.git
   git push -u origin main
   ```

3. 進入儲存庫 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 約 1–2 分鐘後即可從 `https://<你的帳號>.github.io/ww2-war-room/` 開啟。

> 所有路徑都使用相對路徑（`./`），放在子路徑（`/ww2-war-room/`）或自訂網域都可以正常運作。

## PWA 安裝與離線使用

- **電腦（Chrome／Edge）**：網址列右側的「安裝」圖示，或畫面下方的 📲「安裝」按鈕。
- **Android（Chrome）**：選單 → 「安裝應用程式」或「加到主畫面」。
- **iPhone／iPad（Safari）**：分享 → 「加入主畫面」。

第一次開啟時，Service Worker 會快取網頁、圖示、3D 引擎、音效函式庫與地圖資料；之後即使沒有網路也能開啟上課。離線時畫面上方會顯示提示。

### 更新網站內容後

修改 `index.html` 後，請把 `sw.js` 第一行的 `VERSION`（例如 `v1.0.0` → `v1.0.1`）改掉再上傳，讓使用者的瀏覽器清掉舊快取。使用者下次開啟會看到「已下載新版本，重新整理頁面即可更新」的提示。

## RWD 版面說明

| 螢幕 | 版面 |
| --- | --- |
| 手機直式（≤ 760px） | 資訊卡移到下方並預設收合；儀表板只顯示日期，可展開；按鈕只留圖示 |
| 手機橫放（高度 ≤ 500px） | 隱藏標題列，資訊卡縮小靠左上，時間軸變矮 |
| 平板直式（761–1024px） | 資訊卡移到下方，避免擋住地圖 |
| 平板／小筆電（761–1180px） | 面板寬度與字級縮小 |
| 大螢幕／投影（≥ 1800px） | 字級與面板放大，後排學生也看得清楚 |

此外也支援瀏海與圓角螢幕的安全區（`safe-area-inset`），旋轉螢幕時鏡頭會自動重新取景。

## 教學建議

1. **全班導覽（15 分鐘）**：投影後按「自動播放」，開啟旁白與音效。
2. **分組探究**：各組負責一個戰場（中國、歐洲、太平洋、北非），在時間軸上找出該戰場的事件，回答卡片上的「想一想」。
3. **地圖觀察**：比較 1942 年中與 1945 年初的地圖顏色和儀表數字，說明戰局轉折。
4. **延伸討論**：軍機產量長條圖與戰爭結果的關係、原子彈的使用與戰後國際秩序。

## 注意事項

- 地圖上的國界是現代國界（world-atlas），控制範圍是依事件日期的**教學示意**，並非精確的歷史邊界；儀表板的陸地控制比例也是從地圖估算的概略數字。
- 軍機產量為常見的統計數字，不同來源略有差異。
- 語音旁白使用裝置內建的中文語音，不同裝置的聲音與支援程度不同；iOS 需要先點一下畫面才能播放聲音。
- 建議使用最新版 Chrome、Edge、Safari 或 Firefox；較舊的手機可能比較耗電或發熱。

## 授權

教學用途歡迎自由使用與修改。第三方函式庫與地圖資料依各自授權（Three.js：MIT、Tone.js：MIT、topojson-client：ISC、world-atlas：ISC，資料源自 Natural Earth 公有領域）。
