# LocalPOS 專案開發與測試計劃書

| 項目 | 內容 |
| --- | --- |
| 專案名稱 | 給力時代 LocalPOS（離線優先 POS 系統） |
| 依據文件 | 給力時代 POS 改造軟體需求規格說明書 V2.1（及其補全章節） |
| 技術棧 | ASP.NET Core 10 + ABP Framework、Vue 3 + Element Plus、gRPC、PostgreSQL、Kubernetes |
| 版本 | V1.0（評審用草稿） |
| 日期 | 2026-12-05 |

---

## 1. 專案目標與範圍

### 1.1 目標

依 V2.1 規格書建構一套**離線優先（Offline-First）的 POS 系統**：正常營業時與中台即時同步；斷網時門市仍可本機點餐、結帳、列印與客顯輪播，恢復連線後批次補傳且不重複入帳（對應規格 D-10、2.15 API-L、2.10 J-07）。

### 1.2 範圍界定

| 層次 | 內容 | 備註 |
| --- | --- | --- |
| 本期範圍（P0） | 開班/關班、訂單中心四分四分頁、點餐結帳、可售量（沽清）、規格群組、促銷/紅利/招待/改價、電子發票、列印、雙螢幕客顯、離線同步（Local POS 核心）、KDS 介面、門市自送外送、權限與操作日誌、資料遷移 | 規格書 2.1～2.13、2.15，補全章節 P0 項 |
| 下一迭代（P1） | 平台/月結對帳、應收款與訂金儲值、實物庫存庫存邊界、經營報表穿透、KDS/自送例外處理、設備運維 | 規格書補全章節 P1 項 |
| 選配（P2） | 桌位訂位、拆併單、儲值卡、禮品卡、加盟結算 | 不納入本期驗收 |

### 1.3 端別

1. **POS 前端**（Vue 3 + Element Plus）：門市平板使用，含離線本機資料庫；對應規格中「雲 POS／安卓 App」的 Web 端實作。
2. **中台後端**（ABP 模組群）：K8S 部署，gRPC 對內、HTTP/gRPC-Gateway 對外；對應規格中的「中台」角色，為唯一資料來源與轉送中心。
3. **事件通道**：POS ↔ 中台即時事件（gRPC Server Streaming 取代 WebSocket，對應 2.15.3 E-01～E-08）。

---

## 2. 技術架構

### 2.1 總覽

```
門市平板 (POS Web App, Vue3)
   │ gRPC / HTTPS（離線時寫本機 SQLite）
   ▼
K8S Ingress ──► Pos Gateway (ABP, gRPC-Gateway)
   │
   ├── Order Service        訂單、結帳、售後
   ├── Catalog Service      商品、規格群組、套餐、價格
   ├── Inventory Service    可售量、預扣、套餐連動扣減
   ├── Payment Service      收款、LINE Pay、平台回寫、對帳
   ├── Invoice Service      電子發票（汎宇）、字軌、折讓
   ├── Shift Service        開關班、現金收支、關班快照
   ├── Promotion Service    促銷、紅利、優惠券（CRM 介接）
   ├── Event Service        POS 事件推送（E-01～E-08）與補收
   ├── Sync Service         心跳、主檔增量、離線補傳（API-L）
   ├── Kds Connector        對 KDS 的送單/取消/狀態轉送
   ├── Delivery Service     門市自送外送追蹤（API-D）
   └── Admin / Report       總部功能、權限、日誌、報表
        │
        ▼
PostgreSQL（每服務獨立 Schema）+ Redis（事件 seq、快取）
```

### 2.2 關鍵設計原則

| 原則 | 說明 | 對應規格 |
| --- | --- | --- |
| 中台唯一資料來源 | POS 不直連 KDS／外送服務；一律經中台轉送 | KD-54、KQ-10 |
| 冪等優先 | 所有 POST 帶 Idempotency-Key：訂單用 `erp_order_no`、離線單用 `device_id+local_seq` | 2.15.2 |
| 狀態分離 | 訂單不得以單一 status 表示接單/製作/收款/履約/發票；採補全章節五欄位模型 | 補全「訂單狀態機」 |
| 快照不可變 | 關班快照、成交快照（價格/套餐/促銷版本）寫入後不可修改 | J-10、補全「主檔版本」 |
| 計算集中中台 | 金額取整、可售量扣減、關班公式放中台 API，雲 POS 與 App 一致 | 2.14.6 |
| 計算順序統一 | 原價+規格加價 → 品項促銷/會員價 → 品項改價 → 整單促銷 → 優惠券 → 整單改價 → 四捨五入取整+尾差分攤 → 稅額 | 補全「金額促銷稅額」 |

