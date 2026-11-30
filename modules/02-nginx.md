# 模組 02：Nginx

**適用**：server 上有跑 Nginx（反向代理 HTTP 或 TCP stream）。
**目的**：用 Nginx config 建立入口清單，再用歷史 log 驗證每個入口、每台後端是否有真實流量。
**回答的問題**：Nginx 後面的哪些後端 server 可以下線；這台 Nginx 本身是否還有人在用。

## 前提假設

| 項目 | 假設 |
|---|---|
| Log 路徑 | `/var/log/nginx/` |
| HTTP log | `access.log*`，預設 `combined` 格式（有請求路徑） |
| TCP log | `tcp_stream*.log*`，Nginx 官方範例 stream 格式 |

官方 stream 格式：

```
$remote_addr [$time_local] $protocol $status $bytes_sent $bytes_received $session_time "$upstream_addr" ...
```

格式不符時指令會回報 `STATUS=FORMAT_MISMATCH`，不會輸出錯誤的統計。

全部是唯讀指令。必須用 root 執行。在跑 Nginx 的那台 server 上執行。

## 執行順序

1. 先跑 N0，通過才繼續。
2. 跑 N1，取得入口清單和 log 檔位置。
3. 跑 N2（HTTP）和 N3（TCP）。
4. N4、N5 是輔助指令，需要時才用，使用前要替換 `<...>` 內的值。
5. 依「判斷規則」分類，依 README 的回報格式輸出。

## 指令

### N0. 前置檢查

```
echo "uid=$(id -u)"; for c in nginx zcat awk grep getent; do command -v $c >/dev/null && echo "OK $c" || echo "MISSING $c"; done; nginx -t 2>&1 | tail -1; ls /var/log/nginx/ 2>&1 | head -30
```

確認執行環境。通過條件：`uid=0`、沒有 `MISSING`、`nginx -t` 顯示 `test is successful`、有列出 log 檔。

- `uid` 不是 0：停止，改用 root 重跑。
- `MISSING nginx`：Nginx 不在 PATH 中。用 `ps -eo args | grep '[n]ginx: master'` 找出實際的執行檔路徑，後續指令的 `nginx` 改用完整路徑。
- log 目錄不存在或是空的：以 N1 輸出的 `access_log` 路徑為準。

### N1. 列出入口、後端和 log 位置

```
nginx -T 2>/dev/null | grep -E 'listen|location|proxy_pass|upstream|server |access_log'
```

輸出完整 config（含 include）中的入口清單：HTTP 的 `location`、TCP 的 `listen` port、各自轉給哪台後端，以及 `access_log` 寫到哪個檔案。這是盤點的母體。

- 正常情況一定有輸出。完全沒輸出代表指令失敗（多半是權限不足），整個模組歸「需人工確認」，不可當成沒有入口。
- 檢查 `access_log` 的路徑。如果有不是 `/var/log/nginx/access.log` 或 `/var/log/nginx/tcp_stream*.log` 的檔案，代表部分流量寫在別處，N2、N3 要把指令中的檔案路徑換成那個檔案再各跑一次。
- `access_log off` 的區塊沒有 log 可查，對應的入口歸「需人工確認」。

### N2. HTTP：每個路徑的流量

```
zcat -f $(ls -tr /var/log/nginx/access.log* 2>/dev/null) </dev/null 2>/dev/null | awk -F'"' '{split($3,s," "); if (s[1] !~ /^[0-9][0-9][0-9]$/) {bad++; next} split($1,h," "); if (!first) first=h[4]; split($2,r," "); if (r[2] !~ /^\//) k="(non-path)"; else {split(r[2],p,"/"); k="/"p[2]; sub(/\?.*/,"",k)} c[k]++; t[k]=h[4]} END {if (NR==0) {print "STATUS=NO_LOG"; exit} if (bad > NR*0.01) {print "STATUS=FORMAT_MISMATCH bad=" bad " total=" NR; exit} print "STATUS=OK total=" NR " bad=" bad+0 " from=" first; for (i in c) print c[i], t[i], i}'
```

輸出欄位：`筆數  最後出現時間  第一層路徑`

- 讀取所有輪替檔（`.1`、`.gz`），由舊到新。
- 路徑只取第一層並去掉 query string，例如 `/TDBSVR/query?id=1` 算在 `/TDBSVR`。
- `(non-path)` 是掃描器等異常請求，可忽略。
- Health check 通常打 `/` 或固定檢查路徑，不會混進業務路徑。
- log 很大時可能跑幾分鐘。輸出超過 200 行（通常是對外服務被大量掃描）時，改用 N4 針對 N1 的每個 location 逐一查。

### N3. TCP：每台後端的流量

