# lessons｜公開教材庫

課堂教材網頁的正本與部署處（GitHub Pages）。

- 網址：`https://flyshan2010.github.io/lessons/<單元資料夾>/<檔名>`
- 一個資料夾＝一個教學節次；檔名序號＝上課順序（`0.pretest`～`4.exam`）。
- 每頁單檔離線、無外部字型與 CDN、帶 `noindex`。
- 不放學生姓名、座號名單、查詢碼；推送前由 `scripts/pre-push.sh` 檢查。
- `study-orbit/<題本代碼>/`：自學星圖看圖題的插圖（題目只存檔名，星圖從這裡讀；例 `study-orbit/x-sb-4a/sb_paoding.webp`，來源＝`教學簡報/成語/成語51-75/_ai生圖/sb_*.jpg` 縮成 800px webp）。