### 2.3 技術選型

| 層 | 選型 | 備註 |
| --- | --- | --- |
| 後端 | ASP.NET Core 10、ABP Framework（DDD 模組）、gRPC（protobuf）、EF Core + PostgreSQL | 每模組一個 ABP Module；服務間 gRPC |
| 前端 | Vue 3、Element Plus、Pinia、Vite | POS 端另含客顯子視窗（第二螢幕） |
| 離線本機 | SQLite（POS 端本機庫）、`device_id+local_seq` 序號、加密保存 | 對應 API-L、補全「離線同步」 |
| 事件 | gRPC Server Streaming（/pos/v1/events），斷線以 `since_seq` 補收；Redis Stream 保存 seq | 取代 WebSocket，語意同 2.15.3 |
| 訊息 | 服務間非同步事件走 RabbitMQ（或 K8S 上輕量 broker） | KDS 狀態、平台回寫 |
| 部署 | K8S：每服務獨立 Deployment、HPA；PostgreSQL 以 StatefulSet/雲端託管 | 可用性目標 99.9% |
| 觀測 | OpenTelemetry + trace_id 貫穿（API/事件/支付/發票/列印/補傳） | 補全「非功能需求 6」 |

### 2.4 構建與發布環境（已定）

| 項目 | 值 |
| --- | --- |
| 鏡像構建環境 | **training-zeng**（容器鏡像在此環境構建） |
| 測試環境 | **華為雲 CCE**，測試 namespace：**training-build** |
| 鏡像倉庫 | 華為雲 SWR（`swr.<region>.myhuaweicloud.com/<org>/…`，組織與區域待確認）；鏡像在 training-zeng 構建後推送至此，CCE 由此拉取 |
| 對外入口 | **test-zeng.hkitcloud.net**（測試環境 Ingress host，所有對外 API 與 POS 前端經此入口） |

> 後續 CI/CD 管線、K8S manifests（Ingress/Service/Deployment）與 gRPC-Gateway 的對外路由都以此入口為準；正式環境域名另定。
>
> 測試容器資產已備於 `deploy/`：`docker/`（Dockerfile.api、Dockerfile.web、nginx.conf）與 `k8s/`（namespace、ConfigMap/Secret 範本、PostgreSQL StatefulSet、Redis、API/Web Deployment、Ingress），目標 namespace 皆為 training-build。已驗證 CCE 可直接拉取 mcr.microsoft.com 與 docker.io 基礎鏡像（dotnet sdk 10.0、node、postgres、redis、rabbitmq 均可在叢集啟動）。
>
> 權限注意：目前 kubeconfig 的 ServiceAccount（`training-zeng:zeng`）在 training-build 只有讀取權，沒有建立 Deployment 權限（建立權僅在 training-zeng）。部署測試資源前需由管理者補授 training-build 的 RBAC，或改用對應 kubeconfig。
>
> 驗證部署狀態（2026-12-05）：已於 **training-zeng** 完成鏈路驗證部署（postgres/redis/web 三 Pod Running，web 為 nginx-unprivileged 佔位頁）；Ingress 採 `ingressClassName: nginx`（此叢集為 nginx ingress controller，非 ELB ingress），域名 test-zeng.hkitcloud.net HTTP/HTTPS 皆已通。training-zeng 與 training-build 皆強制 PodSecurity restricted，所有 manifests 已加 `runAsNonRoot`、降權與 seccompProfile；web 前端正式鏡像改用 nginx-unprivileged（8080）。

---

## 3. 功能模塊清單（補全後）

> 「來源」對應規格書章節；優先級 P0 本期、P1 次迭代、P2 選配。

