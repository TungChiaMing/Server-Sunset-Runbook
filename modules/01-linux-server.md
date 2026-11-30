# 模組 01：Linux Server

**適用**：所有 Linux server，每台必跑。
**目的**：確認這台 server 上是否還有服務、排程、連線或人在使用。

全部是唯讀指令。必須用 root 執行，否則 L2、L5、L7 會漏資料且不會報錯。

適用系統：使用 systemd 的 Linux（RHEL/CentOS 7 以上、Ubuntu 16.04 以上）。

## 執行順序

1. 先跑 L0，通過才繼續。
2. L1 到 L10 全部執行，互不相依，順序不限。
3. 依「判斷規則」分類，依 README 的回報格式輸出。

## 檢查項目

### L0. 前置檢查

```
echo "uid=$(id -u)"; for c in systemctl ps ss last findmnt find awk sed sort; do command -v $c >/dev/null && echo "OK $c" || echo "MISSING $c"; done; ps -p 1 -o comm=
```

確認執行環境。通過條件有三個：`uid=0`、沒有任何 `MISSING`、最後一行是 `systemd`。

- `uid` 不是 0：停止，改用 root 重跑。
- 有 `MISSING`：用到該工具的項目歸「需人工確認」，其餘照常執行。
- 最後一行不是 `systemd`：L1、L2、L5 的 timer 部分不適用，歸「需人工確認」。

### L1. Common service

```
systemctl list-units --type=service --state=running --no-pager --no-legend
```

列出執行中的 systemd 服務。看有沒有業務相關的服務，例如 `postfix`、`sendmail`、`docker`、`nginx`、資料庫。`sshd`、`chronyd`、`rsyslog`、`systemd-*` 這類 OS 內建服務可忽略。正常情況一定有輸出（至少有 `sshd`）；完全沒輸出代表指令失敗，歸「需人工確認」。

### L2. Unmanaged service

```
ps -eww -o pid,ppid,user,etimes,cgroup,args --no-headers | awk '$2!=2 && $1!=2 && $4>300 && $5 !~ /\.service/'
```

列出不屬於任何 systemd 服務的 process，也就是有人用 `nohup`、`screen` 或直接執行啟動的程式。輸出欄位是 PID、PPID、使用者、已執行秒數、cgroup、指令。已排除 kernel thread 和執行不到 5 分鐘的 process。已執行很久的最值得注意。沒有輸出代表沒有這類 process。登入中的 shell（`sshd:`、`bash`）和檢查指令本身可忽略。

### L3. Listening port 的連入連線

```
{ ss -tln | sed '1d;s/^/L /'; ss -tn state established | sed '1d;s/^/E /'; } | awk '$1=="L"{n=split($5,a,":"); L[a[n]]=1; next} {n=split($4,a,":"); if (a[n] in L) {src=$5; sub(/:[0-9]+$/,"",src); s[a[n]" "src]++}} END {for (p in L) {f=0; for (k in s) {split(k,q," "); if (q[1]==p) {print "PORT", p, "FROM", q[2], "x" s[k]; f=1}} if (!f) print "PORT", p, "NO_CONNECTION"}}'
```

列出每個 listening port 目前有誰連進來。有連線的顯示 `PORT 埠號 FROM 來源IP x連線數`，沒有的顯示 `PORT 埠號 NO_CONNECTION`。這是執行當下的快照，低頻流量要搭配 L10。正常情況一定有輸出（至少有 SSH 的 port）；完全沒輸出代表指令失敗。Agent 自己的 SSH 連線也會出現在結果中，可忽略。

### L4. 對外連線

```
{ ss -tln | sed '1d;s/^/L /'; ss -tn state established | sed '1d;s/^/E /'; } | awk '$1=="L"{n=split($5,a,":"); L[a[n]]=1; next} {n=split($4,a,":"); if (!(a[n] in L)) o[$5]++} END {for (k in o) print o[k], k}' | sort -rn
```

列出這台主動連去哪裡，欄位是連線數、目的 IP:port。這台如果是主動方（推資料、呼叫 API、寫入別台資料庫），從 listening port 看不出來。連往 DNS、NTP、監控、log 收集主機的可忽略。沒有輸出代表目前沒有對外連線。

### L5. 排程作業

