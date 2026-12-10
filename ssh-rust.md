prompt 前先準備

1. 讓 AI 直接讀整個 repo，不要只用文字描述。
2. 抓幾筆 NTD.exe 真實的 request 和 response 存成檔案，當作比對的標準答案。
3. 分階段做，每階段結束先停下來讓你檢查。

任務：把這個 repo 的 SSH Remote Control API 從 Python (FastAPI + paramiko)
重構成 Rust。client (NTD.exe) 不會修改，API 行為必須完全相容。

【階段 0：只讀不寫】
讀完現有程式後，產出 API_CONTRACT.md，內容包含：
- 所有 route、method、request/response 的 JSON 結構
  （欄位名稱大小寫、型別、null 與缺欄位的差異、結果的排序）
- 各種狀況的 HTTP status code 和錯誤格式（包含 FastAPI 的 422 格式）
- SSH 的認證方式、host key 處理、每個 action 實際下的指令、輸出怎麼解析
- 你發現的 bug 或可疑行為：只列出來，不要自行修正，等我決定
寫完後停下來等我確認。

【階段 1：相容性測試】
用 samples/ 裡的真實 request/response 建立 contract test，
同一組測試要能對 Python 版和 Rust 版各跑一次。

【階段 2：Rust 實作】
技術：tokio + axum + russh。動手前先查這些 crate 目前版本的文件，
不要憑記憶寫 API。
硬性要求：
1. 一台主機只建立一條 SSH 連線，所有 action 都在這條連線上開 channel。
   同一條連線同時開的 channel 不超過 8 個（sshd MaxSessions 預設 10）。
2. 全域 semaphore 限制整個 process 同時進行的 SSH 連線數，
   上限由環境變數設定。並發數絕不能由 client 傳入的值決定。
3. 每一層都有 timeout：TCP connect、SSH 握手、認證、單一指令、
   單一主機總時間、整個 request 總時間。全部可設定。
4. 單一主機失敗只影響該主機的結果，回傳格式與 Python 版相同。
   不可 panic，不可用 unwrap 處理外部輸入或網路錯誤。
5. /healthy 在滿載時仍要在 100ms 內回應。
6. 收到 SIGTERM 時停止接新 request，等進行中的做完再結束。
7. 結構化 log，每個 request 有 id，記錄主機數、耗時、失敗數。
   不可把密碼或金鑰寫進 log。

【階段 3：驗證】
- contract test 全部通過。
- 建立壓測環境：用容器起多個 sshd 當模擬主機，
  測 1000 台乘 50 個 action，以及 20 個 request 同時進來的情況。
- 回報：總耗時、p50/p99、記憶體峰值、壓測期間 /healthy 的延遲，
  並與 Python 版的數字對照。

工作方式：每個階段結束列出產出物並停下來等我確認。
規格不清楚的地方先問，不要自己假設。