| # | 模塊 | 主要功能 | 來源 | 優先級 |
| --- | --- | --- | --- | --- |
| M01 | 開班與班次 | 開班彈窗（找零金必填）、總部公告已讀、一天一班 | 2.1 | P0 |
| M02 | 訂單中心 | 四分頁（新訂單/今日/預購/已結帳）、進單分流、自動接單列印、預購轉今日、一鍵完成（受收款限制）、非當日結帳確認、新品預購不顯示、關班後收線上預購（即時/預購雙狀態+預扣） | 2.2、2.2.10 | P0 |
| M03 | 可售量（沽清） | 設定量/線上/線下三數、售完時間（不限/當天/每天）、今日售完/永久售完快捷、長按調整視窗、中台管控設定、預扣（sellable_hold）、結束營業重置 | 2.3 | P0 |
| M04 | 套餐連動扣減 | 便當賣出換算扣主餐可售量、置灰規則、回補、角標「餘 N」 | 2.3.8 | P0 |
| M05 | 規格群組與加購 | 預設選項、required_online/required_pos、channels、僅限加購 | 2.4 | P0 |
| M06 | 點餐與結帳 | 結帳彈窗、稍後結帳、招待、改價（授權+上限）、紅利兌換券、促銷生效條件、收款方式開票設定、折扣四捨五入取整 | 2.5 | P0 |
| M07 | 電子發票 | 汎宇串接、證明聯/明細/明細聯、補印、作廢/折讓自動判斷、字軌下載與用量統計 | 2.6 | P0 |
| M08 | 列印 | 列印規則矩陣、顧客聯（合併/紅利/外送框）、貼紙（份序）、重印與補印權限、列印佇列（print_job） | 2.7 | P0 |
| M09 | 雙螢幕客顯 | 1 秒同步、廣告輪播與素材快取、會員姓名參數、結帳完成畫面 | 2.8 | P0 |
| M10 | 外送平台訂單 | UE/foodpanda 進單去重、串接收款、貨到付款待回寫、售完停售同步 | 2.9.1 | P0 |
| M11 | KDS 介面 | 送單/取消/狀態回寫（API-K）、製作狀態欄、重送 KDS | 2.9.2、2.15.4 | P0 |
| M12 | 門市自送外送 | 建立自送單、派單（定位同意檢查）、狀態與警示、追蹤連結、顧客聯 QR | 2.9.3、2.15.5 | P0 |
| M13 | 關班精靈 | 五步流程、面額清點、收支確認、差異原因、關班條/清帳條、同步完成才關班 | 2.10 | P0 |
| M14 | 班次結帳紀錄 | 關班快照展示與重印 | 2.11 | P0 |
| M15 | 關班後補入帳 | 授權開班、不可回填已關帳日 | 2.12 | P0 |
| M16 | 總部功能 | 全品牌業績/品項排行、營業時間批次調整+H5 顯示、公告、共用收支項目、裝置綁定轉移、操作日誌、權限項目 | 2.13 | P0 |
| M17 | 離線同步（Local POS 核心） | 心跳（L-1）、主檔增量（L-2）、離線單補傳（L-3）、發票預配（L-4）、離線關班快照（L-5）、備份匯入（L-6）、同步中心、離線自動暫停線上接單（E-06） | 2.5.11、2.15.6 | P0 |
| M18 | POS 事件通道 | gRPC streaming 推送 E-01～E-08、seq 補收、冪等處理 | 2.15.3 | P0 |
| M19 | 售後與退換貨 | 取消/全退/部分退/換貨、原路退款、發票連動、可退餘額防重 | 補全 P0 | P0 |
| M20 | 支付異常與對帳 | 支付狀態機、冪等回調、逾時查詢、平台/月結對帳、差異結案 | 補全 P0 | P1（差異處理 P0） |
| M21 | 會員/券/促銷沖正 | 積分重算、券狀態機、門檻重算 | 補全 P0 | P0 |
| M22 | 主檔版本與遷移 | 商品/價格/套餐版本、成交快照、遷移演練與切換 | 補全 P0 | P0 |
| M23 | 權限資安個資 | 角色預設+帳號例外、單次授權、遮罩、加密、保留期限 | 補全 P0 | P0 |
| M24 | 報表穿透 | 收款/退款/折扣/發票/差異報表，明細穿透 | 補全 P1 | P1 |
| M25 | 設備運維 | 設備註冊、故障告警、參數與字典管理、服務監控 | 補全 P1 | P1 |

---

## 4. 資料模型（重點表）

| 表 | 關鍵欄位 | 來源 |
| --- | --- | --- |
| order | accept_status、kds_status、payment_status、fulfillment_status、invoice_status、pickup_no/from/to、business_date 與 order_date 分離、device_id+local_seq、offline_flag、version | 2.16 + 補全 |
| sellable（可售量） | online_qty、offline_qty（可負）、enabled_by_hq、pos_allow_when_sold_out、sold_out_mode | 2.3 |
| sellable_hold | 門市、取餐日、SKU、通路、數量、訂單、狀態、版本 | 2.2.10、補全 |
| sellable_deduct | 訂單明細、子商品 SKU、數量、通路、營業日 | 2.3.8 |
| shift / shift_close_snapshot | opening_cash、closed_by、reopen_*；快照不可變 | 2.1、2.10 |
| invoice / invoice_track | no、period、random_code、carrier、donate、reprint_count；字軌區段與預配 | 2.6、L-4 |
| print_job | type、order_id、reprint、status | 2.7 |
| pos_event | seq（門市內遞增）、type、payload、created_at | 2.15.3 |
| pos_device_heartbeat / offline_upload_log | 心跳、補傳結果代碼 | 2.15.6 |
| promotion | weekdays、time_ranges、member_only、channels、point_multiplier、活動版本 | 2.5.8 |
| spec_group / spec_option | default_option_id、required_online、required_pos、channels | 2.4 |
| product | addon_only、稅別、通路、停售 | 2.4、補全 |
| payment_method | issue_invoice、settle_type（即時/月結） | 2.5.9 |
| device_binding | pos_id、hardware_id、transferred_by | 2.13.7 |

