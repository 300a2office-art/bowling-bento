# 保齡球比賽工作人員便當登記

- 前台 `index.html`：工作人員選套餐登記（同名重複登記自動更新）
- 後台 `admin.html`：餐飲組看訂購數量統計、明細、複製訂餐清單、下載 CSV（管理密碼首次進入時設定，存在試算表「設定」分頁）
- 資料庫試算表「保齡球比賽工作人員便當登記」https://docs.google.com/spreadsheets/d/1tOgV_DuvqJiyT-Fi2l462ZYGAXHOnOi-oMDg4B60mDI/edit
- 後端 Apps Script（綁定試算表）原始碼在 `apps-script/`，部署為網頁應用程式後把網址填入 `config.js` 的 `API_URL`
