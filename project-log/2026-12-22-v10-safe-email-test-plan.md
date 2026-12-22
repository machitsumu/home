# 2026-12-22｜v10 寄件驗收：安全測試步驟

## 背景
正式網站前台 `ORDER_API_URL` 已切換至品牌 Gmail 建立的 Apps Script Web App v10。部署設定已確認：
- 執行身分：`machitsumu.tw@gmail.com`
- 存取權限：所有人

## 安全限制
- 不可要求使用者再次提交正式訂單。
- 先使用 Apps Script 專案中既有的 `testEmailAuthorization()` 測試寄件授權；此測試寄送獨立授權測試信，不建立訂單、不寫入訂單試算表。
- 若授權測試成功，再檢查並使用既有 `testOrderEmail()`，以合成的 `TEST-` 訂單資料呼叫 `sendOrderEmail_()`，不建立正式訂單。
- 既有程式未發現可依訂單編號重寄確認信的正式重寄機制；不得假設存在。
- 測試前需確認目前 Apps Script 編輯器右上角帳號仍為 `machitsumu.tw@gmail.com`。
- 若測試函式不存在、程式內容與已知版本不同、或測試函式要求真實訂單資料，先停止並檢查程式，不可自行改寫正式訂單流程。

## 本次驗收順序
1. 在品牌 Gmail 的 Apps Script 編輯器中，選取函式 `testEmailAuthorization` 並按「執行」。
2. 完成 Google 授權提示（如有）。
3. 檢查品牌 Gmail 收件匣／垃圾郵件匣，確認測試信是否收到；記錄執行結果及錯誤訊息。
4. 成功後再檢查 `testOrderEmail()` 的收件對象與合成資料，確認不會寫入訂單表，再執行。
5. 測試完成後再評估既有失敗訂單的確認信處理方式；不得重複建立訂單。
