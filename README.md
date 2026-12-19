# 喵喵讀書日記

## 上線（免費）
1. 把整個資料夾內容上傳到 GitHub Pages、Netlify 或 Cloudflare Pages（必須是 https）。
2. 用手機或電腦瀏覽器打開網址，選「加入主畫面／安裝」。第一次載入後即可離線使用。

## 接 AI（選填）
到 Google AI Studio 申請 Gemini API Key，開啟網頁 →「統計」→ 設定，貼上 Key 並確認模型名稱。
沒有 Key 或呼叫失敗時，自動使用本地規則回覆。Key 只存在使用者自己的瀏覽器。

## 更新版本
修改 index.html 後，把 sw.js 裡的 V 改成新的版本號（例如 miaomiao-v2），使用者才會拿到新檔。

## 資料
全部存在瀏覽器 localStorage，清除瀏覽器資料會一併消失。
