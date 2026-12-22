# 2026-12-22｜品牌 Gmail 已成功開啟 Apps Script 專案

## 確認結果
使用者確認登入 `machitsumu.tw@gmail.com` 後，能成功開啟原 Apps Script 專案網址；Apps Script 右上角顯示的登入帳號也是 `machitsumu.tw@gmail.com`。

## 意義
- 品牌 Gmail 對 Apps Script 專案的分享權限已足以開啟及編輯專案。
- 品牌 Gmail 對訂單試算表也已確認具有編輯權限，且能正常開啟。
- 目前不需要轉移 Apps Script 專案擁有權，下一步可由品牌 Gmail 在同一專案建立新的網頁應用程式部署，讓執行身分改為品牌 Gmail。
- 新部署會產生新的 Web App `/exec` URL；必須先完成部署及授權、確認設定，再更新 GitHub 前台的 `ORDER_API_URL`。
- 原有正式部署 v9 暫時保留，作為回復方案；不可刪除。
- 不要求使用者再次建立訂單。Email 寄件驗證應採安全方式進行，並先確認是否有既有訂單重寄機制。

## 下一步操作原則
先確認使用者目前在品牌 Gmail 帳號下、已開啟正確的原 Apps Script 專案。之後逐步引導建立新部署，部署設定為網頁應用程式、執行身分「我」、存取權限「所有人」。在使用者回報每一步畫面前，不假設部署已完成。
