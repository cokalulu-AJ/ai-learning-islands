學習群島｜AI 探索之旅

第七堂課：3D 互動主題網站
參考體驗：https://puma.taipei/heart-island
以原創低多邊形 3D 場景重新設計為 AI 學習主題，未使用參考網站的圖像、程式或文字內容。

操作方式
滑鼠左鍵拖曳／手機單指滑動：360 度旋轉
滾輪／手機雙指：縮放
右鍵拖曳／手機雙指滑動：平移
點選島嶼、島名或學習清單：聚焦主題並查看三個學習任務
底部工具列：自動環繞、島名、技能連線與縮放
右上角：回到全景、日夜切換、操作說明
學習手帳：查看全部進度，下載文字紀錄
任務進度儲存在目前瀏覽器的 localStorage，不會在裝置間同步。

本機預覽
在這個資料夾執行 node preview.cjs，然後開啟 http://127.0.0.1:4177
請使用 HTTP 伺服器開啟，ES Modules 無法由 file:// 直接啟動。

主要檔案
dist/index.html：網站結構
dist/style.css：樣式與手機版介面
dist/topics.js：學習主題、任務與推薦航線
dist/world.js：Three.js 3D 場景與鏡頭控制
dist/app.js：主題清單與學習進度互動
dist/vendor/：Three.js 0.170.0、OrbitControls 與 MIT 授權

學習內容是依 AI 課程專案主題整理的練習建議，不代表已完成各課程的學習或評量。
