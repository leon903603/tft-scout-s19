# 部署與跨裝置使用指南（完全免費）

本專案為純靜態前端網頁（無後端、無須 AWS、無須建置步驟），只需把以下三個檔案一起部署到免費靜態託管平台即可：

- `index.html`（主程式與內嵌 S19 資料）
- `manifest.webmanifest`（PWA 桌面安裝設定）
- `sw.js`（離線快取 Service Worker）

---

## 1. 免費靜態託管（免綁信用卡，個人使用完全免費）

### 方式 A：Netlify Drop（最直覺、免註冊 Git）
1. 打開 [app.netlify.com/drop](https://app.netlify.com/drop)。
2. 直接把 `index.html`、`manifest.webmanifest`、`sw.js` 所在資料夾拖曳進去即可上線，取得 `https://xxx.netlify.app` 網址。

### 方式 B：Cloudflare Pages
1. 登入免費 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**。
2. 上傳 `index.html`、`manifest.webmanifest`、`sw.js`，即可獲得 `https://xxx.pages.dev` 網址（不限流量）。

### 方式 C：GitHub Pages
1. 建立公開或個人 Repository，上傳上述三個檔案。
2. 到 **Settings** → **Pages**，選擇 `main` branch 根目錄即可上線。

---

## 2. 不同裝置怎麼共用資料？

### 方式一：免雲端資料庫（內建「複製當局連結」）
- 在網站上按 **「🔗 複製當局連結」**，會把目前 7 家的偵查狀態直接編碼進網址（`#state=...`）。
- 把網址傳給手機或另一台電腦打開，就會立刻還原同一局畫面，**完全不用設定任何資料庫**。

### 方式二：即時自動同步（選配，Firebase Firestore 免費額度）
若希望手機點一下、電腦螢幕立刻跟著跳動：
1. 到 [Firebase Console](https://console.firebase.google.com/) 建立免費專案 → 啟用 **Firestore Database**。
2. 在 Firestore **Rules** 設定：
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /tft_scout_rooms/{roomId} {
         allow read, write: if request.resource == null
           || request.resource.data.payload.size() < 200000;
       }
     }
   }
   ```
3. 複製 Web App 的 `firebaseConfig` JSON，點網站右上角 **「☁️ 雲端同步」** 輸入同步碼與設定即可；再用 **「複製同步連結」** 讓其他裝置一鍵連入。
