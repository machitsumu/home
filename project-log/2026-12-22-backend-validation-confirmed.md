# 2026-12-22｜後端運費驗證函式確認

## 本次確認
使用者提供目前已修改並儲存的 `validateOrder_(order)`。

## 檢查結果
- 已呼叫 `calculateShippingFee_(order)`，由後端重新計算預期運費。
- 已比對 `Number(order.shipping)` 與 `expectedShipping`，不一致時以「運費驗證失敗」拒絕訂單。
- 訂單總額使用 `expectedShipping` 計算，而非直接採用前台傳入的運費。
- 優惠金額仍由 `calculateCourseDiscount_(order)` 重新計算並比對。
- 函式整體邏輯符合本次運費防竄改需求；兩處縮排不一致僅屬格式問題，不影響執行。

## 尚未完成
- 尚未在 Apps Script 編輯器實際執行測試。
- 尚未測試正式下單流程、Google Sheets 寫入及確認 Email 金額。
- Apps Script 尚未部署；維持未部署狀態。

## 下一步
建立不會寫入訂單、不會寄送 Email 的測試函式，先驗證運費計算與錯誤運費拒絕情境，再確認門市欄位規則及完整訂單流程。
