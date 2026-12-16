# 抽獎活動（祝您中大獎）

網站：https://enyung0329.github.io/dinner-raffle-2026/

## 主持人操作

1. 選擇摸彩券號碼或來賓姓名，加入獎品或從 Excel 貼上匯入。
2. 一般獎由下往上抽，之後逐一抽大獎。抽獎中可新增、修改及拖拉排序。每人最多中獎一次。
3. 中獎後會顯示公告，列印功能可輸出最終中獎名單。

## 來賓即時觀看

主持人先完成一次 Firebase 設定。沒有設定時，本機抽獎仍可使用。

1. 到 https://console.firebase.google.com/ 建立專案並新增網頁應用程式，取得 firebaseConfig。
2. 在 Authentication 的 Sign-in method 啟用 Anonymous，建立 Realtime Database，將資料庫網址加入設定的 databaseURL。
3. 在網站展開「首次設定雲端同步」，複製資料庫規則，貼到 Firebase Realtime Database 的 Rules 並發布。請勿使用公開寫入規則。
4. 將 firebaseConfig 貼進網站，按「建立分享活動」。分享連結或 QR Code 給來賓。來賓開啟後即可觀看，不需要登入。
5. 主持人重新整理網頁後，按「恢復同步」。請使用原本的瀏覽器，以保留匿名登入與本機抽獎資料。

## 隱私與網路

即時同步需要網路及 Firebase。只有已公布的獎品、贊助人與中獎姓名或號碼會上傳；完整來賓名單留在主持人的瀏覽器。取得分享連結的人都可以看公告，請先確認姓名公告方式符合活動需求。不要將真實名單或私密金鑰提交到公開 GitHub。Firebase 服務有用量限制，活動前請先測試。
