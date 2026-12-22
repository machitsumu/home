# 2026-12-22｜確認訂單試算表與 Apps Script 專案網址

## 本次釐清
使用者提供的網址為 Google 試算表：
- 訂單試算表：`https://docs.google.com/spreadsheets/d/1ovcl2QQzsbdvFstOUpbYT59tZXZboXSJJMuspRnVVOk/edit?gid=255793595#gid=255793595`

此網址不是 Apps Script 專案網址。Apps Script 專案通常使用 `script.google.com/...` 且專案頁面網址包含 `/projects/`。

## 目前狀況
- 使用者先前確認品牌 Gmail 在 Apps Script 專案的共用名單中角色為「編輯者」。
- 使用者提供上述試算表網址後，回報畫面顯示「Sorry, unable to open the file at this time. Please check the address and try again.」
- 尚未確認錯誤是否發生於品牌 Gmail 帳號下，也尚未確認試算表本身是否已分享給品牌 Gmail。

## 下一步
先確認品牌 Gmail 對「訂單試算表」本身的存取權，不要把 Apps Script 專案的編輯權限與試算表權限混為一談。
請使用原始擁有者帳號開啟試算表的共用設定，確認品牌 Gmail 是否列在具有存取權的使用者中，以及角色是否為編輯者。
在確認前，不進行擁有權轉移、不重新部署，也不要求使用者再次下單。
