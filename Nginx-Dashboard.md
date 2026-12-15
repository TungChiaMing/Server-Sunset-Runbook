請在現有的 TypeScript Dashboard 專案新增「Nginx Config 控制」頁面。
動手前先讀過專案，沿用現有的框架、路由、UI 元件、權限機制與資料表存取方式，
並找出現有的 Nginx Group 與主機對應 table，直接使用它。

## 架構原則
- 瀏覽器不可直接呼叫 agent；一律經由 Dashboard 後端轉發
- agent 的 port 與 Bearer token 放後端設定或環境變數，不可出現在前端
- 所有後端 API 都要通過現有的權限檢查
- 呼叫 agent 要有 timeout（讀取 10 秒、修改 60 秒）

## Agent API（每台 Nginx 主機上，HTTP，帶 Authorization: Bearer）
GET  /healthz              → hostname、版本、nginx 設定總 sha256
GET  /files                → 檔案樹（路徑、大小、mtime、sha256）
GET  /files/content?path=  → 檔案內容（私鑰類不回內容）
GET  /upstreams            → upstream 清單，含每個 server 的位址、行號、enabled
POST /upstreams/toggle     → body { changes: [{file, upstream, server,
                              action: "disable"|"enable"}], dry_run }
                              回傳各步驟結果、diff、nginx -t 輸出、備份路徑、新 sha256
錯誤格式：{ error: { code, message, detail } }；有其他修改進行中會回 409

## 功能 1：Group 總覽
- 選擇 Group 後列出該群所有主機
- 每台顯示：agent 是否連得上、設定總 sha256、是否與同群其他台一致
- 不一致時明顯標示

## 功能 2：Upstream Server 啟用／停用
- 以矩陣呈現：列是 upstream 與 server，欄是主機，格子顯示啟用或已註解
- 使用者勾選要操作的主機（1 到 n 台）、選 server、選動作
- 「預覽」：對每台選到的主機送 dry_run=true，顯示各台 diff
- 「套用」需二次確認，然後依序逐台執行，不可平行
- 任一台失敗立即停止，後面的主機不執行，並清楚顯示停在哪一台
- 每台顯示即時進度與結果：diff、nginx -t 輸出、備份路徑
- 同一個 Group 同時間只允許一個套用作業（後端加鎖）

## 功能 3：唯讀檔案瀏覽
- 選一台主機，左側顯示 /etc/nginx 檔案樹，右側顯示檔案內容
- 純唯讀，不提供任何編輯、上傳、刪除
- nginx 語法上色；私鑰類檔案顯示「不提供內容」

## 稽核紀錄
新增一張 table，每次套用記錄：操作者、時間、Group、主機、changes、
每台結果、diff、備份路徑。頁面上可查詢歷史紀錄。

## 交付物
1. 前端頁面與後端 API 程式碼
2. 稽核紀錄 table 的 migration
3. 一個 mock agent（可本機啟動、回假資料），用來在沒有真實 Nginx 時開發與測試
4. 後端測試：依序執行、失敗即停、Group 鎖、權限檢查
5. 簡短說明文件：設定項目、如何新增主機、操作流程
