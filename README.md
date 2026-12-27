# 班表助手 PWA（GitHub Pages 部署）

給 iOS 同事 Safari「加入主畫面」全螢幕使用，資料存在各自手機瀏覽器（localStorage），不用登入。

## 部署步驟
1. GitHub 建一個新的 public repository（例如 `shift-assistant`）。
2. 把本資料夾所有檔案上傳到 repo 根目錄（`index.html` 要在最上層，`icons/` 資料夾一起上傳）。
3. Repo → Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`，Save。
4. 等 1–2 分鐘，網址會是 `https://<帳號>.github.io/<repo-name>/`。
5. 把網址傳給同事：Safari 開啟 → 分享 →「加入主畫面」→ 之後從圖示開就是全螢幕 App。

## 注意
- 更新版本時改 `sw.js` 的 `CACHE_VERSION`，同事重新開啟會自動更新快取。
- 同事清除 Safari 網站資料會遺失紀錄，請提醒不要清。
