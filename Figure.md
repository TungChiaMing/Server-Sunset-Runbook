## 圖一：人工盤點的五大難處
副標：AI-assisted Nginx Server Sunset

1. Log 不集中、不完整
   - 九成 VM Nginx 未接 ELK，需跨廠逐台查
   - 部分 location 未記 Log
2. 流量需逐筆對出 Service 與 Sponsor
   - 逐筆看流量打到哪個 Service
   - 再對出該 Service 的 Sponsor 是誰
3. Nginx 無使用 ≠ 整台能關
   - 有其他服務共住（如 mail relay）
4. 盤點耗工
   - 各台設定不一，無通用腳本
   - 服務使用狀況會變，需重複盤點
5. 需請人確認、要留依據
   - 人工盤點耗時，無法彙整後一次請人確認
   - 每台需留下盤點依據

## 圖二：Sunset Orchestration Runbook
副標：盤點流量

輸入：Fab、VM Model
1. DB MCP 查詢 Server
2. Server Group 取樣
3. 呼叫 Nginx Traffic Analysis Runbook
   - 多個 sub-agent 並行：讀取 Log → 取得 Config → 網路封包檢查 → 流量整理
4. main-agent 整合
   - Config + 流量資訊整理
   - 查詢 Backend Server 對應 Sponsor
5. 產出：流量分析報表、建議 Sunset 清單
6. 人工照表找 Sponsor 確認

## 圖三：Nginx VM Shutdown Check Runbook
副標：關機前逐台檢查

輸入：Fab、Servers（VM Name List）
1. DB MCP 查詢 VM 名稱 → IP
2. 檢查標準服務（Docker、DB、Mail、Web 等）是否全部停用
3. 檢查無管理 Process（Unmanaged Process）
4. 檢查網路連線狀態（全 Port 無任何連線）

通過 → 下一關；未通過 → 待檢查
三關全過 → 可關機清單 → 由人確認後執行關機
註：任一關未通過即停止，轉人工檢查

## 圖四：AI 導入前後：Nginx Sunset 效率比較

導入前（1–9 月，共 9 個月）
- 總計下架：166 台
- 平均每月：18 台

導入後（10–11 月，共 2 個月）
- 總計下架：203 台
- 平均每月：102 台

結論：月均下架量 18 台 → 102 台，約 5 倍
註：203 台皆為導入後才開始盤點
圖表：1–11 月每月下架台數（單一長條圖，同一刻度）