> 實作前將 2.16 展開為完整資料字典（型別、必填、唯一鍵、索引、租戶欄位、狀態列舉、保留期限、敏感分級）——列為 M0 里程碑產出。

---

## 5. gRPC 介面規劃

| Proto | 對應規格 | 重點 |
| --- | --- | --- |
| pos_orders.proto | K-1、D-1、2.2 | 列表含 kds_status；建立門市自送單 fulfillment=delivery |
| pos_kds.proto | K-2、K-3 | 製作明細、重送（冪等 erp_order_no） |
| pos_deliveries.proto | D-2～D-7 | 清單/詳情/派單/取消/警示處理，version 防併發 |
| pos_events.proto | E-01～E-08 | Server Streaming + since_seq 補收 |
| pos_sync.proto | L-1～L-6 | 心跳、增量、批次補傳（≤20 筆）、發票預配、離線關班、備份匯入 |
| pos_inventory.proto | 2.3、2.3.8 | 可售量設定/調整/預扣/扣減/回補 |
| pos_invoice.proto | 2.6 | 開立/作廢/折讓/補印/字軌 |
| pos_shift.proto | 2.1、2.10 | 開班、關班五步、快照 |
| catalog/promotion/member.proto | 2.4、2.5、CRM | 主檔版本、促銷判定、紅利兌換 |

錯誤與冪等規則沿用 2.15.2：{ code, message, data, trace_id }；冪等重試 3 次（1/3/10 秒）；version 衝突回 409。

---

## 6. 開發里程碑

| 里程碑 | 內容 | 產出 | 預估 |
| --- | --- | --- | --- |
| M0 基礎與契約 | K8S/CI/CD、ABP 骨架、gRPC proto 凍結、資料字典、CLAUDE.md 與 harness 規範 | proto、資料字典、骨架 | 2 週 |
| M1 交易主幹 | M02 訂單中心、M06 點餐結帳、M05 規格、M03+M04 可售量與套餐扣減 | 可下單結帳 alpha | 4 週 |
| M2 帳務與發票 | M07 發票、M13 關班、M01 開班、M14/M15 紀錄與補入帳 | 關班循環完整 | 3 週 |
| M3 通路整合 | M10 平台單、M11 KDS、M12 自送、M18 事件通道 | 線上單端到端 | 3 週 |
| M4 離線核心 | M17 Local POS 全套、離線自動暫停（E-06）、同步中心 | 斷網可營業 | 3 週 |
| M5 總部與補全 | M16、M19～M23（售後、沖正、主檔版本、資安）、M08/M09 列印與客顯收尾 | 功能完備 | 3 週 |
| M6 遷移與驗收 | M22 遷移演練、N-01～N-37 + SUP-T-01～12 全數驗收、效能與穩定性測試 | 上線候選 | 2 週 |

總計約 20 週（可依人力並行調整）。P1 模塊（M20 對帳、M24、M25）另排迭代。

---

## 7. 測試規劃

### 7.1 測試層級

| 層 | 工具 | 範圍 |
| --- | --- | --- |
| 單元測試 | xUnit（後端）、Vitest（前端） | 金額取整/尾差分攤、可售量扣減與回補、關班公式、預扣規則、狀態機 |
| 整合測試 | Testcontainers（PostgreSQL）、gRPC 測試 | API-L 補傳結果代碼（OK/DUPLICATE/PRICE_MISMATCH/OVERSOLD/MEMBER_INVALID/FORMAT_ERROR/INVOICE_NOT_IN_TRACK）、冪等鍵、version 409 |
| 契約測試 | proto 契約 + buf breaking check | 服務間 gRPC 相容性 |
| 端到端 | Playwright | 開班→點餐→結帳→關班黃金路徑；離線→補傳路徑 |
| 驗收測試 | 規格書 N-01～N-37、SUP-T-01～SUP-T-12 | 每案含前置條件/測試資料/步驟/預期/實際/證據 |
| 非功能 | k6 負載、Chaos（斷網/服務停止） | P95 本機處理 < 2s、會員查詢 < 3s、客顯 < 1s、KDS 狀態 < 3s；單店日 1,000 單+尖峰；24h 離線 |

