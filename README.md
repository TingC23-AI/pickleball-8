# 八人匹克球｜手機可安裝網頁 App

配對每場都會隨機變化，同時顧及出賽公平：盡量休息 1–2 場、最多連打 2 場，並盡量避免重複搭檔和重複對手。若組合都已輪過，系統會優先挑較少重複的組合。

記分可選 11 分或 21 分制，也可切換 Deuce（需領先 2 分）與 Standard scoring（一般計分）。

## 發布至 GitHub Pages

1. 用管理者的 GitHub 帳號建立 **Public repository**。
2. 將本資料夾內的所有檔案（`index.html`、`manifest.webmanifest`、`pwa.js`、`sw.js`、圖示檔）放在 repository 最上層。
3. 開啟 **Settings → Pages**，在 **Build and deployment** 選 **Deploy from a branch**，選 `main` 和 `/(root)`，按 **Save**。
4. 等 Pages 顯示網址後，用 HTTPS 網址開啟。8 位球員都可直接使用，不用帳號。

## 安裝到手機

- iPhone／iPad：用 Safari 開啟網站，點「分享」→「加入主畫面」。
- Android：用 Chrome 開啟網站，點右上角「⋮」→「安裝應用程式」或「加入主畫面」。

頁面也有「安裝 App」按鈕，支援瀏覽器原生安裝時會直接呼叫安裝提示。安裝後可從主畫面像 App 一樣開啟；頁面外殼可離線開啟，房間即時同步需要網路。

安裝後啟動的是共用首頁。要加入某場比賽，將收到的完整房間網址貼進「加入房間」欄位即可。

## 資料

GitHub Pages 只託管網頁，不是比賽資料庫。配對、評分和紀錄存在已加入成員的瀏覽器並即時同步；請保留至少一台裝置上的瀏覽器資料。每位球員安裝 App 不代表其紀錄會永久備份。
