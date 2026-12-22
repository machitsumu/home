# 2026-12-22｜品牌 Gmail 建立 Apps Script 部署 v10

## 使用者回報
新增部署作業成功，畫面顯示：
- 版本：10
- 時間：2026-12-22 上午 8:52
- 部署作業 ID：`AKfycbxOjySkTxI99Zw1AKntVBoFLc_JFdQhgHlpqMQ75kG-QYOKKC2IynGlQBZD3KiCtYHT0g`
- Web App URL：`https://script.google.com/macros/s/AKfycbxOjySkTxI99Zw1AKntVBoFLc_JFdQhgHlpqMQ75kG-QYOKKC2IynGlQBZD3KiCtYHT0g/exec`

## 目前狀態
- 品牌 Gmail 已可開啟原 Apps Script 專案。
- 品牌 Gmail 已依指示建立新網頁應用程式部署 v10。
- 新 URL 與原正式部署 v9 URL 不同。
- GitHub 前台目前尚未更新，正式網站仍使用原本的 v9 URL。
- 原 v9 部署保留，不刪除。
- 尚未完成以新 URL 的端到端測試，也尚未確認寄件是否成功。

## 下一步
先在 Apps Script「部署作業」管理畫面檢查 v10 的設定，確認：
1. 類型為網頁應用程式。
2. 執行身分為 `machitsumu.tw@gmail.com`。
3. 誰可以存取為「所有人」。
若設定正確，再將 GitHub 前台 `ORDER_API_URL` 更新為 v10 URL，並保留舊 URL 作為回復依據。不要要求使用者再次下單；寄件驗證需先設計不會產生重複正式訂單的安全方式。