### 7.2 重點驗算案例（必測）

| 案例 | 驗算目標 | 來源 |
| --- | --- | --- |
| 關班現金 | 應收 32,686、實收 32,355、差異 −331（馬偕店 11/05） | N-15 |
| 折扣取整 | 125×0.9=112.5→113；整單分攤尾差由最大品項吸收 | N-26、2.5.12 |
| 稅額 | 1015÷1.05→967，稅額 48 | N-09 |
| 發票張數 | 區間 450+36=486=本日使用 | N-17 |
| 套餐扣減 | 雞腿 10→賣 3+2+1→剩 4，三便當角標餘 4 | N-21 |
| 預扣 | 設定 24、預購 5→隔日線上 19 | N-24 |
| 離線超賣 | 補傳後可售量為負、標「已上傳（異常）」、重送不重複 | N-36 |

### 7.3 離線/故障測試矩陣

| 情境 | 預期 |
| --- | --- |
| 斷網 24h 連續交易+重啟 | 已提交交易不遺失 |
| 兩台 POS 同時派單 | 409，重讀後一致（N-35） |
| KDS 服務停止→恢復 | 只產生一張工單（N-31） |
| 全部 POS 離線 > 3 分鐘 | 即時點餐與平台自動暫停、隔日預購照收（N-37） |
| 重複支付回調 | 只入帳一次（SUP-T-03） |

---

## 8. Harness（AI 協作）開發規範

> 本專案以 VibeCoding 方式推進，規範如下（寫入專案 CLAUDE.md）：

1. **規格驅動**：每個模塊開發前引用規格書章節與需求編號（如 C-01、L-3）；驗收案例編號（N-*/SUP-T-*）作為完成的定義。
2. **計劃→實作→驗證循環**：每個任務先出實作計劃（檔案清單、介面變更、測試案例），實作後跑對應測試才算完成。
3. **測試先行於關鍵計算**：金額取整、可售量扣減、關班公式、預扣、稅額——先寫驗算測試再實作。
4. **程式碼審查**：每個 PR 經 code-review 檢查正確性；/security-review 檢查 OWASP（注入、XSS、授權繞過）。
5. **一致性守則**：計算規則只實作一次（中台 API），前端不複製商業邏輯；金額一律整數；狀態五欄位不可混用。
6. **不可變資料**：快照、日誌、關班資料——禁止 UPDATE/DELETE，只 INSERT。
7. **定義「完成」**：測試通過 + 對應驗收案例可重現 + trace_id 可查。

---

## 9. 風險與待決事項

| 編號 | 事項 | 影響 | 建議 |
| --- | --- | --- | --- |
| R-01 | 規格書以「中台」為恒康既有系統，本專案改為自研後端——API 路徑/欄位需以 proto 重新定義 | IQ-01、IQ-02 | M0 凍結 proto 時逐項對照 |
| R-02 | 汎宇發票、LINE Pay、UE/foodpanda 的測試環境與憑證 | M2/M3 | 上線前 8 週取得沙盒 |
| R-03 | 離線發票字軌預配的法規確認 | L-4 | 與汎宇確認離線開立規則 |
| R-04 | KDS/門市自送規格書版本需標示，避免跨文件不一致 | 補全「文件管理」 | 引用版本寫入計劃書附錄 |
| R-05 | P0 待決事項（AQ-01～05、IQ-01～04）未關閉不得凍結基線 | 補全「待決管理」 | 建立待決清單（負責人/確認日/暫用值/決議） |
| R-06 | 安卓硬體（印表機、副屏、雷門卡機）本專案改為 Web 端平板，硬體驅動改走瀏覽器方案或另評估 | 3.1、AQ-05 | M1 前完成硬體盤點與列印方案驗證 |

---

## 10. 附錄：需求追溯

- 規格書需求編號（A/B/C/D/E/F/G/H/I/J/K 系列）→ 模塊對照見第 3 節「來源」欄。
- 驗收案例 N-01～N-37 與 SUP-T-01～12 → 測試計畫第 7 節全數納入。
- 補全章節 P0/P1/P2 → 第 1.2 節範圍界定。

**請評審重點**：① 範圍切分（P0/P1/P2）是否符合預期；② 里程碑節奏；③ 自研後端取代恒康中台角色的介面策略；④ 離線發票與字軌的法規風險。
