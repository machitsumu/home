# 2026-12-22｜訂單確認信測試函式安全檢查

## 已檢查：testOrderEmail()
- 建立合成測試訂單資料，收件地址為 `Session.getEffectiveUser().getEmail()`。
- 使用 `TEST-` 前綴測試編號。
- 呼叫 `sendOrderEmail_()`。
- 函式本身沒有建立正式訂單、呼叫 `doPost()` 或寫入 Google Sheets。

## 已檢查：sendOrderEmail_()
- 組合訂單確認信主旨、純文字及 HTML 內容。
- 最後呼叫 `sendStoreEmail_()`。
- 函式本身未見建立訂單或寫入 Google Sheets 的操作。

## 尚待確認
真正執行寄件的 `sendStoreEmail_()` 尚未檢查。執行 `testOrderEmail()` 前，需確認寄件函式的寄件帳號、寄件方式及是否存在其他副作用。

## 狀態
- `testEmailAuthorization()`：成功，品牌 Gmail 已收到測試信。
- `testOrderEmail()`：尚未執行。
- 正式訂單：不建立、不重下。