```
zcat -f $(ls -tr /var/log/nginx/tcp_stream*.log* 2>/dev/null) </dev/null 2>/dev/null | awk '$4 !~ /^(TCP|UDP)$/ || $6 !~ /^[0-9]+$/ || $7 !~ /^[0-9]+$/ || $8 !~ /^[0-9.]+$/ {bad++; next} {if (!first) first=$2; u=$9; gsub(/"/,"",u); n[u]++; if ($7>0) {d[u]++; t[u]=$2}} END {if (NR==0) {print "STATUS=NO_LOG"; exit} if (bad > NR*0.01) {print "STATUS=FORMAT_MISMATCH bad=" bad " total=" NR; exit} print "STATUS=OK total=" NR " bad=" bad+0 " from=" first; for (i in n) print n[i], d[i]+0, i, t[i]}'
```

輸出欄位：`總連線數  有傳資料的連線數  後端IP:port  最後一次有資料的時間`

- 「有傳資料」的定義是 `bytes_received > 0`（client 有送資料進來）。
- 第二欄為 0 代表只有連線後即斷開的 health check。
- 不用 `bytes_sent` 判斷，因為部分後端（MySQL、SSH 等）連上就會主動送歡迎訊息。

### N4. HTTP：單一路徑的來源明細

```
zcat -f $(ls -tr /var/log/nginx/access.log* 2>/dev/null) </dev/null 2>/dev/null | grep ' <PATH>[/? ]' | awk -F'"' '{split($1,h," "); k=h[1]" | "$6; c[k]++; t[k]=h[4]} END {for (i in c) print c[i], t[i], i}' | sort -rn | head -30
```

輸出欄位：`筆數  最後出現時間  來源IP | User-Agent`

有流量時用來找 service owner。把 `<PATH>` 換成要查的路徑，例如 `/TDBSVR`。location 超過一層（例如 `/api/v1`）時，N2 只統計到第一層，也用這條指令單獨查該路徑；沒有輸出代表該路徑無流量。

### N5. hostname 轉 IP

```
getent hosts <HOSTNAME>
```

把 `<HOSTNAME>` 換成 config 中 upstream 的主機名稱。TCP log 記的是後端 IP，config 的 upstream 常是 hostname，用這個對照。要在 Nginx 本機執行，才會跟 Nginx 看到的解析結果一致（含 `/etc/hosts`）。

## STATUS 判讀

N2、N3 的第一行一定是 STATUS：

| STATUS | 意義 | 處理 |
|---|---|---|
| `STATUS=OK total=N bad=M from=時間` | 格式符合，統計可信。`from` 是 log 最早時間，即觀察期間起點 | 依判斷規則分類 |
| `STATUS=FORMAT_MISMATCH` | log 格式不是預期的，未輸出統計 | 需人工確認 |
| `STATUS=NO_LOG` | 沒讀到任何 log（檔名或路徑不對，或檔案是空的） | 需人工確認 |

## 判斷規則

只有 `STATUS=OK` 才能判斷有無流量。

| 情況 | 分類 |
|---|---|
| 目標 server 不在N1 的清單中 | WaitSunset |
| HTTP：N1 有該 location，N2 沒出現該路徑 | WaitSunset |
| TCP：N3 該後端第二欄為 0 | WaitSunset |
| 有真實流量 | 有流量，用N4 找 owner |
| STATUS 不是 OK | 需人工確認 |
| `from=` 距今不足 7 天（觀察期間太短） | 需人工確認 |
| N1 沒有輸出 | 需人工確認 |
| 入口的 `access_log` 是 `off` | 需人工確認 |
| `location /`（接收所有未匹配路徑） | 需人工確認 |
| upstream 中標記為 `backup` 的後端 | 需人工確認 |
| 一個 location 後面有多台後端 | 需人工確認 |
| location 是 regex 寫法 | 需人工確認 |

不確定的情況一律歸「需人工確認」，不可歸 WaitSunset。

## 已知限制

- **觀察期間等於 log 保留天數**：以 `from=` 為準。保留太短會漏掉月結、季結這類低頻作業。
- **TCP 無法從 log 得知進入的 listen port**：官方格式沒有 `$server_port`，只能由後端 IP 對回 config。
- **DNS 改過但 Nginx 未 reload**：log 中是舊 IP，與現在解析結果對不上。
- **後端是 VIP 或另一層 LB**：只能證明 VIP 有無流量，要到下一層繼續追。
- **Health check 會送資料的 TCP 探測**（TLS handshake、固定探測字串）：`bytes_received` 不為 0，會被算成有流量。方向是保守的，不會誤判成可下線。

## 驗證狀態

N2、N3 已用模擬的 combined 與官方 stream 格式 log 測試，正常、格式不符、找不到檔案三種情況皆正確回報。尚未在實際環境驗證。

建議先用已知「約 2 小時才有一次流量」的 server 驗證，確認低頻流量有被抓到，再批次執行。
