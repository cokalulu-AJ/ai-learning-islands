# 學習群島｜AI 探索之旅

以 Three.js 製作的 3D AI 學習主題網站，包含七座主題島、中央燈塔、21 個實作任務與三條推薦航線。

公開網站：https://cokalulu-aj.github.io/ai-learning-islands/

備用公開網址：https://ai-learning-islands-1206.timelessalbatross4.chatgpt.site

## 互動功能

- 360° 拖曳與自動環繞、縮放、平移、點選島嶼聚焦。
- 日夜切換、島名顯示與技能連線。
- 主題搜尋、學習任務、學習手帳下載。
- 任務進度以 localStorage 保存在目前的瀏覽器。
- 電腦與手機介面、鍵盤操作與減少動態效果支援。

## 本機執行

需要 Node.js。在專案資料夾執行：

```sh
node preview.cjs
```

開啟 http://127.0.0.1:4177。靜態網站內容在 `dist/`，透過 HTTP 提供即可，沒有建置步驟。

## 專案結構

| 檔案 | 用途 |
| --- | --- |
| `dist/index.html` | 網站結構 |
| `dist/style.css` | 視覺與響應式版面 |
| `dist/topics.js` | 主題、任務與航線 |
| `dist/world.js` | 3D 場景與鏡頭控制 |
| `dist/app.js` | 介面與學習進度 |
| `dist/vendor/` | Three.js、OrbitControls 與 MIT 授權檔 |

## 設計參考與授權

互動概念參考 [HEART 政策島](https://puma.taipei/heart-island)，以原創低多邊形場景重新設計為 AI 學習群島，未使用參考網站的圖像、程式或文字內容。

Three.js 0.170.0 與 OrbitControls 採 MIT 授權，詳見 `dist/vendor/THREE-LICENSE.txt`。中文字型使用 Google Fonts 的 Noto Sans TC 與 Noto Serif TC。
