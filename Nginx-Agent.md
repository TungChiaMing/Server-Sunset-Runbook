請用 Go（只用標準庫，除非必要）寫一個跑在 Nginx 開源版主機上的 agent，
提供 HTTP API 給內部 Dashboard 後端呼叫。先不做 TLS。

## 設定（設定檔或環境變數）
- listen 位址與 port
- nginx 根目錄（預設 /etc/nginx）
- nginx 執行檔路徑
- 備份目錄（預設為執行 agent 的使用者的 home 目錄下的 nginx-bk，
  用 os.UserHomeDir() 取得，不要寫死路徑；啟動時把實際路徑印在 log）
- 備份保留份數（預設 20）
- 允許的來源 IP 清單
- Bearer token

## 執行身份
agent 需要寫入 nginx 根目錄並執行 nginx -t 與 nginx -s reload。
請在 README 說明兩種部署方式並各附 systemd unit：
(a) 以 root 執行，備份目錄用設定檔明確指定
(b) 以一般帳號執行，搭配 sudoers 只開放 nginx -t 與 nginx -s reload，
    並說明 nginx 根目錄需要的檔案權限

## 安全限制
- 只接受白名單 IP，且 Authorization: Bearer <token> 正確才處理
- 不提供任意指令執行；呼叫 nginx 一律用固定參數的 exec，不經 shell
- 所有檔案路徑先解析 symlink，再確認仍在 nginx 根目錄內
- 私鑰類檔案（*.key、內容含 PRIVATE KEY 的檔案）只回檔名，不回內容
- 同一時間只允許一個修改作業（mutex），其餘回 409

## API
GET /healthz
  回 hostname、agent 版本、nginx -v、整個 nginx 根目錄的總 sha256

GET /files
  回檔案樹：相對路徑、大小、mtime、sha256

GET /files/content?path=<相對路徑>
  回檔案內容（唯讀，單檔上限 2MB）

GET /upstreams
  解析 nginx.conf 及所有 include 到的檔案（http 與 stream 兩種 context 都要），
  回每個 upstream：所在檔案、名稱、servers[]
  每個 server：行號、位址（host:port）、原始行內容、enabled（true/false）
  「被註解掉的 server」定義：upstream block 內符合 ^\s*#\s*server\s+ 的行

POST /upstreams/toggle
  body: { "changes": [ { "file", "upstream", "server",
                         "action": "disable"|"enable" } ],
          "dry_run": bool }
  disable = 在該 server 行前加 "# "；enable = 移除行首註解符號
  server 以位址完整比對（10.0.0.1:80 不可誤中 10.0.0.10:80）
  只修改指定 upstream block 行範圍內的行
  若 disable 後該 upstream 沒有任何啟用中的 server，直接拒絕
  目標行已經是要求的狀態時，視為成功且不修改（idempotent）

## toggle 執行流程（dry_run=false）
1. 把整個 nginx 根目錄備份到 <備份目錄>/<時間戳>/
2. 修改檔案（寫暫存檔再 rename，保留原本的 owner 與權限）
3. 執行 nginx -t；失敗則從備份還原，回傳錯誤輸出
4. 比對備份版與修改後版本產生 unified diff，並檢查差異只包含
   本次指定的行、且每行只差在行首註解符號；有預期外的差異就還原並中止
5. 執行 nginx -s reload；失敗則還原後再 reload 一次
6. 回傳：每一步的結果、diff、nginx -t 輸出、備份路徑、新的總 sha256
dry_run=true 時只做記憶體內修改，回傳 diff，不碰任何檔案。

## 其他
- 所有修改操作寫結構化 log（時間、來源 IP、changes、結果）
- 超過保留份數的舊備份自動清除
- 錯誤回應統一格式 { "error": { "code", "message", "detail" } }

## 交付物
1. 原始碼與 go.mod
2. 單元測試：用假的 nginx 設定目錄測解析與 toggle，至少涵蓋
   多個 upstream 含相同 IP、include 檔、stream context、已註解的行、
   最後一台 server 被拒絕、路徑穿越被拒絕、重複操作不改檔
3. 兩種部署方式的 systemd unit 檔
4. README：編譯、安裝、設定、每支 API 的 curl 範例
