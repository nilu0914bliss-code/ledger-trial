# 店舖記帳 — 試用公版

這是「試用版公版」，與三代傳正式版（shop-ledger-6a50b）完全分開。

- Firebase 專案：punch-c1d38（試用共用場，Spark 免費方案）
- 資料隔離：Firestore 規則 users/{uid}，試用者各自註冊、互相看不到資料
- 部署：GitHub Pages（建議開一個新 repo，例如 ledger-trial，與 shop-ledger 分開）

## 部署步驟
1. 開一個新的 GitHub repo（例如 ledger-trial）
2. Add file → Upload files → 把本資料夾「整包」拖進去（index.html + vendor/ + icons/ + manifest.json）
3. Settings → Pages → 來源選 main 分支 → 儲存
4. 等 1-2 分鐘，網址會是 https://你的帳號.github.io/ledger-trial/

## 注意
- vendor/ 不能刪、不能改（防白屏命根）
- 試用者一註冊就會被帶著建自己的店，互不干擾
- 7 天到期：人少時先手動管理（到期把該帳號在 Authentication 停用即可）
