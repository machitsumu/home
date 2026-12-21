# doPost(e) 正式訂單流程檢查

日期：2026-12-22

## 檢查範圍
依使用者提供的完整 doPost(e) 函式，檢視訂單驗證、訂單建立、Google Sheets 寫入及確認 Email 的執行順序。

## 目前流程
1. 讀取 e.parameter.orderData 並解析 JSON。
2. 呼叫 validateOrder_(order)。
3. 後端重新計算優惠金額並更新 order.discount。
4. 取得訂單工作表。
5. 取得 Script Lock，等待鎖定。
6. 建立訂單編號及訂單時間。
7. appendRow() 寫入訂單資料。
8. 釋放鎖定。
9. 呼叫 sendOrderEmail_() 寄送確認 Email。
10. 更新 Email 寄送時間及狀態欄位。
11. 回傳處理結果。

## 初步檢查
- 訂單驗證在建立訂單、寫入試算表及寄送 Email 之前執行。
- appendRow() 是正式寫入訂單的副作用。
- sendOrderEmail_() 是寄送確認 Email 的副作用。
- createOrderNumber_(true) 可能涉及正式訂單編號計數，需檢查函式內容才能確認。
- Email 失敗不會取消已寫入的訂單；程式會記錄寄送失敗狀態。
- emailSent=true 表示寄送函式未拋出錯誤，回傳文字亦表明「寄送要求已提交」，不應解讀為收件匣已實際收到信件。
- 目前尚未執行 doPost(e)，也未建立測試訂單或寄送測試 Email。

## 安全測試原則
不可直接以有效測試訂單呼叫正式 doPost(e)，因為這可能建立正式訂單、更新編號、寫入 Google Sheets 並寄送 Email。應先檢查訂單編號函式及相關依賴，設計不會觸發正式寫入與寄信的測試方式。

## 待辦
1. 檢查 createOrderNumber_(...) 完整函式，確認是否修改計數器或其他資料。
2. 視需要檢查 getOrderSheet_()、createParentResponse_() 等相關函式。
3. 確認可安全測試的方式，再安排正式下單流程驗證。
4. 測試完成且使用者明確同意前，不部署 Apps Script。