```
{ for u in $(cut -d: -f1 /etc/passwd); do crontab -l -u "$u" 2>/dev/null | grep -Ev '^\s*(#|$)' | sed "s/^/CRON $u: /"; done; ls /etc/cron.d/ 2>/dev/null | sed 's/^/CRON.D /'; systemctl list-timers --all --no-pager --no-legend 2>/dev/null | sed 's/^/TIMER /'; }
```

列出所有排程。`CRON` 是各使用者的 crontab，`CRON.D` 是系統排程檔，`TIMER` 是 systemd timer。每月跑一次的批次作業平常沒有任何流量，只有這裡看得到。`logrotate`、`sysstat` 這類 OS 內建的可忽略。沒有輸出代表沒有任何排程。

### L6. 登入紀錄

```
last -F -n 30
```

列出最近 30 筆登入，含帳號、來源 IP、時間。近期有非維運人員登入，或有服務帳號從別台主機登入（可能是用 SSH/SCP 來拿資料），代表還在使用。Agent 自己這次的登入也會出現，可忽略。

### L7. 檔案分享

```
{ findmnt -t nfs,nfs4,cifs --noheadings 2>/dev/null | sed 's/^/MOUNT /'; exportfs -v 2>/dev/null | sed 's/^/EXPORT /'; showmount -a --no-headers 2>/dev/null | sed 's/^/CLIENT /'; }
```

列出檔案分享狀況。`MOUNT` 是這台掛載的遠端目錄，`EXPORT` 是這台分享出去的目錄，`CLIENT` 是正在掛載這台的主機。有 `CLIENT` 時下線會讓對方卡住，必須先處理。沒有輸出代表沒有任何檔案分享。

### L8. 容器

```
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}' 2>/dev/null
```

列出執行中的 container，欄位是名稱、映像檔、已執行時間、對外 port。用 podman 的環境把 `docker` 換成 `podman`。沒有輸出代表沒有執行中的 container，或沒有安裝 docker（可從 L1 是否有 `docker` 服務分辨）。

### L9. 近期資料異動

```
find /opt /srv /home /data /var/www -xdev -type f -mtime -7 2>/dev/null | awk -F/ '{c["/"$2"/"$3]++} END {for (i in c) print c[i], i}' | sort -rn | head -20
```

列出最近 7 天有檔案被修改的目錄，欄位是檔案數、目錄。有持續寫入代表有程式或人在產生資料，也提醒下線前要備份。目錄清單依實際環境調整。沒有輸出代表這些目錄最近 7 天沒有寫入，或目錄不存在。這條會掃描整個目錄，檔案很多時可能跑幾分鐘。

### L10. 歷史網路流量

```
for f in /var/log/sa/sa[0-9]* /var/log/sysstat/sa[0-9]*; do [ -f "$f" ] && echo "== $f" && sar -n DEV -f "$f" 2>/dev/null | grep -E 'Average|平均'; done
```

列出過去每一天各網卡的平均流量，補足 L3 只是快照的問題。只能看整台的量，分不出 port。需要有安裝 sysstat。沒有輸出代表沒安裝或沒有紀錄，這時是「沒有資料」，不可當成「沒有流量」。

## 判斷規則

| 發現 | 分類 |
|---|---|
| L1：有業務服務在執行 | 有使用 |
| L2：有長時間執行的非系統 process | 需人工確認 |
| L3：有來自非監控主機的連入連線 | 有使用 |
| L4：有連往業務主機的對外連線 | 有使用 |
| L5：有非 OS 內建的排程 | 需人工確認 |
| L6：近期有非維運人員或服務帳號登入 | 需人工確認 |
| L7：有 `CLIENT` 掛載這台 | 有使用 |
| L8：有執行中的 container | 需人工確認 |
| L9：業務目錄近期有寫入 | 需人工確認 |
| L10：流量明顯高於監控基本量 | 需人工確認 |
| 以上全部沒有 | WaitSunset |

指令失敗或權限不足看不到結果時，該項歸「需人工確認」，不可視為沒有。

## 已知限制

- L3、L4 是快照，只反映執行當時的連線。
- L2 依賴 systemd，非 systemd 的舊系統不適用。
- L9 只查預設的幾個目錄。
- 判斷前要先準備三份排除清單：監控主機 IP、維運人員帳號、OS 內建排程。
- DNS、負載平衡器後端清單、別台寫死的 IP 等，在 server 上查不到，要另外確認。

## 驗證狀態

L3、L4、L5、L9 已用模擬資料測試。其餘是標準工具的常規用法。全部尚未在實際環境驗證。
