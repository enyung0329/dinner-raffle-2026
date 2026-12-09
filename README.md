# 抽獎活動（祝您中大獎）

單一 HTML 的抽獎活動頁面，可透過 GitHub Pages 開啟。

## 功能

- 可選摸彩券號碼或來賓姓名名單
- 支援 Excel 複製貼上姓名；抽出後直接顯示人名
- 獎品清單可手動新增或以 CSV 匯入
- 支援一般獎、大獎、贊助人、中途新增與修改獎項
- 抽出後以大畫面公告，並可列印最終中獎名單
- 一人最多中獎一次；大獎待一般獎抽完後開放

## GitHub Pages

此專案已含 GitHub Actions 部署流程。將內容推送到 `main` 分支後，GitHub Actions 會部署靜態網站。到 repository 的 **Settings → Pages** 確認 Build and deployment source 設為 **GitHub Actions**。部署完成後，網站網址會顯示在 Pages 設定頁。

## 抽獎資料與隱私

這是純前端網頁，不會把參加者名單或中獎資料傳送到 GitHub 或伺服器。抽獎資料存放在目前操作裝置的瀏覽器 `localStorage`，因此不同裝置或不同瀏覽器不會自動同步。活動時請在同一台主控電腦和同一個瀏覽器操作。公開的是程式碼與網頁本身，不要把真實來賓名單或其他個人資料加入 repository。
