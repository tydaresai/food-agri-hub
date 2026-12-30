# 教學資源共享平台（初期版）

## 設定步驟
1. Firebase 主控台建立專案，新增「網頁應用程式」，把設定貼入 `firebase-config.js`。
2. Authentication → 登入方式 → 啟用 Google。
3. 建立 Firestore 資料庫（正式版模式），在「規則」貼上 `firestore.rules` 並發布。
4. GitHub 建立儲存庫，上傳本資料夾所有檔案；Settings → Pages → 選 main 分支。
5. Firebase Authentication → 設定 → 授權網域，加入 `你的帳號.github.io`。
6. 開通管理者：先登入網站一次，到 Authentication 複製自己的 UID；在 Firestore 建立 `roles/{UID}`，欄位 `role`（字串）= `admin`。
7. 重新整理網站 →「上傳與維護」→ 匯入初始場域名單。

## 身分（roles 集合，只能在主控台設定）
- `admin`：管理全部資料
- `venue`：另加欄位 `venue`（數字，即場域文件 ID），只能維護自己的場域
- `member`：可看合作限定教材

## 在主控台新增
- `events`：`t`（標題）、`info`（說明）
- `lecturers`：`name`、`topic`、`v`（數字，場域 ID）

## 注意
- 合作限定教材在雲端硬碟請設為「限制」，並加入可閱覽者的 Google 帳號；「知道連結即可看」的檔案，連結外流後任何人都能開啟。
- 場域聯絡方式是公開資料，須經本人同意再填。
- 場域名稱由需求文件圖片辨讀，匯入前請校對 `index.html`。
- 尚未包含：預約審核與通知、資料編輯刪除介面、角色管理介面。
