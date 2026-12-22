# 2026-12-22｜確認品牌 Gmail 可開啟訂單試算表

## 確認結果
使用者確認：登入 `machitsumu.tw@gmail.com` 後，可以正常開啟訂單 Google 試算表：
`https://docs.google.com/spreadsheets/d/1ovcl2QQzsbdvFstOUpbYT59tZXZboXSJJMuspRnVVOk/edit?gid=255793595#gid=255793595`

## 已知權限
- Apps Script 專案：品牌 Gmail 顯示為編輯者（使用者確認）。
- 訂單試算表：品牌 Gmail 顯示為編輯者（使用者確認）。
- 品牌 Gmail 可以開啟試算表。

## 判斷與下一步
試算表分享權限及品牌帳號開啟試算表的能力已確認正常。接下來應單獨確認 Apps Script 專案：
1. 由原專案帳號開啟 Apps Script 專案。
2. 從 Apps Script 編輯器複製專案網址（應包含 `script.google.com` 與 `/projects/`），不要再提供試算表網址或 Web App 的 `/exec` 網址。
3. 再用品牌 Gmail 開啟該專案網址，觀察是否仍出現無法開啟訊息。
在釐清前不轉移擁有權、不重新部署、不要求重複下單。
