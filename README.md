# 投胎推演：AI推演你的一生

單檔 HTML 遊戲，`index.html` 為檔案版，`docs/index.html` 為 GitHub Pages 備用版（兩者相同，改版時同步複製）。

- AI 推演：前端直呼 jarvisclaw auto/free 免費接口，失敗重試、無本地代班。
- 託夢聯機（調味，非主玩法）：逝世時留一句託夢進全服夢池，新一世出生隨機抽一則別人的夢，AI 在故事裡小幅呼應。夢池只存真人留下的話，空池誠實顯示，不塞假夢。
- 夢池後端：Supabase Edge Function `toutai`（專案 ensrvkbsstteilwztzoz），原始碼在 `supabase/functions/toutai/index.ts`。
  - `GET /pool`、`POST /submit`、`POST /random`、`POST /like`
  - 資料存在既有 `zongmen_store` 表專屬列 `id='toutai-dreams'`（部署 token 不能建新表）。
  - 測試夢清理：把 `[id, deviceId]` 加進後端 `CLEANUP_DREAMS` 再部署，冪等刪除，不是公開刪除端點。
- 上網頁：等杜曜安建 GitHub repo（建議名 `toutai-tuiyan`，Public），推送後開 Pages（main + /docs）。

驗證：`node test-harness.js`（DOM 點按流程 + 託夢 mock + 1000 局模擬）。
