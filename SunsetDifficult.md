## 1. Log 不集中、不完整

- 九成 VM Nginx 未接 ELK，需跨廠逐台查
- 部分 location 未記 Log

## 2. 流量需逐筆對出 Service 與 Sponsor

- 逐筆看流量打到哪個 Service
- 再對出該 Service 的 Sponsor 是誰

## 3. Nginx 無使用 ≠ 整台能關

- 有其他服務共住（如 mail relay）

## 4. 盤點耗工

- 各台設定不一，無通用腳本
- 服務使用狀況會變，需重複盤點

## 5. 需請人確認、要留依據

- 人工盤點耗時，無法彙整後一次請人確認
- 每台需留下盤點依據