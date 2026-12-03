咖必冊店 本命測驗館｜資料夾說明
================================

放在 GitHub：https://github.com/kapi-tshehtiam/kapi-quiz （GitHub Pages 對外發布）
對外網址：https://kapi-tshehtiam.github.io/kapi-quiz/index.html
（2026/12/03 起由 pCloud filedn.com 搬來；filedn.com 憑證故障，全球連不上）
官網頁面：QDM 自訂頁面，用「QDM嵌入碼.txt」嵌入。

資料夾結構（名稱不要改，改了官網會連不到）
  index.html          測驗引擎（翻頁、計分、結果、分享卡）。通常不用動。
  data/site.json      店名、測驗館介紹文字、到店活動文案、免責聲明。
  data/quizzes.json   測驗館目錄：有哪些故事、排列順序、上線狀態。
  data/types.json     16 型共用的關鍵字與四個面向說明。
  data/recs.json      16 型「本命書房」：主題、推薦語、推薦書（每型可放多本，結果頁每次隨機顯示 3 本）。
  quizzes/*.json      每個故事一份題本（章節、插畫、題目、16 型故事稱號）。
  art/forest/         森林深處的守護者的插畫（WebP）。題本的 img 欄位指到這裡；
                      換圖時用同一個檔名覆蓋即可。原圖在 Google 雲端硬碟
                      「森林深處的守護者_北歐扁平插畫」資料夾。
  test.html           測試頁：跟 index.html 一樣，但可在 QMAP 讀試作版題本，不影響正式版。

常見更新
  ・加推薦書：在 data/recs.json 該型的 books 加一筆（官網新上架的繪本都要加），欄位：
      title 書名、author 作者、isbn、price 定價、note 推薦語、desc 介紹（點「看介紹」展開）
      url 官網商品頁（填了才會出現「看這本書 →」連結；沒填顯示「店內有售」）
      img 封面圖網址（可省略，沒填會顯示書名首字的書背）
  ・分享卡：每個題本的 card 設定 name（星辰卡／動物卡／星球卡）、label 卡片抬頭、
      layout（constellation 星辰連線／art 用結果插畫）與配色。
  ・新增故事：把新題本放進 quizzes/，在 data/quizzes.json 加一筆 "status":"live"。
  ・暫時下架故事：quizzes.json 把該筆 status 改成 "hidden"。

改完一定要做
  到 QDM 自訂頁面，把嵌入碼裡的  var V='1';  數字 +1，
  讀者才會拿到新版（避免瀏覽器用舊快取）。

注意
  這個 GitHub 專案是公開的，任何人都看得到檔案，只放要公開的檔案。
  改檔案：在 GitHub 網頁點檔案 → 鉛筆圖示編輯 → Commit changes，約 1 分鐘後網站更新。
  備份：同一包檔案存一份在 Google 雲端硬碟「MBTI測驗資料庫」。
