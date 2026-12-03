# Handoff — 2026-12-03

## 現在在做什麼
n8n 已從 Zeabur 搬到新位置 `https://n8n.hitorigs.live`，報到系統的網址已全面更新並上線。

## 馬上要做的事（優先順序）
1. 活動前用一張測試票完整跑一次「掃描 → 查詢 → 確認報到」（`/webhook/confirm` 尚未測試，會寫入 Google Sheets）
2. 活動前執行 `python3 switch-event.py <新分頁名稱>`，讓三條 workflow 指向新分頁
3. （可選）清掉 `.claude/settings.local.json` 裡含舊網址、舊 API key 明文的過期權限規則

## 注意事項 / 踩坑紀錄
- n8n 搬家後 workflow ID 不變，但 API key 要在新 n8n 重新產生（舊 key 會回 401）
- `BASE` 網址結尾**不要加 `/`**，否則會變成 `//webhook/...`（GitHub 網頁上曾誤改過一次）
- 遠端曾有網頁直接改的 commit，push 前記得先 `git fetch` 看一下
- 前端**不能**從 n8n webhook 托管：n8n 強制加 `Content-Security-Policy: sandbox`，會封鎖 `getUserMedia`
- iOS Safari 不支援 `BarcodeDetector`，掃描靠 `jsQR` + canvas fallback
- API key 不可寫在程式碼裡，讀 `.env`（已加入 `.gitignore`）

## 相關檔案
- `index.html` — 前端頁面（GitHub Pages 實際上線版本）
- `checkin.html` — 舊版前端
- `switch-event.py` — 活動切換腳本（`BASE_URL` 已改新網址）
- `.env` — 新 n8n API key（不進 git）
- `CHECKIN-GUIDE.md` — 操作說明

## 最後狀態
- branch: main，最新 commit `e98d565`，已 push
- n8n：`https://n8n.hitorigs.live`，三條 workflow（`YIJcZAAo6U95s54H` / `c6lb85w2uFtg9H8p` / `C7gnM6Nm92eJ3ZwF`）均 active
- GitHub Pages：https://hitorigs.github.io/meetup-checkin/（已確認使用新網址）
