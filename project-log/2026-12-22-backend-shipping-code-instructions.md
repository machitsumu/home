# 後端運費修改程式碼紀錄

日期：2026-12-22

## 本次提供的修改段落
1. 在 `validateOrder_(order)` 中，使用 `calculateShippingFee_(order)` 重算運費，並比對前台傳入的 `order.shipping`。
2. 訂單總額驗證改用後端計算的 `expectedShipping`。
3. 新增頂層函式 `calculateShippingFee_(order)`，依 `itemsText` 判斷守歲小羊免運、實體團體課程、線上基礎課程及一般需寄送商品。

## 規則
- 訂單含「守歲小羊・蘋安」：整筆免運。
- 只有實體團體課程：免運。
- 只有線上基礎課程：免額外運費。
- 其他需寄送商品：小計未滿 NT$1,800 收 NT$60；滿額免運。

## 狀態
- 已提供使用者可直接複製的修改段落。
- 尚未確認使用者已貼入 Apps Script。
- 尚未執行程式測試。
- 尚未部署正式版本。
