# Ticket Platform 工作規則

## 部署限制（最優先，2026-11-12）

本 repo 的 main 會由作者的自架伺服器自動部署（GitHub Actions 發布映像 → 伺服器 CD 自然輪詢、先備份與隔離演練再切換）。在本機或任何 AI 工具修改時，**下列規則優先於本檔其他內容**：

1. **短分支驗證後快轉（2026-12-23）**。從最新 main 開 codex/ 短分支，不必開 PR。推送 codex/ 分支自動觸發 `devflow-verify.yml`，以 push 事件的 verify 結果為準。獨立審查與同一 SHA 的 verify 成功、主線仍是原基準且符合下列資料契約後，才以一般 push 將已驗證的 SHA 快轉到 main。管理員同受限，禁止強推、刪除 main、未驗證直推。若基準或內容改變須重新審查及驗證。由未參與該修改的另一位審查者或 AI 獨立核對，在任務紀錄保存 SHA、意見與驗證結果。維持現有自動發布流程，不手動部署。此規則取代舊的 PR 和直接推送說明。
2. **本機開發用本機資料庫**：用 repo 內的 docker compose／說明啟動全新空資料庫，不要連線或下載正式資料庫，不要把帳密、token、`.env` 寫進 Git。
3. **受保護路徑（CD 資料契約）**：若修改下列路徑，CD 會拒絕自動部署。請先停下，告知作者在伺服器端執行受控切換（contract switch）後才能快轉主線：
   - `backend/src/main/resources/`
   - `infra/`
   - `backend/src/main/java/dev/jackteng/encore/` 底下的 `admission`、`delivery`、`inventory`、`monitoring`、`operations`、`orders`、`runtime`、`tickets`（購票／佇列／庫存／出票／入場／Worker 心跳；**任何檔案變更**都算）
   - 其他套件（`catalog`、`customer`、`identity`、`common`）與前端可依一般流程自動部署
4. 只在本機跑測試、編譯、啟動，不會修改上述檔案（Maven 會把 resources 複製到 `target/`，該目錄已被忽略）。
5. 保留 DIRTY gate、排隊與非同步購票的既有保護；不要弱化測試或 guard。

**資料庫結構變更（新增表格／欄位、索引、改名、刪除）不會自動部署。** 寫法：Flyway migration（`backend/src/main/resources`）。流程：
1. 本機空資料庫測試通過後提交短分支，**先不要快轉主線**，告知作者「這個版本有 schema 變更」；由作者在伺服器端以受控工具處理（暫停 CD → 備份正式資料庫 → 隔離副本試套 → 快轉主線與發布 → 套用正式 → 恢復 CD）。
2. migration 必須**新舊版程式都能運作**（CD 會在新 schema 上演練回退到舊版）：可直接做的是新增表格、新增可 NULL 或有預設值的欄位、新增索引；改名、刪欄、改型別要分兩次（先加新欄位並讓程式相容，穩定後再移除舊的）；不可一次 DROP 舊版仍在使用的結構。
3. 不修改已套用過的 migration 檔（checksum 會失敗）。

push 前請用 `git diff --stat origin/main` 確認是否動到受保護路徑，並在交接中註明。

本倉庫為獨立售票作品，包含 frontend Vue、backend Spring Boot、infra 與 docs。只修改本倉庫；不修改或清理 ELPSY Shop、發呆亭、Atlas、日日選物與展示平台。使用免費自架方案；正式付款、真人通知、實體設備與公開部署另列 docs/CLOUD_LOCAL_FOLLOWUP.md。

## 每輪流程
1. 先 git fetch origin main；以遠端 main 為基準，保留未提交修改，不 reset 或 force push。首次建立沒有遠端／歷史交接時如實記錄。
2. 先讀遠端 docs/HANDOFF.md，再讀 AGENTS／README 與相關原始碼。
3. 核對 git status、branch、log、diff（含 staged），正常後以 ff-only 同步；分歧先查明。
4. 每個獨立里程碑跑相關測試與 production build：backend mvn package 不跳測試，frontend npm run build 含型別檢查；交易使用真正隔離 PostgreSQL，不用 H2 假稱驗證。
5. 通過後更新 HANDOFF，至少包含完成內容、重要檔案、測試/build、未完成、已知問題、下一步；實測和歷史證據分開。
6. 各里程碑先在短分支保存，依上方規則審查、驗證與快轉，讓既有自動部署接手。
7. 最後確認乾淨 status、主線已快轉或狀態已記錄，合併後 HEAD 與遠端 main 一致；受阻就記錄，不偽稱已保存。

## Context 安全
- 長任務若可取得 context/token/usage 主動檢查，不捏造數字；沒有介面就保守分段。
- 不等耗盡才交接；下一階段前預留測試、build、HANDOFF、commit、push 與遠端核對的額度。
- 判斷不足時立即停止新增大型修改；交接保存優先於繼續實作。
- 每個可獨立驗證的里程碑即保存，不等大型任務結束。
- compaction／資訊遺失／狀態不明時從 repository、status、diff、log、HANDOFF 與遠端重建實際狀態。

## 安全與一致性
- 遵守當前 proxy／CA／網路政策，不關 TLS 驗證或繞過限制。
- 帳密、token、原始日誌、fixture、資料、依賴、SDK、build 均留 ignored 路徑，不打印秘密。
- DB／Redis／MQ／bucket 都使用自己明確隔離的資源；只清理自己建立的 scope，不套原資料、不 baseline／clean／repair。
- 已發布 Flyway migration 不改 bytes/checksum；schema 用新增版本。
- owner/actor 只取驗證身分。寫入權限、版本、業務及audit同交易；未知回應重試原 UUID/body，衝突先讀，不盲目改 ID 重送。
- PostgreSQL 是正式票額／訂單的來源；Redis Lua 不等於跨 DB/MQ 原子交易。未知結果不盲目 INCR，TTL 不等於自動補回。
- 多個 API／Worker 共用業務程式，不先拆完整微服務；Redis Cluster 熱 key、same-slot Lua、非同步複寫與恢復必須實測。
- RabbitMQ 以至少一次處理與去重設計，ACK 在 DB commit 後；不宣稱 exactly-once 或單機容器等於跨主機容錯。
- 依 docs/ARCHITECTURE.md 分階段。購票尚未實作時必須明示 orderingEnabled=false，不把頁面或 mock 當真實收款。
