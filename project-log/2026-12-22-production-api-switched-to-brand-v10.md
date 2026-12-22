# 2026-12-22｜正式網站 API 切換至品牌帳號部署 v10

## 已確認的 v10 設定
- 部署版本：10
- 執行身分：`machitsumu.tw@gmail.com`
- 誰可以存取：`所有人`
- 新 Web App URL：`https://script.google.com/macros/s/AKfycbxOjySkTxI99Zw1AKntVBoFLc_JFdQhgHlpqMQ75kG-QYOKKC2IynGlQBZD3KiCtYHT0g/exec`

## 前台修改
已更新 `index.html` 中唯一的 `ORDER_API_URL`：
- 舊 v9 URL：`https://script.google.com/macros/s/AKfycbz0lnqSE3l4pQootnUlCj80dkgldlMS7IHszC3sz2V6SDGxOOQwP0Ofx2NHcotKQQLbAg/exec`
- 新 v10 URL：`https://script.google.com/macros/s/AKfycbxOjySkTxI99Zw1AKntVBoFLc_JFdQhgHlpqMQ75kG-QYOKKC2IynGlQBZD3KiCtYHT0g/exec`

僅替換 API URL，未修改其他前台程式碼。
原 v9 Apps Script 部署保留，作為回復依據。

## GitHub
- 前台修改 commit：`7235d0369920be1d5126bf48408b6d8b0012883f`
- 前台檔案：`index.html`

## 後續驗收
- 等待 GitHub Pages 更新完成。
- 不要求使用者重複下單。
- 必須先規劃不會建立重複正式訂單的寄件測試／既有訂單處理方式，再驗證 v10 的實際寄件能力。
- 此次切換僅代表前台 API URL 已更新，不代表端到端訂單及 Email 寄送已驗收成功。
