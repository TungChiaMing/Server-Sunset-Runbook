請在現有的 TypeScript Dashboard 專案新增「Nginx Config 控制」頁面。
動手前先讀過專案，沿用現有的框架、路由、UI 元件、權限機制與資料表存取方式，
並找出現有的 Nginx Group 與主機對應 table，直接使用它。

Nginx 是開源版，設定都在 /etc/nginx。不在 Nginx 主機上安裝任何程式，
所有操作由 Dashboard 後端透過 SSH 執行。

## 架構原則
- 瀏覽器不可直接連 Nginx 主機，一律經由 Dashboard 後端
- 後端用 SSH 金鑰登入（例如 ssh2 套件），帳號有免密碼 sudo；
  金鑰路徑與帳號放後端設定或環境變數，不可出現在前端或 log
- 所有後端 API 都要通過現有的權限檢查
- 不可把使用者輸入直接拼進 shell 指令。檔案路徑必須是後端先前列出的
  /etc/nginx 底下檔案；upstream 名稱只允許 [A-Za-z0-9_.-]；
  server 位址只允許 host:port 格式；放進 sed 表示式前要跳脫正規表示式字元
- SSH 連線逾時 10 秒，單一指令逾時 60 秒
- 同一台主機同時間只允許一個修改作業（後端加鎖）

## 功能 1：Group 總覽
- 選擇 Group 後列出該群所有主機
- 每台顯示：SSH 是否連得上、/etc/nginx 全部檔案的總 sha256、
  是否與同群其他台一致；不一致時明顯標示

## 功能 2：Upstream server 註解／取消註解
- 後端透過 SSH 讀取設定檔（含 include 到的檔案，http 與 stream 都要），
  解析出每個 upstream 的 server 清單與狀態
  （已註解 = upstream block 內符合 ^\s*#\s*server\s+ 的行）
- 以矩陣呈現：列是 upstream 與 server，欄是主機，格子顯示啟用或已註解
- 使用者勾選主機（1 到 n 台）、選 server、選動作
- 若註解後該 upstream 沒有任何啟用中的 server，直接拒絕
- 「預覽」：對每台執行下方「預覽指令」，顯示 diff，不改檔
- 「執行」需二次確認，然後依序逐台執行下方「執行流程」，不可平行；
  任一台失敗立即停止，後面的主機不執行，並顯示停在哪一台

預覽指令：
  sudo nginx -t
  sudo sed "$EXPR" "$F" | sudo diff -u "$F" - || true

執行流程（每台主機，以一段 script 透過 SSH 執行）：
  set -euo pipefail
  sudo nginx -t                                  # 現況不過就中止
  BK=/tmp/nginx-bk/$(date +%Y%m%d-%H%M%S)
  sudo mkdir -p "$BK"
  sudo cp -r /etc/nginx "$BK/"
  sudo chmod -R 777 "$BK"
  MODE=$(sudo stat -c '%a' "$F")
  OWNER=$(sudo stat -c '%U:%G' "$F")
  sudo sed -i --follow-symlinks "$EXPR" "$F"
  if ! sudo nginx -t; then
    sudo cp "$BK/nginx/${F#/etc/nginx/}" "$F"
    sudo chmod "$MODE" "$F"; sudo chown "$OWNER" "$F"
    exit 1
  fi
  diff -ru "$BK/nginx" /etc/nginx || true
  # 後端檢查 diff：只能有本次指定的那一行、且只差在行首註解符號；
  # 有預期外的差異就用上面同樣方式還原並中止，不 reload
  sudo nginx -s reload

EXPR 範例（註解 upstream backend_a 裡的 10.0.0.1:8080）：
  /^\s*upstream backend_a\s*{/,/^\s*}/ s|^\(\s*\)\(server 10\.0\.0\.1:8080\b.*\)|\1# \2|
取消註解：
  /^\s*upstream backend_a\s*{/,/^\s*}/ s|^\(\s*\)#\s*\(server 10\.0\.0\.1:8080\b.*\)|\1\2|

每台回傳並顯示：各步驟結果、diff、nginx -t 輸出、備份路徑。

## 功能 3：檔案瀏覽與線上編輯
- 選一台主機，左側顯示 /etc/nginx 檔案樹，右側顯示檔案內容，nginx 語法上色
- 預設唯讀；按「編輯」才進入編輯模式，並記下開啟當下的檔案 sha256
- 私鑰類檔案（*.key、內容含 PRIVATE KEY）不可開啟、不可覆寫
- 編輯器提供「選取多行後一鍵加上或移除行首 #」
- 「預覽」：顯示原內容與編輯後內容的 diff
- 「存檔」需二次確認，且一次只作用在目前這一台主機，
  不提供套用到多台的功能
- 存檔流程：
  1. 重新取得主機上該檔的 sha256，與開啟時不同就中止並提示檔案已被改動
  2. sudo nginx -t，現況不過就中止
  3. 與功能 2 相同方式備份到 /tmp/nginx-bk/<時間戳>/ 並 chmod -R 777
  4. 記下原檔的權限與 owner，把新內容上傳到 /tmp 的暫存檔，
     再用 sudo cp 覆寫目標檔，並把權限與 owner 設回原值
  5. sudo nginx -t；失敗就從備份還原該檔（含權限與 owner）並回報錯誤
  6. 回傳備份與現況的 diff
  7. sudo nginx -s reload
- 跨主機比對：開啟檔案時可選同群另一台主機，顯示兩台同一個檔的 diff
  （只比對，不寫入）

## 稽核紀錄
新增一張 table，每次修改記錄：操作者、時間、Group、主機、操作類型
（server 切換或檔案編輯）、檔案路徑、完整 diff、nginx -t 輸出、
結果、備份路徑。頁面上可查詢歷史紀錄。

## 交付物
1. 前端頁面與後端 API 程式碼
2. 稽核紀錄 table 的 migration
3. 測試環境：一個含 nginx 與 sshd 的 Docker 容器加範例設定
   （多個 upstream 含相同 IP、include 檔、stream context、已註解的行、
   symlink 的設定檔），用來在沒有真實主機時開發與測試
4. 後端測試：輸入驗證擋掉非法字元、nginx -t 失敗會還原、
   diff 出現預期外變更會還原且不 reload、sha256 不符拒絕存檔、
   多台執行失敗即停、主機鎖、權限檢查
5. 簡短說明文件：設定項目、SSH 帳號需要的 sudo 權限、操作流程
