# NOJ資安 Write-up：未授權存取 /ranking 造成資料外洩

## 摘要
- 漏洞類型：存取控制失效（Broken Access Control）
- 影響端點：`GET /ranking`（或 `/ranking/`）
- 驗證狀態：未登入、未驗證權限即可存取
- 影響結果：可列舉全站使用者資料與角色資訊
- 嚴重度：中（資料外洩 + 使用者枚舉）

## 背景
系統提供排行榜 API 以回傳使用者解題與提交統計，但該端點未做身份驗證與權限控管，導致任何人可直接存取並取得完整使用者列表。

## 影響範圍與外洩資料
該端點回傳 `engine.User.objects()` 的全量資料，包含：
- `user.username`
- `user.displayedName`
- `user.md5`（由 email 產生的 md5）
- `user.role`（0=ADMIN, 1=TEACHER, 2=STUDENT, 3=TA）
- `ACProblem`, `ACSubmission`, `Submission`

## 重現步驟（PoC）
1. 對 `https://api.noj.tw/ranking` 送出 `GET` 請求
2. 不需提供 token / cookie
3. 回傳包含完整使用者資料的 `data` 陣列

範例回應（節錄）：

![alt text](image-5.png)


## 根因分析
- `/ranking` 端點未加登入或角色驗證
- 直接回傳 `engine.User.objects()`，等同暴露全站使用者資料
- `user.info` 包含 `md5` 與 `role` 等敏感欄位
- `md5` 為 email 的 md5，未加鹽，可被字典/規則推回

## 風險與可能影響
- 使用者名單與角色可被枚舉，利於針對管理員/教師的社工或釣魚攻擊
- `md5` 可被用於推回 email 或跨站識別
- 可推測使用者活躍度與學習狀態

## 修補建議
1. **限制存取**：為 `/ranking` 加入登入與角色限制（或僅回傳去識別化排行）
2. **最小化回傳資料**：移除 `md5`、`role` 等敏感欄位
3. **加入分頁與速率限制**：降低大量爬取風險
4. **補測試**：確保匿名存取時回傳 401/403 或 404

## 程式碼佐證（NOJ Repo 內可見）
- `Back-End/model/ranking.py`：未做驗證即可回傳資料
- `Back-End/mongo/engine.py`：`User.info` 含 `md5` 與 `role`
- `Back-End/mongo/user.py`：`md5` 由 email 產生


# NOJ 資安 Write-up：作業管理操作（/homeworks/new /edit /stats）風險

## 摘要
- 漏洞類型：存取控制不足／資訊過度揭露／破壞性操作風險
- 影響路徑：`/course/<course>/homeworks/new`、`/course/<course>/homeworks/<id>/edit`、`/course/<course>/homeworks/<id>/stats`
- 驗證狀態：需登入；若學生可直接操作上述路由，代表權限管控不足或僅前端限制
- 影響結果：可新增/刪除作業、取得題目清單、讀取全班統計與使用者資訊
- 嚴重度：中～高（視是否能修改/刪除作業而定）

## 背景
作業管理 UI 路由位於 `new-front-end/src/pages/course/[name]/homeworks/*`。  
新增/編輯/刪除作業由 `/homework` API 負責，統計頁面會呼叫 `/course/<course>/scoreboard`。  
若學生可直接進入 `/homeworks/new`、`/homeworks/<id>/edit` 或 `.../stats`，即存在權限繞過或資訊外洩問題。

## 影響範圍與可取得資料
- `/course/<course>/homeworks/new`
  - 可呼叫 `POST /homework` 新增作業（若後端未擋）
  - 會請求 `GET /problem?course=<course>` 取得題目清單
![alt text](image-7.png)

- `/course/<course>/homeworks/<id>/edit`
  - 可呼叫 `PUT /homework/<id>` 修改作業
  - 可呼叫 `DELETE /homework/<id>` 刪除作業
  - 會請求 `GET /problem?course=<course>` 取得題目清單

  ![alt text](image-8.png)
  ![alt text](image-9.png)
  ![alt text](image-10.png)

- `/course/<course>/homeworks/<id>/stats`
  - 呼叫 `GET /course/<course>/scoreboard?pids=...&start=...&end=...`
  - 回傳 `user.info`（含 `md5`、`role`）與各題成績

## 重現步驟（PoC）
1. 以學生帳號登入
2. 直接開啟 `/course/<course>/homeworks/new`
3. 觀察是否可呼叫 `POST /homework` 建立作業
4. 開啟 `/course/<course>/homeworks/<id>/edit`，嘗試 `PUT/DELETE /homework/<id>`
5. 開啟 `/course/<course>/homeworks/<id>/stats`，取得 scoreboard 與使用者資訊
![alt text](image-7.png)



## 根因分析
- 作業管理頁面主要靠前端角色檢查；若後端權限檢查缺失或未同步部署，學生可直接呼叫 API。
- `/problem?course=<course>` 僅需登入即可取得該課題目清單（依問題上線狀態過濾）。
- scoreboard 回傳 `User.info`，包含 `md5`、`role` 等不必要欄位，且 `pids` 可被任意指定。

## 風險與可能影響
- **未授權新增/刪除作業**：若後端未阻擋，可破壞課程資料或干擾進度。
- **題目清單外洩**：學生可透過 `new/edit` 頁面 API 取得題目 ID 與名稱。
- **統計資訊外洩**：`stats` 頁面可取得全班成績與 `md5/role`。
- **跨題目資訊拉取**：`scoreboard` 允許任意 `pids`，可能取得不屬於該作業的成績。

## 修補建議
1. **後端強制權限控管**：`POST/PUT/DELETE /homework` 必須嚴格限制為教師/TA。
2. **限制題目清單 API**：`/problem?course=<course>` 僅允許有管理權限者查詢完整清單。
3. **縮減 scoreboard 回傳**：移除 `md5`、`role`；必要時匿名化使用者資訊。
4. **驗證 pids 範圍**：`scoreboard` 僅允許查詢該作業或該課程內的題目。

## 程式碼佐證（repo）
- 前端路由
  - `new-front-end/src/pages/course/[name]/homeworks/new.vue`
  - `new-front-end/src/pages/course/[name]/homeworks/[id]/edit.vue`
  - `new-front-end/src/pages/course/[name]/homeworks/[id]/stats.vue`
- 後端 API 與權限
  - `Back-End/model/homework.py`
  - `Back-End/mongo/homework.py`
  - `Back-End/model/course.py`
  - `Back-End/model/problem.py`