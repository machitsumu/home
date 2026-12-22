# 2026-12-22｜寄件函式檢查完成，準備執行測試訂單信

## 已檢查：sendStoreEmail_()
- 讀取 `CONFIG.SENDER_EMAIL`，未設定時會停止並報錯。
- 讀取目前 Apps Script 有效執行帳號。
- 使用 `GmailApp.getAliases()` 取得可用寄件別名。
- 若設定的寄件地址既不是有效執行帳號，也不是 Gmail 別名，會停止寄件並回報錯誤。
- 通過檢查後，使用 `GmailApp.sendEmail()` 寄出郵件，並設定寄件者名稱及 reply-to。
- 未見建立正式訂單或寫入 Google Sheets 的程式。

## 測試安全性判定
結合已檢查的三個函式：
1. `testOrderEmail()` 建立合成測試資料及 TEST 編號。
2. `sendOrderEmail_()` 組合郵件內容。
3. `sendStoreEmail_()` 驗證寄件地址後寄信。

未見呼叫正式訂單流程或寫入試算表的操作。測試收件地址由有效執行帳號取得。

## 執行前提醒
在品牌帳號 `machitsumu.tw@gmail.com` 的 Apps Script 編輯器中執行 `testOrderEmail()`。這會寄出一封主旨含 TEST 編號的測試訂單確認信至品牌帳號。不要執行正式下單，也不要重下已存在的訂單。

## 尚未完成
此紀錄僅代表程式碼檢查完成，`testOrderEmail()` 尚待使用者執行及確認收件。
