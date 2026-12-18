# 福委會 API 文件

> v1.20261218｜最後更新：2026-12-18

## 環境路由

| 環境 | 路徑 |
|---|---|
| 開發 | https://api-dev.hsihung.com.tw/api/ |
| 測試 | https://api-test.hsihung.com.tw/api/ |
| 正式 | https://api.hsihung.com.tw/api/ |

本文件路由皆為相對路徑，前綴 `welfare/`。所有 API 需於 Header 帶 token 驗證。
日期格式 `yyyy-MM-dd`；日期＋時間 `["yyyy-MM-dd","hh:mm"]`。
所有參數皆必須傳送，無值依型態送空值：物件 `{}`、字串 `""`、陣列 `[]`、數字 `0`、布林 `false`。
回應中尚無資料的物件欄位亦回 `{}`（例如從未編輯過的 `updater`），前端顯示「-」。
`updater`（最後修改）於每次呼叫編輯 API（PUT）或狀態變更 API 成功時，一律更新為當下操作者與時間；僅異動子資料（如公佈欄 `blocks`、項目管理 `fields`／`documents`／`methods`／`plans`、排獎 `groups`）亦同。
狀態與型別類欄位（公佈欄 `status`／`blocks[].type`、補助申請 `status`／`reviews[].committee`／`reviews[].result`、審核 `result`、項目管理 `fields[].type`）一律以**英文代碼字串**傳遞，不用數字；代碼用詞沿用 ERP 前端 `public/json` 狀態對照表（inventoryState.json／campaignOptions.json／travelSubsidy.json／evaluation.json）與既有元件 type 用詞（text／image／date／number；textarea 為本案新增），前端以對照表轉中文名稱與色票；例外：補助申請補件狀態用 `supplement`（不沿用 ERP 的 `return`，避免與程式保留字衝突），詳見 §2。啟用／停用類狀態（項目管理 `status`）沿用 inventoryState.json `use_state`，以 boolean `true` 啟用／`false` 停用表示。

## 回應格式

成功：

```json
{ "code": "00", "msg": "ok", "data": {} }
```

列表（分頁）：

```json
{ "code": "00", "msg": "ok", "page": { "total": 10, "count_total": 200, "page": 1 }, "data": [] }
```

驗證錯誤（欄位名為 key、訊息為陣列）：

```json
{
  "code": "01",
  "msg": "請求參數錯誤",
  "data": {
    "error": {
      "title": ["標題不能為空"],
      "amount": ["未符合數值條件"]
    }
  }
}
```

狀態碼依公司狀態碼表；結構依公司開發規範。

## 後台權限（2026-09-15 拍板，PRD Q-04）

身分依人員管理「當屆」（任期含今日）資料判定，後端以 token 員編比對：

| 身分 | 補助申請審核（2.6） | 公佈欄／項目管理／人員管理 | 募獎／獎項清單／排獎 |
|---|---|---|---|
| 總幹事、主委 | 可 | 新增／編輯／刪除／查看 | 新增／編輯／刪除／查看 |
| 持有選單權限 10-3 | 不可（除非本身是該關卡的當屆總幹事、主委） | 新增／編輯／刪除／查看（同總幹事、主委） | 新增／編輯／刪除／查看（同總幹事、主委） |
| 委員 | 不可 | 公佈欄僅查看（可看所有狀態）；沒有 10-3 時進不了項目管理／人員管理 | 比照一般員工（沒有 10-3 時進不了福委管理，只能從「獎項提報」提報） |
| 財委 | 不可（僅核帳，本期不實作） | 比照委員 | 比照委員 |
| 一般員工 | 不可 | 公佈欄內容頁僅可檢視（無前台頁，Q-10）；項目管理／人員管理不可進入；補助申請僅能操作自己的單 | 可查看開放中的募獎（4.1，後端只回 status=true）；開放中的募獎可新增獎項（5.2），並可查看／編輯／刪除自己新增的獎項（5.1 只回自己的、5.3／5.4 限本人）；不可查看他人獎項與排獎|

**持有選單權限 10-3 福委管理的帳號，權限等同總幹事、主委（補助申請審核 2.6 除外）**，即使不是當屆福委也不套用上表「一般員工」的限制。判定方式：後端依 token 帳號的個人權限或所屬群組權限，任一含 10-3 即視為持有。一般委員、財委不會有 10-3。
- 以「當屆福委」判斷的地方改為「當屆福委或持有 10-3」：2.1／2.4 回全部申請、2.2 公司統一發放項目可申請、9.1 名冊查詢。
- 限「當屆總幹事、主委」的地方改為「當屆總幹事、主委或持有 10-3」：9.6 發放、9.7 退回、9.8 信件通知，以及公佈欄、項目管理、人員管理的新增／編輯／刪除。
- §4～§6 募獎／獎項清單／排獎：只有當屆總幹事、主委或持有 10-3 者有完整權限；委員、財委比照一般員工。
- 唯一例外：2.6 審核仍只認該關卡的當屆總幹事、主委（依人員管理當屆名單），持有 10-3 但不是該職位的人不能審核。
- 「一般員工」在 §1～§3、§9 指「非當屆福委，且未持有 10-3」者；在 §4～§6 指「非當屆總幹事、主委，且未持有 10-3」者（含委員、財委）。

**目前後端暫不驗證後台模組的異動權限，僅由前端控制按鈕顯示**；補助申請審核（2.6）與「僅回自己的申請」（2.1／2.4）仍須後端驗證。

---

## 1. 公佈欄

狀態值（`status`）：`draft` 草稿／`publish` 發佈／`unpublish` 下架（代碼沿用 ERP inventoryState.json `draft`、campaignOptions.json `publish`／`unpublish`）。
區塊型別（`blocks[].type`）：`text` 文案／`image` 圖片。

狀態轉換規則（設計稿 2026-09-15 確認）：新增可選 draft／publish／unpublish；離開 `draft` 後**不可再改回 draft**；`publish` 與 `unpublish` 可互轉；僅 `draft` 可刪除（1.5）。違反時回狀態不符錯誤（狀態碼依公司狀態碼表）。
發佈日期規則：`publish_date` 為 `publish` 狀態的排程生效時間，時間到自動發佈；允許為過去時間，此時發佈後立即生效，前端顯示警示「設定的發佈時間已過期，發佈後將立即生效」；日期選擇器僅擋新選取的過去日期，既有值可原樣送出。
草稿規則（2026-09-15 拍板，Q-08／Q-09 結案）：`draft` 可不填 `publish_date`（列表顯示「-」）、`blocks` 可為空陣列；`publish`／`unpublish` 時兩者必填，`blocks` 為空回驗證錯誤「尚未填寫公佈內容，請填寫後再發佈」。

### 1.1 列表

`GET welfare/bulletins`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| title | string | N | 標題，模糊查詢 |
| publish_date_start | string | N | 發佈日期（起） |
| publish_date_end | string | N | 發佈日期（迄） |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |
| status | string | N | 狀態篩選，可複選、逗號分隔，例如 status="draft,publish"；代碼：draft 草稿／publish 發佈／unpublish 下架 |
| created_by | string | N | 新增人員篩選（員工編號），可複選、逗號分隔；選項來源：ERP 員工資料元件（前端以姓名顯示、送員編） |

實際送出:

**`GET welfare/bulletins?page=1&page_size=20&title=公告&publish_date_start=2026-08-01&publish_date_end=2026-08-31&status=draft,publish&created_by=E0107,E0114`**

**Request JSON**（以 query string 傳送）

```json
{ "title": "公告", "publish_date_start": "2025-11-01", "publish_date_end": "2025-11-30", "page": 1, "page_size": 20, "status": "draft,publish", "created_by": "E0107,E0114" }
```

**Response 欄位（data[]）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 公告 id |
| status | string | draft 草稿／publish 發佈／unpublish 下架 |
| title | string | 標題 |
| created_by | object | 公告人員 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| publish_date | array | 發佈日期＋時間 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": [
    {
      "id": 1,
      "status": "publish",
      "title": "端午連假放假公告",
      "created_by": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "16:00"] },
      "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "17:00"] },
      "publish_date": ["2025-06-05", "09:00"]
    }
  ]
}
```

### 1.2 新增

`POST welfare/bulletins`

**Request（Body）**

| 欄位 | 型態 | 草稿狀態是否必填 | 上架下架狀態是否必填 | 說明 |
| ---------------- | ------ | --- | ---------------- | --------------------------------------------------- |
| title | string | Y| Y | 標題 |
| publish_date | array | N| Y | 發佈日期＋時間；草稿可不填（送 `[]`，列表顯示「-」），發佈／下架必填（Q-09 結案） |
| status | string | Y| Y | draft 草稿／publish 發佈／unpublish 下架，預設 draft |
| blocks | array | N| Y | 內容區塊，依陣列順序呈現（文案、圖片可混排）；草稿可為空陣列，發佈／下架至少 1 筆，為空回驗證錯誤「尚未填寫公佈內容，請填寫後再發佈」（Q-08 結案） |
| blocks[].type | string | N| N | text 文案／image 圖片 |
| blocks[].content | string | N| N | 文案 html，1000 字內；type=image 送 `""` |
| blocks[].image | object | N| N | 圖片 `{name, data}`，data 為 base64；type=text 送 `{}` |

**Request JSON**

```json
{
  "title": "端午連假放假公告",
  "publish_date": ["2025-06-05", "09:00"],
  "status": "draft",
  "blocks": [
    { "type": "text", "content": "<p>公告內文</p>", "image": {} },
    { "type": "image", "content": "", "image": { "name": "banner.jpg", "data": "base64字串" } }
  ]
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之公告 id |
| no | string | 系統產生編號，格式 YYMMDD＋當日流水號 2 碼（例 26100701 = 2026/10/07 第 1 筆） |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 1, "no": "26100701" } }
```

### 1.3 編輯

`PUT welfare/bulletins/{id}`

狀態轉換限制見章首：`draft` 可改任一狀態；`publish`／`unpublish` 只能互轉，不可改回 `draft`。
只修改內容區塊 `blocks`、主檔欄位（標題／日期／狀態）未變動時，仍須更新 `updater`（見全域約定）。

**Request（Body）**

| 欄位 | 型態 | 草稿狀態是否必填 | 上架下架狀態是否必填 | 說明 |
| ---------------- | ------ | --- | ---------------- | --------------------------------------------------- |
| title | string | Y| Y | 標題 |
| publish_date | array | N| Y | 發佈日期＋時間；草稿可不填（送 `[]`，列表顯示「-」），發佈／下架必填（Q-09 結案） |
| status | string | Y| Y | draft 草稿／publish 發佈／unpublish 下架，預設 draft |
| blocks | array | N| Y | 內容區塊，依陣列順序呈現（文案、圖片可混排）；草稿可為空陣列，發佈／下架至少 1 筆，為空回驗證錯誤「尚未填寫公佈內容，請填寫後再發佈」（Q-08 結案） |
| blocks[].type | string | N| N | text 文案／image 圖片 |
| blocks[].content | string | N| N | 文案 html，1000 字內；type=image 送 `""` |
| blocks[].image | object | N| N | 圖片 `{name, data}`，data 為 base64；type=text 送 `{}` |

**Request JSON**

```json
{
  "title": "端午連假放假公告",
  "publish_date": ["2025-06-05", "09:00"],
  "status": "publish",
  "blocks": [
    { "id": 11, "type": "text", "content": "<p>公告內文（修改）</p>", "image": {} },
    { "id": 0, "type": "image", "content": "", "image": { "name": "banner.jpg", "data": "base64字串" } }
  ]
}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 1.4 明細

`GET welfare/bulletins/detail?id={id}`

如果為上架狀態，並且有設有發佈日期，時間到將會自動發佈至本後台內容頁（無獨立前台公告頁，Q-10 結案：無編輯權限者僅能檢視，有編輯權限者可切回編輯）；發佈日期已過期則發佈後立即生效（規則見章首）。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 公告 id。來源：公佈欄-列表 `id` |

**Request JSON**（以 query string 傳送）

```json
{ "id": 2 }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 公告 id |
| no | string | 編號 |
| status | string | draft 草稿／publish 發佈／unpublish 下架 |
| title | string | 標題 |
| publish_date | array | 發佈日期＋時間 |
| created_by | object | 公告人員 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| blocks | array | 內容區塊（依陣列順序呈現） |
| blocks[].id | number | 區塊 id |
| blocks[].type | string | text 文案／image 圖片 |
| blocks[].content | string | 文案 html；type=image 為 `""` |
| blocks[].image_url | string | 圖片網址；type=text 為 `""` |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "id": 2,
    "no": "26100701",
    "status": "draft",
    "title": "年度健康檢查通知",
    "publish_date": ["2025-06-10", "12:00"],
    "created_by": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
    "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
    "blocks": [
      { "id": 11, "type": "text", "content": "<p>公告內文</p>", "image_url": "" },
      { "id": 12, "type": "image", "content": "", "image_url": "https://xxx/banner.webp" }
    ]
  }
}
```

### 1.5 刪除

`DELETE welfare/bulletins/{id}`

僅 `status=draft` 草稿可刪除；發佈／下架狀態不可刪（回狀態不符錯誤）。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：公佈欄-列表 `id` |

無 Body。範例：`DELETE welfare/bulletins/1`

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

---

## 2. 補助申請

狀態值（`status`）：`apply` 申請中／`unreviewed` 審核中／`audit` 已簽核／`fail` 未核准／`supplement` 補件／`cancel` 已取消／`close` 結案（代碼沿用 ERP inventoryState.json `purchase_request_state`、evaluation.json 用詞；`supplement` 補件為本案改用代碼，原 `return` 與多數程式語言保留字衝突，故不沿用 ERP 用詞）。
簽核順序：總幹事 → 主委。財委僅負責核帳撥款（`audit` → `close`），不參與申請審核，且本期不實作（Q-17 結案）。

簽核例外規則（2026-09-15 拍板，Q-11～Q-13 結案；設計稿矩陣以本節為準）：
- 一般員工、委員、財委、總幹事送出的申請：一律 `apply`，依序總幹事 → 主委；總幹事自己的申請由總幹事本人審第一關，再送主委。
- 主委自己送出的申請：跳過總幹事關，新增後狀態直接為 `unreviewed`，由主委本人審核；`reviews[]` 總幹事列 result 回 `skip`。
- 主委**不可**對他人的 `apply` 申請跳關審核（回越級錯誤）。
- 補件（`supplement`）重送一律回 `apply`，總幹事重新審核；主委自己的申請重送回 `unreviewed`。
- 審核代理、審核時限自動通過／退回、跨部門先過部門主管：本期皆不做（Q-18 結案）。

**公司統一發放的申請（2026-11-04）**

公司統一發放項目（`grant_type=2`）也走補助申請與簽核：
1. 福委在項目管理新增項目（§3）。
2. 當屆福委（或持有選單權限 10-3 者）在補助申請替該項目新增一筆申請（2.2）。可申請幾次依項目的申請類型 `apply_type`（2026-12-03 新增，見 §3）：
   - 單次申請（`apply_type=1`）：每個項目只能有一筆有效申請（`apply`／`unreviewed`／`supplement`／`audit`／`close`，即 `fail`／`cancel` 以外）；被不同意或已取消後才可再申請。申請建立當下，後端自動把項目改為停用（§3「單次申請的自動停用」）。
   - 重複申請（`apply_type=2`）：不限筆數，可同時有多筆有效申請。
3. 簽核沿用本章規則：總幹事 → 主委。
4. 主委同意（`unreviewed` → `audit`）當下，後端產生名冊（§9.4），**不寄信**；方案唯一時不用選，但方案含喜鴻購物金的人要填購物網帳號。
5. 福委在該筆申請明細頁的「統計」分頁查看、匯出名冊；總幹事、主委在此勾選員工寄信件通知（9.8）、發放喜鴻購物金或退回（9.1、9.6、9.7）。

**自行申請＋喜鴻購物金（2026-11-06；2026-12-03 改版）**：申請人在**送出申請時**就填喜鴻購物網帳號（2.2／2.3 `account`；所選方案含喜鴻購物金時必填）。經主委同意（`audit`）後，後端產生只有申請人一人的名冊，直接帶入申請時的方案與帳號，狀態為 `chosen`，**不寄**「請填寫購物網帳號」通知信（§9.4）；總幹事、主委在該申請明細頁的「統計」分頁發放（9.6）。發放失敗被退回時，申請人在自己的申請明細頁重填（9.2／9.3，名冊紀錄 id 見 2.4 `recipient`）。

**公司統一發放申請的項目快照（2026-12-03 新增）**：公司統一發放項目可在有申請後編輯（重複申請，或單次申請的前一筆已不同意／取消），因此 2.2 送出（與 2.3 重送）時，後端存下當時的項目設定快照：正職判斷（`regular_rule`／`regular_date`）、正職／非正職金額、發送方式、開放方案選擇日期、購物金有效期限與方案內容。主委同意產生名冊（9.4）時一律用申請的快照，不讀項目目前的設定。

補助對象一律為職工本人，`target` 已移除；金額依申請人身分（正職／非正職）與方案帶入，送出時存快照。

**簽核人判定規則（2026-10-22）**

`reviews[].signer` 依關卡結果分三種：

| 關卡結果 | signer 來源 | 說明 |
|---|---|---|
| 已處理（approved／fail／supplement） | 實際審核人 | 2.6 審核當下寫入，之後不再變動（換屆、改名單皆不影響） |
| 待處理（pending／settle） | 現行名單 | **不存快照**；每次 2.1 列表、2.4 明細查詢時，依人員管理「當屆」（任期含今日）名單即時帶出：secretary＝當屆總幹事、chairman＝當屆主委、finance＝當屆財委；該職位空缺時回 `{}` |
| 略過（skip） | 無 | 回 `{}` |

- 2.6 審核時，後端以 token 員編比對「審核當下」當屆名單中該關卡的職位，不比對申請建立時的資料。
- 換屆或修改人員管理後，所有未完成申請的待處理關卡，自動改由新名單上的人審核；已處理的關卡保留原審核人。
- 既有資料：已存在申請中，待處理關卡過去存下的 signer 一律不再使用，改依上述規則即時帶出。

狀態列舉表（`status`）

| code | 中文 | 說明 | 申請人可操作 |
|---|---|---|---|
| apply | 申請中 | 尚未有任何委員審核 | 可編輯、可取消 |
| unreviewed | 審核中 | 總幹事已核准、等待主委審核；主委自己的申請新增即為此狀態 | 不可編輯、不可取消 |
| audit | 已簽核 | 主委核准（一般申請須總幹事先核准）；本期為終態，財委核帳撥款不實作 | — |
| fail | 未核准 | 任一委員給「不同意」 | — |
| supplement | 補件 | 任一委員給「退回補件」 | 可編輯重新送出 |
| cancel | 已取消 | 申請人主動取消 | — |
| close | 結案 | 財委完成核帳撥款；**本期不實作 audit→close（Q-17 結案）**，代碼保留供後續帳務模組使用 | — |

合法轉換表（`status`）

| 從 | 到 | 觸發端點 | 條件 |
|---|---|---|---|
| （新增） | apply | 2.2 新增 | 新增預設（一般員工、委員、財委、總幹事） |
| （新增） | unreviewed | 2.2 新增 | 主委自己送出的申請，跳過總幹事關（Q-11） |
| apply | unreviewed | 2.6 審核 | 總幹事送出 approved |
| unreviewed | audit | 2.6 審核 | 主委送出 approved（總幹事已 approved，或主委自己的申請） |
| apply／unreviewed | fail | 2.6 審核 | 任一委員送出 fail |
| apply／unreviewed | supplement | 2.6 審核 | 任一委員送出 supplement |
| supplement | apply | 2.3 編輯 | 申請人補件重新送出，一律回 apply 由總幹事重審（Q-13 結案） |
| supplement | unreviewed | 2.3 編輯 | 主委自己的申請補件重送，回主委審 |
| apply | cancel | 2.5 取消申請 | 限申請人本人 |
| audit | close | （無端點） | 本期不實作（Q-17 結案） |

**簽核通知信（2026-12-15 新增）**

申請狀態變更成功當下，後端依**變更後的狀態**寄 email，一筆申請、一位收件人一封。自行申請與公司統一發放的申請都適用。

| 變更後狀態 | 觸發 | 收件人 | 主旨 |
|---|---|---|---|
| apply | 2.2 新增 | 當屆總幹事 | 【福委會】{申請人姓名} 送出 {項目名稱} 補助申請，待您審核 |
| apply | 2.3 補件重送 | 當屆總幹事 | 【福委會】{申請人姓名} 補件重送 {項目名稱} 補助申請，待您審核 |
| unreviewed | 2.6 總幹事同意 | 當屆主委 | 【福委會】{申請人姓名} 的 {項目名稱} 補助申請總幹事已同意，待您審核 |
| unreviewed | 2.2 新增（主委自己的申請） | 當屆主委 | 【福委會】{申請人姓名} 送出 {項目名稱} 補助申請，待您審核 |
| unreviewed | 2.3 補件重送（主委自己的申請） | 當屆主委 | 【福委會】{申請人姓名} 補件重送 {項目名稱} 補助申請，待您審核 |
| audit | 2.6 主委同意 | 申請人 | 【福委會】您的 {項目名稱} 補助申請已簽核 |
| fail | 2.6 不同意 | 申請人 | 【福委會】您的 {項目名稱} 補助申請未核准 |
| supplement | 2.6 退回補件 | 申請人 | 【福委會】您的 {項目名稱} 補助申請需要補件 |

內文：

- 待審核（apply、unreviewed）：申請編號 `no`、申請人姓名與員編、部門、項目名稱、送出時間，以及「請至補助申請明細頁審核」。
- 已簽核（audit）：申請編號、項目名稱、簽核時間。
- 未核准（fail）：申請編號、項目名稱、審核人職位（總幹事／主委）、審核理由 `reason`。
- 需要補件（supplement）：申請編號、項目名稱、審核人職位、審核理由 `reason`，以及「請至申請明細頁修改後重新送出」。
- 所有信件的連結都是申請明細頁 `https://{網域}/welfareCommittee/WC-subsidyApplication/detail/{申請 id}`，網域依環境（dev／test／master）由後端組成；信尾灰色小字「本信件由系統自動發送，請勿直接回覆」。

規則：

- 收件人依「狀態變更當下」人員管理當屆名單決定（同簽核人判定規則）；該職位空缺時不寄。持有 10-3 但不是該職位的人不收信。
- 審核人就是申請人本人時照寄（例如總幹事自己的申請、主委自己的申請）。
- 收件人的 email 依員編查**目前**人員資料；沒有 email 或格式不符 `^[^\s@]+@[^\s@]+\.[^\s@]+$` 時不寄。
- 寄送比照 9.8 的佇列與重試（共寄 3 次）。寄送結果不影響申請狀態與 API 回應，不記錄在申請資料上，也不提供重寄。
- 2.5 取消申請不寄信。換屆或修改人員管理後，已在待審核狀態的申請不補寄給新任的總幹事、主委。
- 改版前沒有購物網帳號的舊自行申請，主委同意時已寄 9.4「請填寫喜鴻購物網帳號」通知，不再另寄「已簽核」通知。
- 所有環境（開發站、測試站、正式站）都寄到收件人的真實 email（同 9.4）。

前端文案對照：`fail` 單據狀態顯示「未核准」、審核結果顯示「不同意」；`supplement` 顯示「補件」／「退回補件」。設計稿部分畫面以「退回」表示 fail，與「退回補件」字面相近，以本對照為準。

### 2.1 列表

`GET welfare/subsidy_applications`

**一般員工僅回自己的申請；福委人員回全部。** 請後端透過TOKEN拿取員編，拿該員編與人員管理比對，看此員工是否是當屆的委員，或帳號持有選單權限 10-3（見章首「後台權限」），符合任一回全部的資料，都不符合則回傳對應員工的資料。

**兩種來源的列（2026-11-04 改版）**：本 API 合併回傳兩種來源的列，以 `source` 區分：

- `apply`（申請列）：包含自行申請與**公司統一發放的申請**（申請人＝送出的福委），照本章狀態機顯示，點列進明細。
- `auto`（個人列，`auto_type=recipient`）：公司統一發放名冊上員工的個人紀錄，狀態為未選擇／已選擇／已發放／發放失敗／退回（見 §9 名冊狀態），點列進選擇頁。一般員工與福委人員皆回「本人」的個人列（福委本人若在名冊上，就會有自己的一筆）。
- **只有公司統一發放（`grant_type=2`）的名冊產生個人列；自行申請＋喜鴻購物金的名冊一律不回 `auto` 列**（2026-12-03 補充）。自行申請的申請人只會看到自己的申請列（`source=apply`），從申請列進明細頁查看與重填帳號；名冊狀態看 2.4 `recipient.status`。`auto` 列的 `application_id` 對應的申請必須是公司統一發放。

**已移除 `auto_type=summary` 彙總列**，名冊改從公司統一發放申請的明細頁進入（9.1）。

`auto` 列沒有編輯、取消，也不走簽核；不含 `id`、`no`、`reviews` 等申請列欄位。分頁 `page.total`／`count_total` 兩種列合併計算。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| no | string | N | 編號，模糊查詢 |
| apply_date_start | string | N | 申請日期（起） |
| apply_date_end | string | N | 申請日期（迄） |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |
| status | string | N | 狀態篩選，可複選、逗號分隔，例如 status="apply,fail"；代碼：apply 申請中／unreviewed 審核中／audit 已簽核／fail 未核准／supplement 補件／cancel 已取消／close 結案；公司統一發放個人列另有 pending 未選擇／chosen 已選擇／dispatched 已發放／failed 發放失敗／returned 退回（2026-11-06 起，取代 pending_choice／defaulted／granted）。前端篩選面板不提供 cancel 選項（Q-15 結案），已取消資料僅在未篩選狀態時出現。**混合篩選規則**：代碼各自比對所屬來源（申請列代碼只篩 `source=apply` 列、個人列代碼只篩 `source=auto` 列）；未帶 status 時兩種來源都回 |
| item_id | number | N | 申請項目篩選，對應 welfare/subsidy_items 的 id（前端下拉選單選項來源就是項目管理那支 3.1 API） |
| target_code | number | N | 補助對象篩選：1 職工本人／2 配偶／3 父母／4 配偶父母／5 子女（改版後新申請一律為 1 職工本人，保留供查詢舊資料） |
| division_code | string | N | 部門篩選，對應 division API 的組織代碼（任一層級皆可）。**包含下層單位**：以代碼前綴比對，例如傳部級 `A001001`（資訊部）會一併回傳其下各組（如 `A0010010` 前端組）的申請。比對對象為**申請當下**存下的申請人部門代碼，非員工目前所屬部門 |
| applicant_code | string | N | 申請人篩選（員編），可複選、逗號分隔，例如 applicant_code="E0106,E0107" |

**部門篩選規則（division_code）**
- 申請建立時（2.2），後端依 token 取得申請人當下的部門，將部門代碼與名稱一併存入該筆申請（快照）；日後申請人調部門，舊申請仍歸原部門。
- 篩選時以快照的部門代碼做前綴比對（`LIKE '{division_code}%'`），傳上層代碼即包含所有下層單位。
- 列表 `applicant.division` 顯示的也是快照的部門名稱。

**個人列（`source=auto`）篩選規則**
- `item_id`：套用，只回該項目的個人列。
- `applicant_code`：**一律以名冊員編比對個人列**，不可因帶此參數而排除 `source=auto` 的列（前端一般員工呼叫 2.1 時一律帶 `applicant_code`＝本人員編，排除會讓員工看不到自己的個人列）。
- `division_code`：以名冊產生當下的部門快照比對個人列。
- `no`、`apply_date_start`／`apply_date_end`、`target_code`：個人列沒有對應欄位，帶這些條件時不回傳 `source=auto` 的列，以免篩選結果混入無關資料。

實際送出:
**`GET welfare/subsidy_applications?page=1&page_size=20&status=apply,fail&item_id=1&division_code=A001001&apply_date_start=2025-11-01&apply_date_end=2025-11-30`**

**Request JSON**（以 query string 傳送）

```json
{
  "no": "26090801",
  "apply_date_start": "2025-11-01",
  "apply_date_end": "2025-11-30",
  "status": "apply,fail",
  "item_id": 1,
  "target_code": 1,
  "division_code": "A001001",
  "applicant_code": "E0106",
  "page": 1,
  "page_size": 20
}

```

**Response 欄位（data[]，申請列 `source=apply`）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 申請 id |
| status | string | 狀態代碼：apply 申請中／unreviewed 審核中／audit 已簽核／fail 未核准／supplement 補件／cancel 已取消／close 結案 |
| no | string | 編號 |
| item_name | string | 申請項目名稱 |
| grant_type | number | 該申請所屬項目的申請方式：1 自行申請／2 公司統一發放 |
| applicant | object | 申請人 `{name 姓名, code 員編, division 部門}` |
| target_code | number | 補助對象；改版後一律 1 職工本人 |
| employee_type | string | `regular` 正職／`nonregular` 非正職，申請當時申請人身分（判斷基準日＝申請日）；公司統一發放的申請列為 `""` |
| regular_headcount | number | 正職人數（0 以上整數）；公司統一發放的申請列回 0 |
| nonregular_headcount | number | 非正職人數（0 以上整數）；公司統一發放的申請列回 0 |
| plan | object／null | 方案快照 `{ id, label, amount }`：`label` 為方案項目的券別名稱依順序以「＋」串接，`amount`＝方案正職總額 × `regular_headcount`＋方案非正職總額 × `nonregular_headcount`。**送出時的快照**，項目之後修改不影響；公司統一發放的申請列為 null |
| amount | number | 請款金額（元）＝`regular_amount` × `regular_headcount`＋`nonregular_amount` × `nonregular_headcount`（送出時的快照）；公司統一發放的申請列前端不顯示，回 0 |
| review_status | string | 列表「審核狀態」欄：流程進行中為目前待處理關卡的 result（pending／settle），流程結束為最終關卡 result（approved／fail／supplement／disbursed），cancel 為 pending；主委自己的申請總幹事列為 skip、不納入判斷（Q-14 結案，設計稿示範資料以本規則為準） |
| reviews | array | 三關簽核摘要（供 hover 浮層），每筆 `{committee 委員代碼, signer 簽核人 {name}, result 結果代碼, time 審核時間}`；代碼同 2.4；signer 判定規則見章首「簽核人判定規則」（待處理關卡依現行名單即時帶出） |
| source | string | 列來源：apply 申請列／auto 公司統一發放個人列。**所有列皆回** |
| auto_type | string | 僅 `source=auto` 為 `recipient`；`apply` 列回 `""` |

**個人列（`source=auto`、`auto_type=recipient`）欄位**

| 欄位 | 型態 | 說明 |
|---|---|---|
| source | string | 固定 `auto` |
| auto_type | string | 固定 `recipient` |
| recipient_id | number | 名冊紀錄 id（點進選擇頁時用，見 9.2／9.3） |
| application_id | number | 所屬公司統一發放申請 id |
| item_id | number | 項目 id |
| item_name | string | 項目名稱 |
| status | string | 名冊狀態：pending 未選擇／chosen 已選擇／dispatched 已發放／failed 發放失敗／returned 退回（見 §9 名冊狀態） |
| choose_start | string | 開放選擇起日（Y-m-d）；固定選項或方案唯一時為 null |
| choose_end | string | 開放選擇迄日（Y-m-d）；同上 |
| applicant | object | 名冊上的員工 `{code 員編, name 姓名, division 部門}`（`applicant_code` 篩選比對此員編） |
| submitter | object | 送出所屬公司統一發放申請的福委，即該申請（`application_id`）的申請人 `{code 員編, name 姓名, division 部門}`；部門為申請送出時的快照。列表「申請人」「部門」欄顯示此欄位 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": [
    {
      "source": "apply",
      "auto_type": "",
      "id": 1,
      "status": "fail",
      "no": "26090801",
      "item_name": "結婚禮金",
      "grant_type": 1,
      "applicant": { "name": "王小明", "code": "E00123", "division": "資訊部" },
      "target_code": 1,
      "employee_type": "regular",
      "regular_headcount": 1,
      "nonregular_headcount": 0,
      "plan": { "id": 31, "label": "現金", "amount": 6000 },
      "amount": 6000,
      "review_status": "fail",
      "reviews": [
        { "committee": "secretary", "signer": { "name": "王大華" }, "result": "fail", "time": ["2024-01-15", "10:32"] },
        { "committee": "chairman", "signer": { "name": "林志明" }, "result": "pending", "time": [] },
        { "committee": "finance", "signer": { "name": "陳美華" }, "result": "settle", "time": [] }
      ]
    },
    {
      "source": "apply",
      "auto_type": "",
      "id": 55,
      "status": "audit",
      "no": "26110401",
      "item_name": "2026中秋禮金",
      "grant_type": 2,
      "applicant": { "name": "林志明", "code": "A011", "division": "業務部" },
      "target_code": 1,
      "employee_type": "",
      "regular_headcount": 0,
      "nonregular_headcount": 0,
      "plan": null,
      "amount": 0,
      "review_status": "approved",
      "reviews": [
        { "committee": "secretary", "signer": { "name": "王大華" }, "result": "approved", "time": ["2026-08-28", "09:10"] },
        { "committee": "chairman", "signer": { "name": "林志明" }, "result": "approved", "time": ["2026-08-29", "14:00"] },
        { "committee": "finance", "signer": { "name": "陳美華" }, "result": "settle", "time": [] }
      ]
    },
    {
      "source": "auto",
      "auto_type": "recipient",
      "recipient_id": 101,
      "application_id": 55,
      "item_id": 21,
      "item_name": "2026中秋禮金",
      "status": "pending",
      "choose_start": "2026-09-01",
      "choose_end": "2026-09-20",
      "applicant": { "code": "E0101", "name": "張小華", "division": "資訊部" },
      "submitter": { "code": "E0102", "name": "李大同", "division": "資訊部" }
    }
  ]
}
```

### 2.2 新增

`POST welfare/subsidy_applications`

申請人資料（員編、姓名、部門、職稱）由 token 取得，前端不傳。

後端於建立申請時一併存入申請人當下的部門代碼與名稱，供 2.1 部門篩選及列表顯示使用。

新增時狀態預設為 `apply` 申請中。

必填：`item_id`、`regular_headcount`、`nonregular_headcount`、`files`（項目沒有設定檢附文件時送 `[]`）；`plan_id` 依項目設定（見下表）。補助對象一律職工本人，`target` 已移除。**金額不由前端傳送**：後端依正職、非正職人數與項目（或方案）的正職、非正職金額計算請款金額，申請人不可修改；前端表單僅顯示。

**人數**（2026-12-01 新增）：一張申請可代表多人請領（例如部門聚餐由一位代表申請），自行申請項目皆可填，正職、非正職人數各為 0 以上整數、合計至少 1 人、不設上限。前端預設值依申請人身分（正職／非正職，判斷基準日＝申請日）：申請人是正職時正職 1、非正職 0；是非正職時正職 0、非正職 1。項目 `nonregular_amount=0`（非正職沒有此項補助）時前端不顯示非正職人數，固定送 0。
- 請款金額 `amount`＝`regular_amount` × `regular_headcount`＋`nonregular_amount` × `nonregular_headcount`。
- 方案金額 `plan.amount`＝方案正職總額 × `regular_headcount`＋方案非正職總額 × `nonregular_headcount`。
- 公司統一發放項目兩個人數都送 0，後端不檢查。

送出時後端儲存**方案與金額快照**（皆為依人數計算後的金額）、`regular_headcount`／`nonregular_headcount`、申請人身分（`employee_type`），項目之後修改不影響已送出的申請。

主委自己送出的申請，新增後狀態為 `unreviewed`（章首例外規則）。

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| item_id | number | Y | 申請項目 id。來源：項目管理-列表 `id` |
| plan_id | number／null | 見說明 | 自行申請＋員工自選必填（所選方案 id，來源：項目管理 `plans[].id`）；其餘（固定選項、公司統一發放）送 null |
| account | string | 見說明 | 喜鴻購物網帳號（email），最長 100 字元（2026-12-03 新增）。自行申請，且申請的方案（員工自選為 `plan_id` 所選方案；固定選項為項目唯一方案）依人數計算後的喜鴻購物金金額大於 0 時必填、須為 email 格式；其餘（方案不含購物金、公司統一發放）送 `""`，後端存 `""` |
| regular_headcount | number | Y | 正職人數，0 以上整數，不設上限；公司統一發放送 0 |
| nonregular_headcount | number | Y | 非正職人數，0 以上整數，不設上限；項目 `nonregular_amount=0` 時送 0；公司統一發放送 0 |
| dynamic_fields | string | N | 動態欄位，JSON stringify 儲存。欄位定義來源：項目管理-列表 `fields` |
| files | array | Y | 檢附文件，每個文件需求（`document_id`）一檔、數量＝項目 `documents` 數。需求定義來源：項目管理-列表 `documents` |
| files[].document_id | number | Y | 對應文件需求 id |
| files[].name | string | Y | 檔名 |
| files[].data | string | Y | 檔案 base64 data URI 格式（例如 data:application/pdf;base64,JVBERi0xLjQKJ...）；單檔 ≤1MB，格式 pdf／jpg／png |
| note | string | N | 備註，100 字內 |

**後端檢查**

| 情境 | code |
|---|---|
| 申請人非正職，且項目 `nonregular_amount=0`（非正職沒有此項補助） | 05 |
| 申請人到職日空白 | 05 |
| 公司統一發放項目：申請人不是當屆福委，也未持有選單權限 10-3 | 05 |
| 項目已停用（`status=false`） | 05（`此項目已停用，無法申請`） |
| 公司統一發放＋單次申請（`apply_type=1`）項目：已有有效申請（`apply`／`unreviewed`／`supplement`／`audit`／`close`，即 `fail`／`cancel` 以外）；被不同意或已取消後才可再申請。重複申請（`apply_type=2`）不檢查 | 05（`此項目已有申請，不可重複申請`） |

檢查順序：先檢查「項目已停用」，再檢查「已有有效申請」。單次申請的項目在建立有效申請時已自動停用，因此對同一項目重複送出時回的是「此項目已停用，無法申請」。
| 自行申請＋員工自選：`plan_id` 未送，或不屬於該項目 | 01 |
| 自行申請：方案含喜鴻購物金（依人數計算後金額大於 0），`account` 空白、不是 email 格式或超過 100 字元 | 01（`{"account": ["請填寫喜鴻購物網帳號"]}`／`{"account": ["請輸入正確的 Email 格式"]}`／`{"account": ["帳號最多 100 字元"]}`） |
| 自行申請：`regular_headcount` 未送、不是整數或小於 0 | 01（`{"regular_headcount": ["請輸入 0 以上的整數"]}`） |
| 自行申請：`nonregular_headcount` 未送、不是整數或小於 0 | 01（`{"nonregular_headcount": ["請輸入 0 以上的整數"]}`） |
| 自行申請：`regular_headcount`＋`nonregular_headcount` 小於 1 | 01（`{"headcount": ["人數合計至少 1 人"]}`） |
| 自行申請：項目 `nonregular_amount=0` 且 `nonregular_headcount` 大於 0 | 01（`{"nonregular_headcount": ["此項目非正職沒有補助"]}`） |

**Request JSON**

```json
{
  "item_id": 22,
  "plan_id": 31,
  "account": "test3@example.com",
  "regular_headcount": 1,
  "nonregular_headcount": 0,
  "dynamic_fields": "[{\"field_id\":1,\"name\":\"收據編號\",\"type\":\"text\",\"value\":\"NO-123\"}]",
  "files": [
    { "document_id": 1, "name": "結婚證書影本.pdf", "data": "base64字串" },
    { "document_id": 2, "name": "合庫薪轉戶存摺封面影本.jpg", "data": "base64字串" }
  ],
  "note": ""
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之申請 id |
| no | string | 系統產生編號 |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 1, "no": "26090801" } }
```

後端副作用：新增成功後寄簽核通知信給當屆總幹事；主委自己的申請寄給當屆主委（見 §2 章首「簽核通知信」）。

### 2.3 編輯

`PUT welfare/subsidy_applications/{id}`

僅狀態 `apply` 申請中／`supplement` 補件可編輯，僅有申請人本人可編輯，依據TOKEN看是否為本人。

編輯（含補件重送）後狀態一律回 `apply`，總幹事重新審核（Q-13 結案）；主委自己的申請回 `unreviewed`。

後端檢查同 2.2；檢查「已有有效申請」時排除自己；**不檢查項目是否停用**（單次申請的項目在申請建立時已自動停用，補件重送仍要能送出）。編輯送出時重新存方案、金額與帳號快照；公司統一發放的申請另重新存項目設定快照（§2 章首）。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：補助申請-列表 `id` |
| item_id | number | Y | 申請項目 id。來源：項目管理-列表 `id` |
| plan_id | number／null | 見說明 | 同 2.2：自行申請＋員工自選必填，其餘送 null |
| account | string | 見說明 | 同 2.2：自行申請且方案含喜鴻購物金時必填 email，其餘送 `""` |
| regular_headcount | number | Y | 同 2.2：正職人數，0 以上整數；公司統一發放送 0 |
| nonregular_headcount | number | Y | 同 2.2：非正職人數，0 以上整數；項目 `nonregular_amount=0` 或公司統一發放送 0 |
| dynamic_fields | string | N | 動態欄位，JSON stringify 儲存。欄位定義來源：項目管理-列表 `fields` |
| files | array | Y | 檢附文件，每個文件需求一檔；未帶入之既有檔案視同刪除 |
| files[].id | number | Y | 既有檔案帶原 id，新檔帶 0 |
| files[].document_id | number | Y | 對應文件需求 id。來源：項目管理-列表 `documents` |
| files[].name | string | Y | 檔名 |
| files[].data | string | Y | 檔案 base64；既有檔案未變更送 `""`；單檔 ≤1MB，格式 pdf／jpg／png |
| note | string | N | 備註，100 字內 |

**Request JSON**

```json
{
  "item_id": 22,
  "plan_id": 31,
  "account": "test3@example.com",
  "regular_headcount": 1,
  "nonregular_headcount": 0,
  "dynamic_fields": "[{\"field_id\":1,\"name\":\"收據編號\",\"type\":\"text\",\"value\":\"NO-456\"}]",
  "files": [
    { "id": 5, "document_id": 1, "name": "結婚證書影本.pdf", "data": "" },
    { "id": 0, "document_id": 2, "name": "存摺封面-重拍.jpg", "data": "base64字串" }
  ],
  "note": "補件重新上傳"
}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

後端副作用：補件重送（`supplement` → `apply`／`unreviewed`）成功後寄簽核通知信給下一關審核人（見 §2 章首「簽核通知信」）；`apply` 狀態下的一般編輯不寄。

### 2.4 明細

`GET welfare/subsidy_applications/detail`

一般員工僅可查自己的申請；福委人員（當屆福委或持有選單權限 10-3）可查全部。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 申請 id。來源：補助申請-列表 `id` |

**Request JSON**（以 query string 傳送）

```json
{ "id": 1 }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 申請 id |
| no | string | 編號 |
| status | string | 狀態代碼：apply 申請中／unreviewed 審核中／audit 已簽核／fail 未核准／supplement 補件／cancel 已取消／close 結案 |
| apply_date | string | 申請日期 |
| employee | object | 申請人 `{name 姓名, code 員編, division 部門, title 職稱}` |
| item_id | number | 申請項目 id |
| item_name | string | 申請項目名稱 |
| grant_type | number | 1 自行申請／2 公司統一發放 |
| employee_type | string | `regular`／`nonregular`，申請當時申請人身分；公司統一發放為 `""` |
| regular_headcount | number | 正職人數（同 2.1）；公司統一發放回 0 |
| nonregular_headcount | number | 非正職人數（同 2.1）；公司統一發放回 0 |
| regular_amount | number | 送出時項目的正職**單人**補助金額快照（元）（2026-12-04 新增）；公司統一發放回 0。前端明細頁請款金額顯示「{regular_amount × regular_headcount}(正職)/{nonregular_amount × nonregular_headcount}(非正職)」 |
| nonregular_amount | number | 送出時項目的非正職**單人**補助金額快照（元），可為 0（非正職沒有此項補助，前端只顯示正職）（2026-12-04 新增）；公司統一發放回 0 |
| plan | object／null | 方案快照 `{ id, label, amount }`（同 2.1，`amount` 已依人數計算）；公司統一發放為 null |
| account | string | 申請送出時填的喜鴻購物網帳號（2026-12-03 新增）；方案不含購物金、公司統一發放，以及改版前的舊申請為 `""`。名冊產生後，帳號以名冊（9.2 `account`）為準 |
| recipient | object／null | 自行申請的購物金名冊紀錄 `{ id, status }`（status 見 §9 名冊狀態）：自行申請已簽核（`audit`）且方案含喜鴻購物金時才有，其餘（含公司統一發放）為 null。申請人用 `id` 呼叫 9.2／9.3 在明細頁重填帳號（發放失敗被退回時）；福委據此顯示「統計」分頁（9.1） |
| amount | number | 請款金額（元）＝`regular_amount` × `regular_headcount`＋`nonregular_amount` × `nonregular_headcount`，送出時的快照；公司統一發放回 0 |
| dynamic_fields | string | 動態欄位（JSON stringify） |
| note | string | 備註 |
| files | array | 檢附文件 `{id, document_id, name, url}`，url 供下載 |
| reviews | array | 審核進度 |
| reviews[].committee | string | 委員代碼：secretary 總幹事／chairman 主委／finance 財委（核帳．撥款，本期固定 settle） |
| reviews[].signer | object | 簽核人 `{name 姓名, code 員編, division 部門}`；已處理關卡為實際審核人，待處理關卡依人員管理當屆名單即時帶出（職位空缺回 `{}`），略過關卡回 `{}`；規則見章首「簽核人判定規則」 |
| reviews[].result | string | 結果代碼：pending 待審核（總幹事／主委尚未動作）／approved 核准（總幹事／主委同意）／fail 不同意（任一委員）／supplement 退回補件（任一委員）／settle 待核帳（財委尚未動作；本期恆為此值）／disbursed 已撥款（財委完成核帳撥款，本期不會出現）／skip 略過（主委自己的申請，總幹事關不需審核；本文件新增代碼，ERP 無對應） |
| reviews[].time | array | 審核時間；未審送 `[]` |
| reviews[].reason | string | 審核理由（前端限 20 字，後端暫不限制字數） |

已移除 `target_name`（補助對象一律職工本人）。

狀態 `cancel` 已取消時 `reviews[]` 仍回三列，result 依序 pending／pending／settle、time `[]`。

公司統一發放的申請（`grant_type=2`）簽核完成（`audit`）後，以及 `recipient` 不為 null 的自行申請，前端在明細頁的「統計」分頁以 9.1 顯示名冊（限當屆福委或持有選單權限 10-3）。

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "id": 1,
    "no": "26090801",
    "status": "apply",
    "apply_date": "2024-01-15",
    "employee": { "name": "王小明", "code": "E00123", "division": "資訊部", "title": "工程師" },
    "item_id": 22,
    "item_name": "結婚禮金",
    "grant_type": 1,
    "employee_type": "regular",
    "regular_headcount": 1,
    "nonregular_headcount": 0,
    "regular_amount": 6000,
    "nonregular_amount": 3000,
    "plan": { "id": 31, "label": "現金", "amount": 6000 },
    "amount": 6000,
    "account": "",
    "recipient": null,
    "dynamic_fields": "[{\"field_id\":1,\"name\":\"收據編號\",\"type\":\"text\",\"value\":\"NO-123\"}]",
    "note": "",
    "files": [
      { "id": 5, "document_id": 1, "name": "結婚證書影本.pdf", "url": "https://xxx/files/5" },
      { "id": 6, "document_id": 2, "name": "合庫薪轉戶存摺封面影本.jpg", "url": "https://xxx/files/6" }
    ],
     "reviews": [
      { "committee": "secretary", "signer": { "name": "王大華", "code": "A010", "division": "管理部" }, "result": "approved", "time": ["2024-01-15", "10:32"], "reason": "" },
      { "committee": "chairman", "signer": { "name": "林志明", "code": "A011", "division": "業務部" }, "result": "pending", "time": [], "reason": "" },
      { "committee": "finance", "signer": { "name": "陳美華", "code": "A012", "division": "財務部" }, "result": "settle", "time": [], "reason": "" }
    ]
  }
}
```

### 2.5 取消申請

`PATCH welfare/subsidy_applications/cancel/{id}`

僅狀態 `apply` 申請中可取消（尚未有任何委員動作）；取消後狀態變更為 `cancel` 已取消；僅申請人本人可以取消。前端：明細頁於 status=apply 且為本人時顯示「取消申請」鈕。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：補助申請-列表 `id` |

**Request JSON**

```json
{}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 2.6 審核

`PATCH welfare/subsidy_applications/review/{id}`

限總幹事、主委呼叫（財委、委員不審申請）。簽核依序總幹事 → 主委，前一層未審不可作業；主委對他人的 `apply` 申請不可跳關。例外：主委自己送出的申請無總幹事關，由主委直接審（章首例外規則）。

審核人判定：以 token 員編比對「審核當下」人員管理當屆名單中，目前待處理關卡對應的職位（apply → 總幹事、unreviewed → 主委）。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：補助申請-列表 `id` |
| result | string | Y | 審核結果代碼：approved 同意／fail 不同意／supplement 退回補件 |
| reason | string | N | 審核理由；result 為 fail、supplement 時必填；前端限 20 字，後端暫不限 |

**Request JSON**

```json
{ "result": "approved", "reason": "" }
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

後端副作用：總幹事同意後寄簽核通知信給當屆主委；主委同意、不同意、退回補件後寄給申請人（見 §2 章首「簽核通知信」）。

---

## 3. 項目管理

狀態值（`status`，boolean）：`true` 啟用／`false` 停用（沿用 ERP inventoryState.json `use_state`）。

**代碼定義（2026-11-04 改版）**

- 欄位型態 `fields[].type`：`text` 單行文字／`textarea` 多行文字／`date` 日期／`number` 數字。
- 申請方式 `grant_type`：`1` 自行申請／`2` 公司統一發放。
- 申請類型 `apply_type`（2026-12-03 新增）：`1` 單次申請／`2` 重複申請。只有公司統一發放（`grant_type=2`）有此欄位，必填；自行申請送 null、回 null。既有的公司統一發放項目一律補為 `1` 單次申請（維持原本「只能有一筆有效申請」的行為）。
- 發送方式 `send_mode`：`1` 固定選項／`2` 員工自選。
- 正職判斷 `regular_rule`：`date` 以日期判斷（`regular_date` 必填，到職日 ≤ 該日視為正職）／`auto` 自動判斷（到職滿 3 個月算正職，`regular_date` 為 null，算法見 9.4）。
- 發送方案（券別）`methods[]`：`type` `1` 現金／`2` 喜鴻購物金／`3` 咖啡廳兌換券／`0` 自訂（最多 5 個）。只記名稱與是否勾選，**不帶金額**。`key` 由前端產生、項目內唯一；固定 3 種用 `cash`／`voucher`／`cafe`，自訂為 `other-` 加前端產生的亂數（約 40 字元），字串最長 50 字元，後端不解析格式。
- 購物金有效期限 `voucher_start`／`voucher_end`（Y-m-d，2026-11-06 新增）：勾選喜鴻購物金（`methods` 中 `key=voucher` 且 `checked=true`）時必填，沒勾選送 null；為發放時傳給購物網的有效期限（9.6），產生名冊時存快照（9.4）。
- 方案 `plans[]`：員工實際拿到的一組券別與金額，`items[]` 每筆為 `{method_key, regular_amount, nonregular_amount}`，**金額一律存在方案項目上**，同一券別在不同方案可以是不同金額。固定選項＝唯一方案（`is_default=true`），項目為勾選的全部券別；員工自選＝福委在「方案配置」逐一設定的方案（1～10 個）。
- 非正職金額 `nonregular_amount=0`：代表非正職員工沒有此項補助。
- 補助對象一律為職工本人：已移除 `targets`（補助對象群組）、`people_type`（對象人數）、`seniority`（年資條件）、`vouchers`（發放券別）、`deadline`、`sent_at`。

**公司統一發放（`grant_type=2`）**：改走補助申請與簽核（流程見 §2 章首「公司統一發放的申請」），主委同意申請時才產生名冊（9.4），通知信由總幹事、主委在統計頁手動寄出（9.8）。項目的新增、編輯、啟用都**不會觸發發送**。

項目管理中如果有項目在補助申請中已被使用，則無法做刪除(不顯示刪除按鈕)前後端皆要製作

啟用中（`status=true`）的項目不可刪除（2026-10-14 裁示）：前端僅在 `deletable=true` 且 `status=false` 時顯示刪除鈕；後端 3.5 刪除亦須擋下。

啟用／停用規則（設計稿 2026-09-15 確認）：
- 僅 `status=true` 啟用項目會出現在補助申請的「申請項目」下拉（前端呼叫 3.1 時帶 `status=true`）；啟用／停用切換即送出，不跳確認 Dialog（2026-10-14 裁示），成功後前端以 Snackbar 提示。
- 停用不影響既有補助申請（已簽核、申請中、審核中、未核准、補件皆保留、可正常顯示），也不影響已產生的名冊與員工選擇；停用後新建立的申請不再出現此項目。
- 動態填寫欄位／檢附證明文件兩個動態區塊，前端至少保留 1 列（僅剩一列時不可刪）；空白列不送出，API 允許 `fields`／`documents` 為 0 組。

其他拍板：`fields`／`documents` 組數可為 0，有填則組內 `name`／`type` 必填（Q-20 結案）。

編輯限制（2026-12-03 改版）：
- 公司統一發放＋單次申請（`apply_type=1`）：已有有效申請（`apply`／`unreviewed`／`supplement`／`audit`／`close`，即 `fail`／`cancel` 以外）時不可編輯（`editable=false`），申請類型也不能改。該筆申請被不同意或取消後恢復可編輯。
- 公司統一發放＋重複申請（`apply_type=2`）、自行申請：有申請後仍可編輯（`editable` 恆為 true），已送出的申請保留送出當時的方案與金額快照（公司統一發放另存項目設定快照，見 §2 章首）。

**單次申請的自動停用（2026-12-03 新增）**：
- 公司統一發放＋單次申請的項目，在 2.2 建立有效申請的當下，後端把項目 `status` 改為 `false`（停用），且不寫入項目歷程（3.7）。
- 該項目仍有有效申請（`has_active_application=true`）期間，3.6 不可改為啟用（回 05「此項目已有申請，不可啟用」）。
- 申請被不同意（`fail`）或取消（`cancel`）後，`has_active_application` 回到 false、項目恢復可編輯，但 `status` 維持停用，由福委自行決定是否重新啟用。
- 前端項目管理列表：`apply_type=1` 且 `has_active_application=true` 的列整列反白，啟用開關停用不可點，點列進唯讀明細頁，不顯示刪除鈕。

### 3.1 列表

 

`GET welfare/subsidy_items`

這支api在前端同時用在項目管理的列表頁與補助項目的項目管理下拉選單與補助項目填表內容

**Request（Query Params）**

 

以下欄位如果沒有送就代表不限制的意思

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| name | string | N | 項目名稱，模糊查詢 |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |
| grant_type | number | N | 申請方式 1 自行申請／2 公司統一發放 |
| amount_start | number | N | 補助金額下限；比對項目 `regular_amount` ≥ 此金額 |
| amount_end | number | N | 補助金額上限；比對項目 `regular_amount` ≤ 此金額 |
| status | boolean | N | 狀態篩選：true 啟用／false 停用 |

已移除參數：`target_code`、`seniority_start`／`seniority_end`。

實際送出:

**`GET welfare/subsidy_items?page=1&page_size=20&name=禮金&grant_type=1&amount_start=3000&amount_end=6000&status=true`**

只想篩其中一邊區間時，另一邊整個 key 不送即可（例如只篩「6000 元以上」，只送 amount_start=6000）。

 
**Request JSON**（以 query string 傳送）

```json
{ "name": "禮金", "grant_type": 1, "amount_start": 3000, "amount_end": 6000, "status": true, "page": 1, "page_size": 20 }

```
 
**Response 欄位（data[]）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 項目 id |
| name | string | 項目名稱（最多 10 字） |
| regular_amount | number | 正職補助金額（元），大於 0 的整數 |
| nonregular_amount | number | 非正職補助金額（元），整數，可為 0（0＝非正職沒有此項補助） |
| regular_rule | string | `date`／`auto` |
| regular_date | string | 正職判斷日期（Y-m-d）；`regular_rule=auto` 時為 null |
| grant_type | number | 1 自行申請／2 公司統一發放 |
| apply_type | number／null | 申請類型：1 單次申請／2 重複申請；只有 `grant_type=2` 有值，自行申請為 null |
| send_mode | number | 1 固定選項／2 員工自選 |
| choose_start | string | 開放方案選擇起日（Y-m-d）；只有 `grant_type=2` 且 `send_mode=2` 有值，其餘 null |
| choose_end | string | 開放方案選擇迄日（Y-m-d）；同上 |
| voucher_start | string | 購物金有效期限起日（Y-m-d）；沒勾選喜鴻購物金為 null |
| voucher_end | string | 購物金有效期限迄日（Y-m-d）；同上 |
| fields | array | 動態填寫欄位定義（補助申請動態欄位來源），最多 5 個，可為空 |
| fields[].id | number | 欄位 id |
| fields[].name | string | 欄位名稱 |
| fields[].type | string | text 單行文字／textarea 多行文字／date 日期／number 數字 |
| documents | array | 檢附證明文件需求（補助申請檢附文件來源），最多 3 個，可為空 |
| documents[].id | number | 文件需求 id |
| documents[].name | string | 文件名稱 |
| methods | array | 發送方案（券別）全部列，含未勾選，供編輯頁還原 |
| methods[].key | string | 項目內唯一鍵；固定 3 種為 `cash`／`voucher`／`cafe`，自訂為 `other-` 開頭，最長 50 字元 |
| methods[].type | number | 1 現金／2 喜鴻購物金／3 咖啡廳兌換券／0 自訂 |
| methods[].name | string | 名稱；自訂可改名，最多 10 字 |
| methods[].checked | boolean | 是否勾選 |
| plans | array | 方案；固定選項為 1 個方案 |
| plans[].id | number | 方案 id（3.4 編輯時既有方案帶回此 id） |
| plans[].is_default | boolean | 是否為預設方案 |
| plans[].items | array | 方案項目，依福委設定的順序 |
| plans[].items[].method_key | string | 對應 `methods[].key` |
| plans[].items[].regular_amount | number | 此項目正職金額（元） |
| plans[].items[].nonregular_amount | number | 此項目非正職金額（元），可為 0 |
| status | boolean | 狀態：true 啟用／false 停用 |
| deletable | boolean | false 代表項目管理在補助申請中已被使用，無法做刪除(不顯示刪除按鈕) |
| editable | boolean | 可否編輯：公司統一發放＋單次申請（`apply_type=1`）項目已有有效申請（`apply`／`unreviewed`／`supplement`／`audit`／`close`，即 `fail`／`cancel` 以外）時 false；重複申請、自行申請恆為 true |
| has_active_application | boolean | 公司統一發放＋單次申請項目已有有效申請時 true；重複申請、自行申請恆為 false。供補助申請新增頁過濾，與項目管理列表反白、停用開關 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 2, "page": 1 },
  "data": [
    {
      "id": 22,
      "name": "結婚禮金",
      "regular_amount": 6000,
      "nonregular_amount": 3000,
      "regular_rule": "auto",
      "regular_date": null,
      "grant_type": 1,
      "apply_type": null,
      "send_mode": 1,
      "choose_start": null,
      "choose_end": null,
      "voucher_start": null,
      "voucher_end": null,
      "fields": [{ "id": 1, "name": "收據編號", "type": "text" }],
      "documents": [
        { "id": 1, "name": "喜帖或結婚登記影本" },
        { "id": 2, "name": "合庫薪轉戶存摺封面影本" }
      ],
      "methods": [
        { "key": "cash", "type": 1, "name": "現金", "checked": true },
        { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": false },
        { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false }
      ],
      "plans": [
        { "id": 31, "is_default": true, "items": [
          { "method_key": "cash", "regular_amount": 6000, "nonregular_amount": 3000 }
        ] }
      ],
      "status": true,
      "deletable": false,
      "editable": true,
      "has_active_application": false
    },
    {
      "id": 21,
      "name": "2026中秋禮金",
      "regular_amount": 6000,
      "nonregular_amount": 3000,
      "regular_rule": "date",
      "regular_date": "2025-12-31",
      "grant_type": 2,
      "apply_type": 1,
      "send_mode": 2,
      "choose_start": "2026-09-01",
      "choose_end": "2026-09-20",
      "voucher_start": "2026-09-01",
      "voucher_end": "2026-12-31",
      "fields": [],
      "documents": [{ "id": 1, "name": "簽呈" }],
      "methods": [
        { "key": "cash", "type": 1, "name": "現金", "checked": true },
        { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": true },
        { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false },
        { "key": "other-1", "type": 0, "name": "其他1", "checked": true }
      ],
      "plans": [
        { "id": 11, "is_default": true, "items": [
          { "method_key": "voucher", "regular_amount": 6000, "nonregular_amount": 3000 }
        ] },
        { "id": 12, "is_default": false, "items": [
          { "method_key": "voucher", "regular_amount": 4000, "nonregular_amount": 2000 },
          { "method_key": "cash", "regular_amount": 2000, "nonregular_amount": 1000 }
        ] },
        { "id": 13, "is_default": false, "items": [
          { "method_key": "other-1", "regular_amount": 6000, "nonregular_amount": 3000 }
        ] }
      ],
      "status": true,
      "deletable": true,
      "editable": true,
      "has_active_application": false
    }
  ]
}
```

### 3.2 新增

`POST welfare/subsidy_items`

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| name | string | Y | 項目名稱，10 字內 |
| regular_amount | number | Y | 正職補助金額，大於 0 的整數 |
| nonregular_amount | number | Y | 非正職補助金額，整數，可為 0 |
| regular_rule | string | Y | `date`／`auto` |
| regular_date | string | 見說明 | `regular_rule=date` 時必填；`auto` 送 null |
| grant_type | number | Y | 1 自行申請／2 公司統一發放 |
| apply_type | number／null | 見說明 | 申請類型：1 單次申請／2 重複申請。`grant_type=2` 必填；自行申請送 null（2026-12-03 新增） |
| send_mode | number | Y | 1 固定選項／2 員工自選 |
| choose_start | string | 見說明 | 開放方案選擇起日。`grant_type=2` 且 `send_mode=2` 必填；其餘送 null |
| choose_end | string | 見說明 | 開放方案選擇迄日。同上，且迄日不早於今天 |
| voucher_start | string | 見說明 | 購物金有效期限起日。勾選喜鴻購物金時必填；沒勾選送 null |
| voucher_end | string | 見說明 | 購物金有效期限迄日。同上，且迄日不早於起日、不早於今天 |
| fields | array | N | 動態填寫欄位，最多 5 組 |
| fields[].name | string | Y | 欄位名稱 |
| fields[].type | string | Y | text 單行文字／textarea 多行文字／date 日期／number 數字 |
| documents | array | N | 檢附證明文件需求，最多 3 組 |
| documents[].name | string | Y | 文件名稱 |
| methods | array | Y | 發送方案全部列（含未勾選）都送，供編輯頁還原；**不帶金額** |
| methods[].key | string | Y | 項目內唯一鍵；固定 3 種為 `cash`／`voucher`／`cafe`，自訂由前端產生（`other-` 開頭，最長 50 字元）；編輯時前端沿用原 key |
| methods[].type | number | Y | 1 現金／2 喜鴻購物金／3 咖啡廳兌換券／0 自訂 |
| methods[].name | string | Y | 名稱；自訂最多 10 字，勾選時必填 |
| methods[].checked | boolean | Y | 是否勾選 |
| plans | array | Y | 固定選項送 1 個方案（項目＝勾選的全部券別與其金額，`is_default=true`）；員工自選送 1～10 個方案 |
| plans[].id | number | Y | 新增一律送 0（編輯見 3.4） |
| plans[].is_default | boolean | Y | 是否預設；固定選項（不論申請方式）唯一方案為 true；公司統一發放＋員工自選恰有 1 個 true；自行申請＋員工自選一律 false |
| plans[].items | array | Y | 方案項目，至少 1 筆，依顯示順序 |
| plans[].items[].method_key | string | Y | 須為已勾選的 `methods[].key`，同一方案內不可重複 |
| plans[].items[].regular_amount | number | Y | 大於 0 的整數 |
| plans[].items[].nonregular_amount | number | Y | 整數，可為 0 |
| status | boolean | Y | 狀態：true 啟用／false 停用 |

**後端驗證（錯誤 code 01，key 為欄位路徑）**

| 條件 | 錯誤 |
|---|---|
| `regular_amount` 未填或 ≤ 0 | 欄位錯誤 |
| `nonregular_amount` 未填（可為 0） | 欄位錯誤 |
| `regular_rule=date` 但 `regular_date` 未填 | 欄位錯誤 |
| 沒有勾選任何發送方案 | 「請至少勾選一種發送方案」 |
| 勾選的自訂發送方案未命名 | 該欄錯誤 |
| `methods[].key` 空白、超過 50 字元，或項目內重複 | 欄位錯誤 |
| 方案項目：`method_key` 不是已勾選的券別、同方案重複，或金額不合法（正職須 > 0；非正職可為 0） | 該欄錯誤 |
| 固定選項：不是恰好 1 個方案，或方案項目與勾選的券別不一致 | 欄位錯誤 |
| 固定選項：方案正職合計 ≠ `regular_amount`，或非正職合計 ≠ `nonregular_amount` | 「發送方案金額總和需與補助金額一致」 |
| 員工自選：沒有方案，或超過 10 個 | 「請至少新增一個方案」／欄位錯誤 |
| 員工自選：任一方案的 `items` 正職合計 ≠ `regular_amount`，或非正職合計 ≠ `nonregular_amount` | 「每個方案的合計需等於補助金額」 |
| 公司統一發放＋員工自選：沒有恰好 1 個 `is_default=true` | 「請設定預設方案」 |
| 公司統一發放＋員工自選：`choose_start`／`choose_end` 未填，或迄日早於今天 | 欄位錯誤 |
| 公司統一發放：`apply_type` 未填或不是 1／2 | 欄位錯誤（`{"apply_type": ["請選擇申請類型"]}`） |
| 勾選喜鴻購物金但 `voucher_start`／`voucher_end` 未填，或迄日早於起日、早於今天 | 欄位錯誤 |

**Request JSON（自行申請＋固定選項）**

```json
{
  "name": "結婚禮金",
  "regular_amount": 6000,
  "nonregular_amount": 3000,
  "regular_rule": "auto",
  "regular_date": null,
  "grant_type": 1,
  "send_mode": 1,
  "choose_start": null,
  "choose_end": null,
  "voucher_start": null,
  "voucher_end": null,
  "fields": [{ "name": "結婚日期", "type": "date" }],
  "documents": [{ "name": "喜帖或結婚登記影本" }],
  "methods": [
    { "key": "cash", "type": 1, "name": "現金", "checked": true },
    { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": false },
    { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false }
  ],
  "plans": [
    { "id": 0, "is_default": true, "items": [
      { "method_key": "cash", "regular_amount": 6000, "nonregular_amount": 3000 }
    ] }
  ],
  "status": true
}
```

**Request JSON（公司統一發放＋員工自選）**

```json
{
  "name": "2026中秋禮金",
  "regular_amount": 6000,
  "nonregular_amount": 3000,
  "regular_rule": "date",
  "regular_date": "2025-12-31",
  "grant_type": 2,
  "apply_type": 1,
  "send_mode": 2,
  "choose_start": "2026-09-01",
  "choose_end": "2026-09-20",
  "voucher_start": "2026-09-01",
  "voucher_end": "2026-12-31",
  "fields": [],
  "documents": [{ "name": "簽呈" }],
  "methods": [
    { "key": "cash", "type": 1, "name": "現金", "checked": true },
    { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": true },
    { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false },
    { "key": "other-a1b2", "type": 0, "name": "其他1", "checked": true }
  ],
  "plans": [
    { "id": 0, "is_default": true, "items": [
      { "method_key": "voucher", "regular_amount": 6000, "nonregular_amount": 3000 }
    ] },
    { "id": 0, "is_default": false, "items": [
      { "method_key": "cash", "regular_amount": 2000, "nonregular_amount": 1000 },
      { "method_key": "other-a1b2", "regular_amount": 4000, "nonregular_amount": 2000 }
    ] }
  ],
  "status": true
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之項目 id |

新增不觸發任何發送；發送只發生在主委同意公司統一發放申請時（9.4）。新增成功時寫入一筆項目歷程「新增項目」（3.7）。

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 21 } }
```

### 3.3 明細

`GET welfare/subsidy_items/detail?id={id}`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 項目 id。來源：項目管理-列表 `id` |

**Request JSON**（以 query string 傳送）

```json
{ "id": 21 }
```

**Response 欄位**：與 3.1 單筆相同（含 `deletable`、`editable`、`has_active_application`）。前端編輯頁在 `editable=false` 時顯示「此項目已有有效申請，不可修改」且不提供儲存。

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "id": 21,
    "name": "2026中秋禮金",
    "regular_amount": 6000,
    "nonregular_amount": 3000,
    "regular_rule": "date",
    "regular_date": "2025-12-31",
    "grant_type": 2,
    "apply_type": 1,
    "send_mode": 2,
    "choose_start": "2026-09-01",
    "choose_end": "2026-09-20",
    "voucher_start": "2026-09-01",
    "voucher_end": "2026-12-31",
    "fields": [],
    "documents": [{ "id": 1, "name": "簽呈" }],
    "methods": [
      { "key": "cash", "type": 1, "name": "現金", "checked": true },
      { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": true },
      { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false }
    ],
    "plans": [
      { "id": 11, "is_default": true, "items": [
        { "method_key": "voucher", "regular_amount": 6000, "nonregular_amount": 3000 }
      ] },
      { "id": 12, "is_default": false, "items": [
        { "method_key": "voucher", "regular_amount": 4000, "nonregular_amount": 2000 },
        { "method_key": "cash", "regular_amount": 2000, "nonregular_amount": 1000 }
      ] }
    ],
    "status": true,
    "deletable": true,
    "editable": true,
    "has_active_application": false
  }
}
```

### 3.4 編輯

`PUT welfare/subsidy_items/{id}`

**Request**：同 3.2，差異如下：

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：項目管理-列表 `id` |
| fields[].id | number | Y | 既有欄位帶原 id，新增帶 0；未帶入之既有欄位視同刪除 |
| documents[].id | number | Y | 既有需求帶原 id，新增帶 0；未帶入之既有需求視同刪除 |
| plans[].id | number | Y | 既有方案帶回原 id（員工已選的 `plan_id` 才不會失效）；新方案送 0；未帶入的既有方案視同刪除 |

- 方案項目 `plans[].items` 整批覆寫，不需項目 id。
- 驗證規則同 3.2。
- `editable=false`（公司統一發放＋單次申請項目已有有效申請）時，編輯回 `{ "code": "05", "msg": "此項目已有申請，不可編輯" }`。啟用／停用請改用 3.6。
- 重複申請、自行申請項目有申請後仍可編輯；已送出的申請保留送出當時的快照，不受影響。
- 編輯成功時，依 3.7「異動文字規則」逐項寫入項目歷程；沒有任何欄位改變時不寫。

**Request JSON**

```json
{
  "name": "2026中秋禮金",
  "regular_amount": 6000,
  "nonregular_amount": 3000,
  "regular_rule": "date",
  "regular_date": "2025-12-31",
  "grant_type": 2,
  "apply_type": 1,
  "send_mode": 2,
  "choose_start": "2026-09-01",
  "choose_end": "2026-09-20",
  "voucher_start": "2026-09-01",
  "voucher_end": "2026-12-31",
  "fields": [],
  "documents": [{ "id": 1, "name": "簽呈" }],
  "methods": [
    { "key": "cash", "type": 1, "name": "現金", "checked": true },
    { "key": "voucher", "type": 2, "name": "喜鴻購物金", "checked": true },
    { "key": "cafe", "type": 3, "name": "咖啡廳兌換券", "checked": false }
  ],
  "plans": [
    { "id": 11, "is_default": true, "items": [
      { "method_key": "voucher", "regular_amount": 6000, "nonregular_amount": 3000 }
    ] },
    { "id": 0, "is_default": false, "items": [
      { "method_key": "cash", "regular_amount": 6000, "nonregular_amount": 3000 }
    ] }
  ],
  "status": true
}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 3.5 刪除

`DELETE welfare/subsidy_items/{id}`

已被補助申請使用（`deletable=false`），或啟用中（`status=true`）之項目不可刪除（回 code 05／10）。已被申請使用時回 `{ "code": "05", "msg": "此項目已被申請使用，不可刪除" }`。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：項目管理-列表 `id` |

無 Body。範例：`DELETE welfare/subsidy_items/1`

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 3.6 狀態變更（啟用／停用）

`PATCH welfare/subsidy_items/{id}`

只改 `status`，切換即送出，不跳確認 Dialog。**不觸發任何發送**。停用只影響能否再新增申請，不影響已產生的名冊與員工選擇（公司統一發放）或已送出的申請（自行申請）。不寫入項目歷程（3.7）。

公司統一發放＋單次申請的項目仍有有效申請（`has_active_application=true`）時，改為啟用回 `{ "code": "05", "msg": "此項目已有申請，不可啟用" }`（§3「單次申請的自動停用」）。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：項目管理-列表 `id` |
| status | boolean | Y | true 啟用／false 停用 |

**Request JSON**

```json
{ "status": false }
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 3.7 項目歷程（2026-12-03 新增）

`GET welfare/subsidy_items/logs`

單一項目的修改紀錄，前端入口為項目管理的編輯頁、唯讀明細頁上方「歷程」切換鈕，路由 `/welfareCommittee/WC-management/WC-items/history/{項目 id}`。

**權限**：比照項目管理，限當屆福委或持有選單權限 10-3；都不符合回 `{ "code": "05", "msg": "僅限當屆福委查看" }`。

**寫入時機**（後端在寫入成功時產生，前端只負責顯示）：
- 3.2 新增：寫一筆，`content`＝「新增項目」。
- 3.4 編輯：依下方「異動文字規則」，**每一個異動寫一筆**，同一次儲存的多筆 `created_at`、`modifier` 相同；沒有任何欄位改變時不寫。
- 3.5 刪除、3.6 啟用／停用、單次申請的自動停用：**不寫**。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| item_id | number | Y | 項目 id。來源：項目管理-列表 `id` |
| keyword | string | N | 搜尋，模糊比對「項目名稱」（`item_name`）或「最後修改人」姓名、員編 |
| date_start | string | N | 修改日期（起），Y-m-d，含當天 |
| date_end | string | N | 修改日期（迄），Y-m-d，含當天 |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |

排序：`created_at` 新到舊；同一時間的多筆依寫入順序（先寫的在前）。

**Request JSON**（以 query string 傳送）

```json
{ "item_id": 21, "keyword": "林志明", "date_start": "2026-06-01", "date_end": "2026-06-30", "page": 1, "page_size": 20 }
```

**Response 欄位（data[]）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 歷程 id |
| created_at | array | 修改時間 `["Y-m-d", "H:i"]` |
| item_name | string | 修改當下的項目名稱（快照；本次有改名時為改後的名稱） |
| modifier | object | 修改人 `{code 員編, name 姓名, division 部門}` |
| content | string | 異動記錄文字，依下方規則由後端產生 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 4, "page": 1 },
  "data": [
    { "id": 4, "created_at": ["2026-06-30", "16:30"], "item_name": "中秋禮金2026", "modifier": { "code": "A011", "name": "林志明", "division": "業務部" }, "content": "刪除動態欄位「收據編號」" },
    { "id": 3, "created_at": ["2026-06-30", "15:20"], "item_name": "中秋禮金2026", "modifier": { "code": "A011", "name": "林志明", "division": "業務部" }, "content": "申請方式從「公司統一發放」改為「自行申請」" },
    { "id": 2, "created_at": ["2026-06-30", "15:20"], "item_name": "中秋禮金2026", "modifier": { "code": "A011", "name": "林志明", "division": "業務部" }, "content": "方案1「喜鴻購物金＋現金」新增「現金」" },
    { "id": 1, "created_at": ["2026-06-30", "15:00"], "item_name": "中秋禮金2026", "modifier": { "code": "A011", "name": "林志明", "division": "業務部" }, "content": "新增項目" }
  ]
}
```

**異動文字規則**（2026-12-04 依後端實作定案）

值的格式：金額加千分位（6,000）；日期 Y/m/d；日期區間「Y/m/d～Y/m/d」；選項用畫面上的中文（自行申請、公司統一發放、單次申請、重複申請、固定選項、員工自選、系統自動判斷、依指定日期；欄位類型為單行文字、多行文字、日期、數字）。單一值的欄位：原本有值寫「{欄位}從「{舊值}」改為「{新值}」」，原本沒有值（null 或空白）寫「{欄位}改為「{新值}」」。

| 區塊 | 異動 | 文字 |
|---|---|---|
| 項目名稱 | 改名 | 項目名稱從「{舊名稱}」改為「{新名稱}」 |
| 補助對象與金額 | 正職、非正職金額 | 正職補助金額從「200」改為「6,000」／非正職補助金額從「100」改為「3,000」 |
| 動態填寫欄位設定 | 新增欄位 | 新增動態欄位「{欄位名稱}」（{類型}） |
| | 刪除欄位 | 刪除動態欄位「{欄位名稱}」 |
| | 改欄位名稱 | 動態欄位「{原名稱}」名稱改為「{新名稱}」 |
| | 改欄位類型 | 動態欄位「{欄位名稱}」類型改為「{類型}」 |
| 檢附證明文件 | 新增 | 新增文件需求「{文件名稱}」 |
| | 刪除 | 刪除文件需求「{文件名稱}」 |
| | 改名 | 文件需求「{原名稱}」名稱改為「{新名稱}」 |
| 正職判斷日期 | 切換判斷方式 | 正職判斷方式從「系統自動判斷」改為「依指定日期」（反向亦同） |
| | 日期 | 正職判斷日期改為「2026/12/31」（原本沒有日期）／正職判斷日期從「2026/12/31」改為「2027/01/31」；切回系統自動判斷時另寫一筆「正職判斷日期從「2026/12/31」改為「」」 |
| 申請方式 | 切換 | 申請方式從「公司統一發放」改為「自行申請」 |
| 申請類型 | 切換 | 申請類型從「單次申請」改為「重複申請」 |
| 發送方式 | 切換 | 發送方式從「固定選項」改為「員工自選」 |
| | 開放方案選擇日期 | 開放選擇期間從「2026/12/04～2026/12/31」改為「2026/12/05～2026/12/30」 |
| 發送方案 | 勾選／取消勾選 | 勾選「喜鴻購物金」／取消勾選「現金」 |
| | 新增自訂券別 | 新增自訂發送方案「{名稱}」 |
| | 刪除自訂券別 | 刪除自訂發送方案「{名稱}」 |
| | 自訂券別改名 | 發送方案「{原名稱}」名稱改為「{新名稱}」 |
| | 購物金有效期限 | 購物金有效期限改為「2026/12/04～2026/12/31」（原本沒有）／購物金有效期限從「2026/12/04～2026/12/31」改為「2026/12/05～2026/12/31」 |
| 方案配置 | 新增方案 | 新增方案{N}「{方案名稱}」 |
| | 刪除方案 | 刪除方案{N}「{方案名稱}」 |
| | 設為預設／取消預設 | 方案{N}「{方案名稱}」設為預設方案／方案{N}「{方案名稱}」取消預設方案 |
| | 方案內新增券別 | 方案{N}「{方案名稱}」新增「{券別名稱}」 |
| | 方案內刪除券別 | 方案{N}「{方案名稱}」刪除「{券別名稱}」 |
| | 方案內改券別 | 方案{N}「{方案名稱}」券別從「{原券別}」改為「{新券別}」 |
| | 方案內改金額 | 方案{N}「{方案名稱}」的「{券別名稱}」正職金額從「4,000」改為「6,000」／非正職金額從「2,000」改為「3,000」 |

- {N}：方案的順序（第幾個方案）；刪除時為編輯前的順序。以 `plans[].id` 比對同一個方案（新方案 id 為 0）。
- {方案名稱}：方案內各券別名稱依順序以「＋」串接，為**編輯後**的內容（刪除方案時為刪除前的內容）。例如方案 1 原本是「現金＋咖啡廳兌換券」、本次刪掉咖啡廳兌換券，寫「方案1「現金」刪除「咖啡廳兌換券」」。
- 動態填寫欄位、檢附證明文件以 `id` 比對同一列（新列 id 為 0）；發送方案以 `methods[].key` 比對。
- 切換申請方式時，連帶設定或清空的申請類型、開放選擇期間不另寫；方案預設的變動照常寫（例如改成自行申請時另寫「方案2「咖啡廳兌換券」取消預設方案」）。從固定選項切換為員工自選時，同時設定的開放選擇期間也不另寫。
- 同一次儲存寫入的多筆依上表區塊順序排列（項目名稱 → 金額 → 動態欄位 → 檢附文件 → 正職判斷 → 申請類型／申請方式 → 發送方式 → 發送方案 → 方案配置）。

---

## 4. 募獎

開放狀態（`status`）：boolean，true 開放／false 未開放。
- 新增的募獎預設 false；新增欄位前已存在的募獎一律補為 false。
- 可同時開放多個募獎。
- 開放中的募獎會出現在全員可見的「募獎」列表，一般員工可對其新增獎項，並查看／編輯／刪除自己新增的獎項，看不到他人獎項與排獎。
- 本章與 §5、§6 的「一般員工」＝非當屆總幹事、主委，且未持有選單權限 10-3（含委員、財委，見章首「後台權限」）；當屆總幹事、主委與持有 10-3 者可看到未開放的募獎與所有人的獎項。

開放期間（`open_date_start`／`open_date_end`）：Y-m-d 日期字串。
- 新增、編輯募獎時必填；迄日不可早於起日，違反回 01。
- 僅顯示給使用者參考，不做任何功能限制；能否提報獎項一律以開放狀態 `status` 為準（開放期間外仍可提報、期間內但 status=false 則不可）。
- 新增欄位前已存在的募獎為 null，前端顯示「-」。

### 4.1 列表

`GET welfare/raffles`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| no | string | N | 編號，模糊查詢 |
| create_date_start | string | N | 新增日期（起） |
| create_date_end | string | N | 新增日期（迄） |
| status | boolean | N | 開放狀態：true 只回開放中、false 只回未開放、不帶回全部。一般員工呼叫時後端一律只回 true 的資料（不論有沒有帶） |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |

**Request JSON**（以 query string 傳送）

```json
{ "no": "WC-", "create_date_start": "2025-11-01", "create_date_end": "2025-11-30", "status": true, "page": 1, "page_size": 20 }
```

**Response 欄位（data[]）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 募獎 id |
| no | string | 編號 |
| name | string | 名稱 |
| status | boolean | 開放狀態：true 開放／false 未開放 |
| open_date_start | string | 開放期間（起），Y-m-d；未設定為 null |
| open_date_end | string | 開放期間（迄），Y-m-d；未設定為 null |
| creator | object | 建立 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}`；從未編輯過回 `{}`，前端顯示「-」 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": [
    {
      "id": 1,
      "no": "WC-PR-001",
      "name": "2024 尾牙募獎",
      "status": true,
      "open_date_start": "2025-11-01",
      "open_date_end": "2025-11-30",
      "creator": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
      "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] }
    }
  ]
}
```

### 4.2 新增

`POST welfare/raffles`

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| name | string | Y | 募獎名稱 |
| open_date_start | string | Y | 開放期間（起），Y-m-d |
| open_date_end | string | Y | 開放期間（迄），Y-m-d；不可早於起日，違反回 01 |

**Request JSON**

```json
{ "name": "2024 尾牙募獎", "open_date_start": "2025-11-01", "open_date_end": "2025-11-30" }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之募獎 id |
| no | string | 系統產生編號 |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 1, "no": "WC-PR-001" } }
```

### 4.3 編輯

`PUT welfare/raffles/{id}`

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：募獎-列表 `id` |
| name | string | Y | 募獎名稱 |
| open_date_start | string | Y | 開放期間（起），Y-m-d |
| open_date_end | string | Y | 開放期間（迄），Y-m-d；不可早於起日，違反回 01 |

**Request JSON**

```json
{ "name": "2024 尾牙募獎", "open_date_start": "2025-11-01", "open_date_end": "2025-11-30" }
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 4.4 刪除

`DELETE welfare/raffles/{id}`

已有獎項或排獎資料時不可刪除（回 code 05／10）。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：募獎-列表 `id` |

無 Body。範例：`DELETE welfare/raffles/1`

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```
### 4.5 開放狀態變更

`PATCH welfare/raffles/{id}`

切換即送出，不跳確認 Dialog。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：募獎-列表 `id` |
| status | boolean | Y | true 開放／false 未開放 |

**Request JSON**

```json
{ "status": true }
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

---

## 5. 獎項清單（父層為募獎）

獎項類型（`type`）一律以英文代碼字串傳遞：

| 代碼 | 名稱 |
|---|---|
| cash | 現金 |
| voucher | 禮券 |
| goods | 禮品 |
| flight | 機票 |
| hotel | 住宿券 |
| coupon | 抵用券 |

- 新增、編輯獎項時 `type` 必填，只接受上表 6 個代碼，其他值回 01。
- 新增欄位前已存在的獎項，`type` 一律補為 `goods`（禮品），之後列表不會回 null。
- 用途：排獎頁「自動排獎」由前端依使用者勾選的類型挑選參與湊組的獎項；後端只負責存取，不需依類型做任何計算。

一般員工（非當屆總幹事、主委，且未持有選單權限 10-3；含委員、財委）的權限；當屆總幹事、主委與持有 10-3 者不套用以下限制：
- 後端於新增獎項時依 token 記錄新增者（不回傳），用來判斷一般員工能否查看／編輯／刪除該獎項。
- 只能操作開放中（status=true）的募獎；未開放時 5.1～5.4 一律回 05「此募獎未開放」。
- 5.1 只回自己新增的獎項（不論有沒有帶 `mine`）；5.3／5.4 只能改／刪自己新增的，否則回 05「僅能修改自己提供的獎項」。

刪除與數量調整（福委與一般員工相同）：
- 已排入獎別的獎項可以直接刪除，後端一併從所有獎別的組合移除該獎項。
- 編輯時數量可以小於已排入的數量，後端自動從獎別移除多出來的件數：從排獎列表順序最後的獎別、該獎別最後一組開始往前移除。
- 移除後若某一組變成空的，該組一併刪除。

簽收（2026-12-17 新增）：
- 每筆獎項有簽收狀態 `signed`（未簽收 false／已簽收 true），舊資料一律為 false。
- 簽收、取消簽收用 5.6，只開放當屆總幹事、主委或持有 10-3，不論募獎是否開放。
- 簽收時後端依 token 記錄簽收人與當下時間（`signer`）；取消簽收時 `signer` 清為 null。
- 簽收歷程（2026-12-18 新增）：5.6 每次成功（簽收、取消簽收）都寫一筆歷程，5.5 以 `sign_logs` 回傳，供明細頁「歷程」卡顯示；不提供修改、刪除歷程的 API。
  - 每筆記錄操作人（依 token）、操作時間、動作（簽收／取消簽收），以及操作人在操作當下的當屆身分 `committee`：依人員管理「當屆」（任期含操作日）名單判定，secretary 總幹事／chairman 主委／finance 財委／member 委員；不在當屆名單（只持有 10-3）為 null。身分寫入當下即固定，之後人員管理換屆或改名單不影響既有歷程。
  - 新增本欄位前已簽收的獎項，後端補一筆簽收歷程：操作人、時間取目前的 `signer`，`committee` 依 `signer.date` 當日的當屆名單判定。未簽收的舊獎項不補。
  - 5.3 編輯、5.4 刪除不寫歷程；獎項刪除時歷程一併刪除。
- 已簽收的獎項不論身分一律不可刪除：5.4 回 05「此獎項已簽收，不可刪除」，要刪除須先取消簽收。
- 已簽收的獎項只有當屆總幹事、主委或持有 10-3 可以編輯（福委收到獎項後更正品項等資料）；其他人（提供獎項的一般員工）5.3 回 05「此獎項已簽收，不可修改」。編輯不會改變 `signed`、`signer`。
- 簽收不影響排獎：已簽收、未簽收的獎項都可以排入獎別。

### 5.1 列表

`GET welfare/raffle_prizes`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| no | string | N | 編號，模糊查詢 |
| department_id | number | N | 部門 id。來源：現有部門元件 |
| mine | boolean | N | true 只回自己新增的獎項；一般員工呼叫時後端一律視為 true |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |

**Request JSON**（以 query string 傳送）

```json
{ "raffle_id": 1, "no": "WC-", "department_id": 0, "page": 1, "page_size": 20 }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| raffle | object | 父層募獎資訊 |
| raffle.id | number | 募獎 id |
| raffle.no | string | 募獎編號 |
| raffle.name | string | 募獎名稱 |
| raffle.creator | object | 建立 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| raffle.updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| raffle.total_quantity | number | 總數量（系統計算）：一般呼叫為該募獎全部獎項 `quantity` 加總；帶 `mine=true` 或一般員工呼叫時，為自己新增獎項的 `quantity` 加總 |
| rows | array | 獎項清單 |
| rows[].id | number | 獎項 id |
| rows[].no | string | 編號 |
| rows[].item | string | 品項 |
| rows[].type | string | 類型：cash 現金／voucher 禮券／goods 禮品／flight 機票／hotel 住宿券／coupon 抵用券（見 §5 章首） |
| rows[].quantity | number | 數量 |
| rows[].price | number | 單價 |
| rows[].currency | string | 幣別代碼（ERP 幣別主檔，如 TWD） |
| rows[].price_twd | number | 台幣單價；外幣依歷史匯率表換算 |
| rows[].department | object | 部門；未指定時為 null |
| rows[].department.id | number | 部門 id |
| rows[].department.name | string | 部門名稱 |
| rows[].vendor | string | 提供廠商 |
| rows[].note | string | 備註 |
| rows[].signed | boolean | 是否已簽收（見 §5 章首「簽收」） |
| rows[].signer | object | 簽收人 `{name 姓名, code 員編, division 部門, date 日期時間}`，`date` 即簽收時間；未簽收時為 null |
| rows[].creator | object | 提報人（新增此獎項的人）`{name 姓名, code 員編, division 部門, date 日期時間}`，`date` 為新增時間 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": {
    "raffle": {
      "id": 1,
      "no": "WC-PR-001",
      "name": "2024 尾牙募獎",
      "creator": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
      "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
      "total_quantity": 17
    },
    "rows": [
        {
        "id": 1,
        "no": "WC-PR-001-01",
        "item": "藍牙耳機",
        "type": "goods",
        "quantity": 2,
        "price": 1200,
        "price_twd": 1200,
        "currency": "TWD",
        "department": { "id": 18, "name": "資訊部" },
        "vendor": "德霖科技",
        "note": "",
        "signed": true,
        "signer": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-12-17", "10:20"] },
        "creator": { "name": "喜大鴻", "code": "E0101", "division": "資訊部", "date": ["2026-12-01", "09:30"] }
        }
    ]
  }
}
```

### 5.2 新增

`POST welfare/raffle_prizes`

一般員工可呼叫，限開放中的募獎（見 §5 章首）。

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| item | string | Y | 品項 |
| type | string | Y | 類型：cash 現金／voucher 禮券／goods 禮品／flight 機票／hotel 住宿券／coupon 抵用券（見 §5 章首）；其他值回 01 |
| quantity | number | N | 數量，預設 1 |
| price | number | N | 單價 |
| currency | string | N | 幣別代碼，選項沿用 ERP 幣別主檔，預設 TWD（Q-02 結案）※ 目前暫時沿用集團 ERP 舊幣別 API `accounting/currency`，代碼以其 `func_name` 為準（台幣 NTD、日幣 JYE、歐元 EUD；舊代碼 TWD 仍可存）；之後改用新幣別主檔時再更新 |
| department | object | N | 部門；不指定時傳 null。來源：現有部門元件 |
| department.id | number | Y | 部門 id |
| department.name | string | Y | 部門名稱 |
| vendor | string | N | 提供廠商 |
| note | string | N | 備註，100 字內 |

**Request JSON**

```json
{
  "raffle_id": 1,
  "item": "藍牙耳機",
  "type": "goods",
  "quantity": 2,
  "price": 1200,
  "currency": "TWD",
  "department": { "id": 18, "name": "資訊部" },
  "vendor": "德霖科技",
  "note": ""
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之獎項 id |
| no | string | 系統產生編號 |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 1, "no": "WC-PR-001-01" } }
```

### 5.3 編輯

`PUT welfare/raffle_prizes/{id}`

路由帶子層獎項 id，父層 raffle_id 寫在 Body。

已簽收（`signed=true`）的獎項只有當屆總幹事、主委或持有 10-3 可以編輯，其他人回 `{ "code": "05", "msg": "此獎項已簽收，不可修改" }`（§5 章首）；編輯不會改變 `signed`、`signer`。

獎項已被排獎引用（已放入任一獎別的組合）時：
- 可修改品項、類型、單價、幣別、部門、廠商、備註；單價變動後，排獎列表的 `price_twd` 依新單價即時換算；類型變動不影響已排入的組合。
- `quantity` 小於已排入數量時，後端自動從獎別移除多出來的件數（規則見 §5 章首），不再回 05。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：獎項清單-列表 `rows[].id` |
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| item | string | Y | 品項 |
| type | string | Y | 類型：cash 現金／voucher 禮券／goods 禮品／flight 機票／hotel 住宿券／coupon 抵用券（見 §5 章首）；其他值回 01 |
| quantity | number | N | 數量 |
| price | number | N | 單價 |
| currency | string | N | 幣別代碼，選項沿用 ERP 幣別主檔，預設 TWD（Q-02 結案）※ 目前暫時沿用集團 ERP 舊幣別 API `accounting/currency`，代碼以其 `func_name` 為準（台幣 NTD、日幣 JYE、歐元 EUD；舊代碼 TWD 仍可存）；之後改用新幣別主檔時再更新 |
| department | object | N | 部門；不指定時傳 null。來源：現有部門元件 |
| department.id | number | Y | 部門 id |
| department.name | string | Y | 部門名稱 |
| vendor | string | N | 提供廠商 |
| note | string | N | 備註，100 字內 |

**Request JSON**

```json
{
  "raffle_id": 1,
  "item": "藍牙耳機",
  "type": "goods",
  "quantity": 1,
  "price": 1000,
  "currency": "TWD",
  "department": { "id": 18, "name": "資訊部" },
  "vendor": "德霖科技",
  "note": ""
}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 5.4 刪除

`DELETE welfare/raffle_prizes/{id}`

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：獎項清單-列表 `rows[].id` |

無 Body。範例：`DELETE welfare/raffle_prizes/1`

獎項已被排獎引用時仍可刪除，後端一併從所有獎別的組合移除（規則見 §5 章首）。

已簽收（`signed=true`）的獎項不論身分一律回 `{ "code": "05", "msg": "此獎項已簽收，不可刪除" }`（§5 章首）。

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 5.5 單筆明細

`GET welfare/raffle_prizes/detail`

權限同 §5 章首：一般員工只能查看自己新增、且募獎開放中的獎項；未開放回 05「此募獎未開放」，不是自己新增的回 05「僅能查看自己提供的獎項」。查無資料回 05「查無此獎項」。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 獎項 id。來源：獎項清單-列表 `rows[].id` |

範例：`GET welfare/raffle_prizes/detail?id=1`

**Response 欄位（data）**

欄位同 5.1 `rows[]`（含 `signed`、`signer`、`creator`），另加：

| 欄位 | 型態 | 說明 |
|---|---|---|
| raffle | object | 父層募獎 `{id, no, name}` |
| sign_logs | array | 簽收歷程（規則見 §5 章首「簽收歷程」），依操作時間新到舊排序；沒有紀錄時回 `[]`。一般員工查看自己的獎項時一樣回傳 |
| sign_logs[].id | number | 歷程 id |
| sign_logs[].signed | boolean | 動作：true 簽收／false 取消簽收 |
| sign_logs[].committee | string | 操作人在操作當下的當屆身分：secretary 總幹事／chairman 主委／finance 財委／member 委員；不在當屆名單（只持有 10-3）為 null |
| sign_logs[].signer | object | 操作人 `{name 姓名, code 員編, division 部門, date 日期時間}`，`date` 即操作時間 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "id": 1,
    "no": "WC-PR-001-01",
    "item": "藍牙耳機",
    "type": "goods",
    "quantity": 2,
    "price": 1200,
    "price_twd": 1200,
    "currency": "TWD",
    "department": { "id": 18, "name": "資訊部" },
    "vendor": "德霖科技",
    "note": "",
    "signed": false,
    "signer": null,
    "creator": { "name": "喜大鴻", "code": "E0101", "division": "資訊部", "date": ["2026-12-01", "09:30"] },
    "raffle": { "id": 1, "no": "WC-PR-001", "name": "2024 尾牙募獎" },
    "sign_logs": [
      { "id": 3, "signed": false, "committee": "secretary", "signer": { "name": "王大華", "code": "A010", "division": "管理部", "date": ["2026-12-18", "15:33"] } },
      { "id": 2, "signed": true, "committee": "chairman", "signer": { "name": "林志明", "code": "A011", "division": "業務部", "date": ["2026-12-18", "10:00"] } },
      { "id": 1, "signed": false, "committee": null, "signer": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-12-17", "09:30"] } }
    ]
  }
}
```

### 5.6 簽收／取消簽收

`PATCH welfare/raffle_prizes/sign/{id}`

只開放當屆總幹事、主委或持有選單權限 10-3（不論募獎是否開放），其他人回 05「僅限總幹事、主委操作」。查無資料回 05「查無此獎項」。

狀態已相同時回 05（避免兩人同時操作）：已簽收再送 `signed=true` 回「此獎項已簽收」；未簽收再送 `signed=false` 回「此獎項尚未簽收」。

成功時寫入一筆簽收歷程（§5 章首「簽收歷程」，5.5 `sign_logs`）；回 05 時不寫。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：獎項清單-列表 `rows[].id` |
| signed | boolean | Y | true 簽收；false 取消簽收 |

**Request JSON**

```json
{ "signed": true }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| signed | boolean | 更新後的簽收狀態 |
| signer | object | 簽收人 `{name, code, division, date}`；取消簽收後為 null |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "signed": true,
    "signer": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-12-17", "10:20"] }
  }
}
```

---

## 6. 排獎（父層為募獎）

以「獎別」為單位設定得獎組合；每獎別可設多組品項組合，品項來源為獎項清單。
自動排獎依 2026-10-02 決議改為：使用者為每個獎別設定「組合價值」（`value`，目標金額）與「組數」（`group_count`），按下自動排獎後由**前端一次計算所有獎別的組合**，再以 6.5 批次儲存；後端不實作湊組演算法。各組實際價值可超過組合價值但盡量接近；獎項不足時少排幾組並提示使用者。手動編輯單一獎別仍用 6.3。
價值一律以台幣計算：外幣獎項由後端依歷史匯率表換算為台幣後回傳（`price_twd`），前端只顯示台幣。

### 6.1 列表

`GET welfare/raffle_draws`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |

**Request JSON**（以 query string 傳送）

```json
{ "raffle_id": 1, "page": 1, "page_size": 20 }
```

**Response 欄位（data[]，每獎別一筆）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 獎別 id |
| name | string | 獎別名稱（如 第一獎） |
| value | number | 組合價值（台幣），使用者設定的目標金額，後端原樣回傳、不自行計算；未設定為 0 |
| group_count | number | 組數：使用者設定要排幾組；未設定為 0 |
| groups | array | 品項組合清單 |
| groups[].id | number | 組 id |
| groups[].items | array | 組內品項 |
| groups[].items[].prize_id | number | 獎項 id。來源：獎項清單-列表 `rows[].id` |
| groups[].items[].name | string | 品項名稱 |
| groups[].items[].quantity | number | 數量 |
| groups[].items[].price_twd | number | 台幣單價；外幣獎項依歷史匯率表換算 |
| groups[].sort 說明 | — | `groups`、`groups[].items` 的陣列順序即畫面顯示順序，後端依 6.3 存入的順序回傳 |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": [
    {
      "id": 1,
      "name": "第一獎",
      "value": 3000,
      "group_count": 2,
      "groups": [
        {
          "id": 1,
          "items": [
            { "prize_id": 1, "name": "藍牙耳機", "quantity": 1 , "price_twd": 1200 },
            { "prize_id": 3, "name": "禮券1000", "quantity": 1 , "price_twd": 1000 },
            { "prize_id": 2, "name": "行動電源", "quantity": 1 , "price_twd": 800 }
          ]
        },
        {
          "id": 2,
          "items": [
            { "prize_id": 2, "name": "行動電源", "quantity": 2 , "price_twd": 800 },
            { "prize_id": 3, "name": "禮券1000", "quantity": 1 , "price_twd": 1000 },
            { "prize_id": 4, "name": "禮券600", "quantity": 1 , "price_twd": 600 }
          ]
        }
      ]
    },
    { "id": 3, "name": "第三獎", "value": 0, "group_count": 0, "groups": [] }
  ]
}
```

### 6.2 新增

`POST welfare/raffle_draws`

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| name | string | Y | 獎別名稱，10 字內 |
| value | number | N | 組合價值（台幣），使用者設定的目標金額，預設 0 |
| group_count | number | N | 組數：要排幾組，預設 0 |
| groups | array | N | 品項組合清單；可先空，後續編輯補上 |
| groups[].items | array | Y | 組內品項，至少 1 筆（空組不允許儲存）；同組同一 prize_id 只能出現一次（數量合併）；陣列順序即組內順序 |
| groups[].items[].prize_id | number | Y | 獎項 id。來源：獎項清單-列表 `rows[].id` |
| groups[].items[].quantity | number | Y | 數量 |

**Request JSON**

```json
{
  "raffle_id": 1,
  "name": "第二獎",
  "value": 3000,
  "group_count": 2,
  "groups": [
    {
      "items": [
        { "prize_id": 1, "quantity": 1 },
        { "prize_id": 3, "quantity": 1 },
        { "prize_id": 2, "quantity": 1 }
      ]
    }
  ]
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 新增之獎別 id |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 2 } }
```

### 6.3 編輯

`PUT welfare/raffle_draws/{id}`

路由帶子層獎別 id，父層 raffle_id 寫在 Body。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：排獎-列表 `id` |
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| name | string | Y | 獎別名稱，10 字內 |
| value | number | N | 組合價值（台幣），使用者設定的目標金額，預設 0 |
| group_count | number | N | 組數：要排幾組，預設 0 |
| groups | array | Y | 品項組合清單，至少 1 組；整包覆蓋，未帶入之既有組視同刪除；陣列順序即組別順序。手動編輯單一獎別用本 API；自動排獎結果用 6.5 批次儲存 |
| groups[].id | number | Y | 既有組帶原 id，新增組帶 0 |
| groups[].items | array | Y | 組內品項，至少 1 筆（空組不允許儲存）；同組同一 prize_id 只能出現一次（數量合併）；陣列順序即組內順序 |
| groups[].items[].prize_id | number | Y | 獎項 id。來源：獎項清單-列表 `rows[].id` |
| groups[].items[].quantity | number | Y | 數量 |

**Request JSON**

```json
{
  "raffle_id": 1,
  "name": "第二獎",
  "value": 3000,
  "group_count": 2,
  "groups": [
    {
      "id": 4,
      "items": [
        { "prize_id": 1, "quantity": 1 },
        { "prize_id": 3, "quantity": 1 }
      ]
    },
    {
      "id": 0,
      "items": [
        { "prize_id": 2, "quantity": 2 }
      ]
    }
  ]
}
```

**後端驗證**（前端畫面已擋，後端存檔仍需再驗）

| 情境 | code | 說明 |
|---|---|---|
| groups 為空，或某組 items 為空 | 01 | 至少需要一組，且每組至少一個品項 |
| 同組 prize_id 重複 | 01 | 前端送出前會先合併數量 |
| 獎項不屬於此募獎 | 01 | 獎項不存在 |
| 庫存不足 | 05 | 同募獎所有獎別、所有組的已用數量加總 > 獎項 quantity |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 6.4 刪除

`DELETE welfare/raffle_draws/{id}`

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：排獎-列表 `id` |

無 Body。範例：`DELETE welfare/raffle_draws/1`

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

### 6.5 批次儲存排獎結果（自動排獎）

`PUT welfare/raffle_draws/batch`
※ 路由須排在 `PUT welfare/raffle_draws/{id}` 之前（或限制 `{id}` 為數字），避免 `batch` 被當成獎別 id。

自動排獎由前端一次計算所有獎別的組合後，以本 API 一次存回。逐筆用 6.3 存會因其他獎別仍佔用獎項而誤判庫存不足（例：第一獎、第二獎互換獎項），故需整批儲存。

規則：
- **整批交易**：全部驗證通過才寫入；任一筆失敗則全部不寫入。
- 只覆蓋 `draws` 有帶入的獎別，未帶入的獎別維持原狀；庫存計算時，未帶入獎別以其現有組合的用量計算。
- 本 API 允許 `draws[].groups` 為空陣列（獎項不足時某獎別可能排不出任何組）；但每組 `items` 至少 1 筆。
- 其餘驗證同 6.3：同組 prize_id 不可重複、獎項須屬於此募獎。

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| raffle_id | number | Y | 父層募獎 id。來源：募獎-列表 `id` |
| draws | array | Y | 要覆蓋的獎別 |
| draws[].id | number | Y | 獎別 id。來源：排獎-列表 `id` |
| draws[].name | string | Y | 獎別名稱，10 字內 |
| draws[].value | number | Y | 組合價值（台幣） |
| draws[].group_count | number | Y | 組數 |
| draws[].groups | array | Y | 品項組合清單，可為空陣列；整包覆蓋，未帶入之既有組視同刪除；陣列順序即組別順序 |
| draws[].groups[].id | number | Y | 既有組帶原 id，新增組帶 0 |
| draws[].groups[].items | array | Y | 組內品項，至少 1 筆；陣列順序即組內順序 |
| draws[].groups[].items[].prize_id | number | Y | 獎項 id。來源：獎項清單-列表 `rows[].id` |
| draws[].groups[].items[].quantity | number | Y | 數量，至少 1 |

**Request JSON**

```json
{
  "raffle_id": 1,
  "draws": [
    {
      "id": 1,
      "name": "第一獎",
      "value": 3000,
      "group_count": 2,
      "groups": [
        { "id": 0, "items": [{ "prize_id": 1, "quantity": 1 }, { "prize_id": 3, "quantity": 1 }, { "prize_id": 2, "quantity": 1 }] },
        { "id": 0, "items": [{ "prize_id": 2, "quantity": 2 }, { "prize_id": 3, "quantity": 1 }, { "prize_id": 4, "quantity": 1 }] }
      ]
    },
    { "id": 3, "name": "第三獎", "value": 5000, "group_count": 1, "groups": [] }
  ]
}
```

**後端驗證**

| 情境 | code | 說明 |
|---|---|---|
| 某組 items 為空 | 01 | 每組至少一個品項 |
| 同組 prize_id 重複 | 01 | 前端送出前會先合併數量 |
| 獎項不屬於此募獎、獎別不屬於此募獎 | 01 | 獎項／獎別不存在 |
| 庫存不足 | 05 | 整批計算後，某獎項的已用數量加總 > 獎項 quantity；data 回傳不足的獎項 |

**Response JSON**

成功：
```json
{ "code": "00", "msg": "ok", "data": {} }
```

庫存不足：
```json
{ "code": "05", "msg": "庫存不足", "data": { "prize_id": 2, "name": "行動電源" } }
```

---

## 7. 帳務與執表

> 暫略，待內容確定後補充。

---

## 8. 人員管理

以「屆」為單位管理福委會成員；人員選項來源：ERP 員工資料。

### 編輯／刪除權限規則

**目前 API 暫時不驗證此規則，僅由前端控制 icon 顯示。**

- 任期**已結束**（`term_end < 今日`）的屆別，不可編輯、不可刪除 → 不顯示編輯／刪除 icon
- 任期**進行中或尚未開始**（`term_end >= 今日`）的屆別，可編輯、可刪除
- 僅當屆（任期含今日）總幹事、主委，或持有選單權限 10-3 者可新增、編輯、刪除（依人員管理當屆資料判定，Q-04／Q-23 結案）；當屆委員、財委、已卸任成員與非委員僅可檢視列表與明細。設計稿原以「當屆委員」判定，需修正

範例（今日 2025-11-15）：第 1、2 屆（2024 以前結束）❌；第 3 屆（2025～2027 進行中）✅；第 4 屆（2028～ 尚未開始）✅

### 8.1 列表

`GET welfare/committees`

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| name | string | N | 人員姓名，模糊查詢（總幹事／主委／財委／委員） |
| date_start | string | N | 任期日期（起） |
| date_end | string | N | 任期日期（迄） |
| page | number | Y | 頁次，從 1 起 |
| page_size | number | Y | 該頁有幾筆 |

範例:

**`GET welfare/committees?page=1&page_size=20&name=小名&date_start=2026-08-01&date_end=2026-08-31`**

**Request JSON**（以 query string 傳送）

```json
{ "name": "小名", "date_start": "2025-11-01", "date_end": "2025-11-30", "page": 1 ,"page_size": 20}
```

**Response 欄位（data[]）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 屆別資料 id |
| term | number | 屆別 |
| term_start | string | 任期（起） |
| term_end | string | 任期（訖） |
| director | object | 總幹事 `{id, name 姓名, code 員編, division 部門}` |
| chairman | object | 主委 `{id, name 姓名, code 員編, division 部門}` |
| treasurer | object | 財委 `{id, name 姓名, code 員編, division 部門}` |
| members | array | 委員 `[{id, name 姓名, code 員編, division 部門}]`（人數＝陣列長度） |
| created_by | object | 新增人員 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}`；從未編輯過回 `{}` |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 3, "page": 1 },
  "data": [
    {
      "id": 15,
      "term": 3,
      "term_start": "2025-01-01",
      "term_end": "2027-12-31",
      "director": { "id": 11, "name": "王大華", "code": "A010", "division": "管理部" },
      "chairman": { "id": 12, "name": "林志明", "code": "A011", "division": "業務部" },
      "treasurer": { "id": 13, "name": "陳美華", "code": "A012", "division": "財務部" },
      "members": [
        { "id": 21, "name": "陳怡君", "code": "A021", "division": "行銷部" },
        { "id": 22, "name": "劉俊賢", "code": "A022", "division": "資訊部" },
        { "id": 23, "name": "楊雅婷", "code": "A023", "division": "人資部" }
      ],
      "created_by": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
      "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] }
    }
  ]
}
```

### 8.2 新增

`POST welfare/committees`

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|-------|
| term | number | Y | 屆別(**屆別不可重複，若該屆別已存在則error**) |
| term_start | string | N | 任期（起） |
| term_end | string | N | 任期（訖） |
| director_code | string | N | 總幹事員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| chairman_code | string | N | 主委員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| treasurer_code | string | N | 財委員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| member_codes | array | N | 委員員編 Code 陣列，未填則傳空陣列。來源：ERP 員工資料；人數不設上限（Q-22 結案） |

**Request JSON**

```json
{
  "term": 3,
  "term_start": "2025-01-01",
  "term_end": "2027-12-31",
  "director_code": "E0108",
  "chairman_code": "E0110",
  "treasurer_code": "E0109",
  "member_codes": ["E0112", "E0111", "E0113"]
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 此筆屆別資料的 id |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 15 } }
```

### 8.3 明細

`GET welfare/committees/detail?id={id}`

**Response 欄位**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 屆別資料 id |
| term | number | 屆別 |
| term_start | string | 任期（起） |
| term_end | string | 任期（訖） |
| director | object | 總幹事 `{id, name 姓名, code 員編, division 部門}` |
| chairman | object | 主委 `{id, name 姓名, code 員編, division 部門}` |
| treasurer | object | 財委 `{id, name 姓名, code 員編, division 部門}` |
| members | array | 委員 `[{id, name 姓名, code 員編, division 部門}]`（人數＝陣列長度） |
| created_by | object | 新增人員 `{name 姓名, code 員編, division 部門, date 日期時間}` |
| updater | object | 最後修改 `{name 姓名, code 員編, division 部門, date 日期時間}`；從未編輯過回 `{}` |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": 
    {
      "id": 15,
      "term": 3,
      "term_start": "2025-01-01",
      "term_end": "2027-12-31",
      "director": { "id": 11, "name": "王大華", "code": "A010", "division": "管理部" },
      "chairman": { "id": 12, "name": "林志明", "code": "A011", "division": "業務部" },
      "treasurer": { "id": 13, "name": "陳美華", "code": "A012", "division": "財務部" },
      "members": [
        { "id": 21, "name": "陳怡君", "code": "A021", "division": "行銷部" },
        { "id": 22, "name": "劉俊賢", "code": "A022", "division": "資訊部" },
        { "id": 23, "name": "楊雅婷", "code": "A023", "division": "人資部" }
      ],
      "created_by": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] },
      "updater": { "name": "喜小鴻", "code": "A001", "division": "資訊部", "date": ["2026-06-30", "15:33"] }
    }
}
```

### 8.4 編輯

`PUT welfare/committees/{id}`

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|-------|
| term | number | Y | 屆別(**屆別不可重複，若該屆別已存在則error，檢查時需排除自身 id**) |
| term_start | string | N | 任期（起） |
| term_end | string | N | 任期（訖） |
| director_code | string | N | 總幹事員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| chairman_code | string | N | 主委員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| treasurer_code | string | N | 財委員編 Code，未填則傳空字串。來源：ERP 員工資料 |
| member_codes | array | N | 委員員編 Code 陣列，未填則傳空陣列。來源：ERP 員工資料。member_codes 為全量覆蓋，未包含在陣列中的既有委員視為移除；傳 [] 表示清空所有委員。 |

**Request JSON**

```json
{
  "term": 3,
  "term_start": "2025-01-01",
  "term_end": "2027-12-31",
  "director_code": "E0108",
  "chairman_code": "E0110",
  "treasurer_code": "E0109",
  "member_codes": ["E0112", "E0111", "E0113"]
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 此筆屆別資料的 id |

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": { "id": 15 } }
```
### 8.5 刪除
`DELETE welfare/committees/{id}`

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。來源：屆別資料-列表 `id` |

無 Body。範例：`DELETE welfare/committees/1`

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

---

## 9. 名冊、員工選擇與購物金發放

本章涵蓋兩種名冊：

- **公司統一發放**（`grant_type=2`）：申請經主委同意後產生，名冊上是所有符合資格的員工。
- **自行申請＋方案含喜鴻購物金**（2026-11-06 新增；2026-12-03 改為申請時填帳號）：自行申請經主委同意（`audit`），且申請人當時的方案含喜鴻購物金時產生，名冊上只有申請人一人，帶入申請時填的帳號（2.2 `account`）。方案不含購物金的自行申請不產生名冊。

項目設定見 §3；申請與簽核見 §2 章首；補助申請列表中的個人列見 2.1（只有公司統一發放的名冊有個人列，自行申請的名冊不另出個人列，申請人從自己的申請明細進入）。

名冊紀錄 id（`recipient_id`，下文 9.2、9.3、9.6、9.7 的 `{id}`）：每位員工在每筆申請各有一筆。來源：2.1 個人列 `recipient_id`、2.4 `recipient.id` 或 9.1 名冊列 `id`。

**喜鴻購物金由 ERP 後端呼叫購物網發放**（購物網 `POST {購物網網域}/api/welfare/dividend`，金鑰不可放前端；規格見 [福利發放購物金 API](bestselection-dividend-api.md)）。購物網只依員工填的帳號（Email）找消費者發放，**不檢查員工是否在購物網綁定消費者帳號**，員工不需事先綁定（2026-12-08）。購物網 API 沒有防重複機制，同一筆送兩次就會發兩次，因此本章以名冊狀態控管：只有「已選擇」且有帳號的人可發放，發放成功即改為「已發放」，之後不能再發、員工也不能再改方案或帳號。發錯沒有作廢 API，只能請購物網人工處理。

### 名冊狀態（2026-11-06 改版）

狀態值（名冊列、個人列 `status`）：

| code | 中文 | 說明 |
|---|---|---|
| pending | 未選擇 | 員工還沒完成：員工自選且還沒選方案；或方案已定（固定選項、只有 1 個方案、自行申請）且含喜鴻購物金，但還沒填購物網帳號 |
| chosen | 已選擇 | 方案已定，且（方案不含購物金，或已填購物網帳號，或截止時套用預設方案而沒有帳號） |
| dispatched | 已發放 | 喜鴻購物金已發放成功（只有方案含購物金的人會到此狀態） |
| failed | 發放失敗 | 發放時購物網回錯誤或資格不符，原因見 `fail_reason` |
| returned | 退回 | 福委退回，等員工重新選擇方案／填寫帳號，原因見 `fail_reason` |

舊狀態 `pending_choice`／`defaulted`／`granted` 不再使用。既有名冊資料轉換：`pending_choice` → `pending`；`chosen`／`defaulted`／`granted` → `chosen`。

**合法轉換**

| 從 | 到 | 觸發 | 條件 |
|---|---|---|---|
| （產生名冊） | pending | 9.4 | 員工自選且方案 ≥ 2、未過開放迄日；或方案唯一且含購物金 |
| （產生名冊） | chosen | 9.4 | 方案唯一且不含購物金；或員工自選、主委同意時已過開放迄日（全員套用預設方案）；或自行申請且申請時已填帳號（2026-12-03） |
| pending／chosen | chosen | 9.3 送出 | 員工自選：開放期間內；方案已定的人：不限期間 |
| pending | chosen | 9.4 截止排程 | 員工自選，開放迄日截止仍未選，套用預設方案（方案含購物金時沒有帳號） |
| chosen | dispatched | 9.6 發放 | 購物網回成功 |
| chosen | failed | 9.6 發放 | 購物網回找不到會員／對到多個會員，或資格不符 |
| failed | returned | 9.7 退回 | — |
| chosen | returned | 9.7 退回 | 方案含購物金但沒有帳號（截止套用預設的人） |
| returned | chosen | 9.3 送出 | 不受開放期間限制 |

**福委統計頁每列的備註與操作（供後端了解前端行為）**

| 狀態 | 備註 | 操作（限總幹事、主委） |
|---|---|---|
| pending | - | 「發放」停用 |
| chosen，方案不含購物金 | - | 「發放」停用（ERP 不發現金等其他券別） |
| chosen，含購物金、有帳號 | - | 「發放」可按 |
| chosen，含購物金、沒有帳號 | 「未填寫購物金帳號」 | 「退回」可按 |
| dispatched | - | 「發放」停用 |
| failed | `fail_reason` | 「退回」可按 |
| returned | `fail_reason` | 「退回」停用 |

### 信件狀態（2026-11-19 新增）

公司統一發放的通知信改由總幹事、主委在統計頁勾選員工後手動寄出（9.8），每筆名冊紀錄記錄**最近一次**寄送的結果（9.1 `mail_status`／`notified_at`／`mail_fail_reason`）。重新寄送時覆蓋前一次的紀錄。

| code | 中文 | 說明 | 備註欄（`mail_fail_reason`） |
|---|---|---|---|
| `""` | （空白） | 從未寄過信件通知 | `""` |
| sending | 寄送中 | 已排入寄送佇列，含重試中 | `""` |
| sent | 已寄出 | 郵件伺服器已收下（不代表員工已讀） | `""` |
| failed | 失敗 | 寄送當下人員資料查無 email 或格式錯誤（沒有寄出）、寄送 3 次（含第一次）都失敗，或寄送中超過 30 分鐘（判斷方式見 9.8） | 「無 Email」、「Email 格式錯誤」、「寄送失敗，請稍後重新寄送」或「寄送逾時，請重新寄送」 |

- 轉換：`""`／任一狀態（`sending` 除外）→（9.8 寄送）→ `sending` 或 `failed`（查無 email 或格式錯誤）；`sending` → `sent` 或 `failed`。
- 已寄出之後即使被退信，狀態也不改（本期不做退信偵測）。
- 信件狀態與名冊狀態（`status`）互不影響。

### 9.1 名冊查詢

`GET welfare/subsidy_grants/recipients`

**只限當屆福委或持有選單權限 10-3**（判定方式同 2.1：後端以 token 員編比對人員管理當屆名單，或帳號權限含 10-3）。都不符合時回 `{ "code": "05", "msg": "僅限當屆福委查看" }`。申請不存在、沒有名冊（公司統一發放尚未簽核；自行申請未簽核或方案不含購物金）回 `{ "code": "05", "msg": "查無此名冊" }`。

前端在申請明細頁的「統計」分頁顯示名冊；名冊匯出 Excel 由前端用 9.1 資料產生，後端不需另做匯出 API。公司統一發放的名冊中，組織架構（`GET division`）找不到、而且 `division` 為 `""` 的人，前端不顯示（也不列入篩選、勾選、匯出），後端照常回傳、不需刪除。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| application_id | number | Y | 申請 id（公司統一發放或自行申請）。來源：補助申請-列表 `id` |
| page | number | N | 前端一律以 `page=1&page_size=9999` 一次取全部（含匯出） |
| page_size | number | N | 同上 |

實際送出:

**`GET welfare/subsidy_grants/recipients?application_id=55&page=1&page_size=9999`**

**Request JSON**（以 query string 傳送）

```json
{ "application_id": 55, "page": 1, "page_size": 9999 }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| application | object | 申請摘要 |
| application.id | number | 申請 id |
| application.grant_type | number | 1 自行申請／2 公司統一發放（前端：自行申請只有一列，不顯示篩選與批次發放） |
| application.item_name | string | 項目名稱 |
| application.send_mode | number | 1 固定選項／2 員工自選 |
| application.choose_start | string | 開放選擇起日（Y-m-d）；固定選項與自行申請為 null |
| application.choose_end | string | 開放選擇迄日（Y-m-d）；同上 |
| application.voucher_start | string | 購物金有效期限起日（Y-m-d，產生名冊當下的項目快照）；項目沒勾喜鴻購物金為 null |
| application.voucher_end | string | 購物金有效期限迄日（Y-m-d）；同上 |
| application.plans | array | 方案 `[{id, label, is_default}]`，`label` 為方案項目的券別名稱，依 `items` 順序以「＋」串接 |
| rows | array | 名冊列；名冊 0 人回 `[]` |
| rows[].id | number | 名冊紀錄 id（`recipient_id`） |
| rows[].code | string | 員編 |
| rows[].name | string | 姓名 |
| rows[].division | string | 部門（產生名冊當下快照，規則見 9.4「名冊部門」）；組織架構找不到的人為 `""` |
| rows[].employee_type | string | `regular`／`nonregular`（判斷基準日見 9.4） |
| rows[].status | string | 見上方名冊狀態 |
| rows[].plan_id | number／null | 目前方案 id（本人選擇、預設或唯一方案）；員工自選還沒選時為 null |
| rows[].amount | number／null | 該員工身分對應的方案總額；`plan_id` 為 null 時為 null |
| rows[].vouchers | array | 方案內各券別與該員工身分的金額 `[{name, amount}]`，依 `items` 順序；`plan_id` 為 null 時為 `[]`。前端「發送方案」欄顯示為「喜鴻購物金 3,000 元＋咖啡廳兌換券 3,000 元」 |
| rows[].voucher_amount | number | 方案中喜鴻購物金的金額（該員工身分）；方案不含購物金或 `plan_id` 為 null 時為 0。前端以此判斷是否可發放 |
| rows[].account | string | 喜鴻購物網帳號（email）；未填為 `""` |
| rows[].chosen_at | array | 最後一次送出（9.3）時間 `["yyyy-MM-dd","hh:mm"]`；沒有送出過（含截止套用預設、方案唯一不含購物金）為 `[]` |
| rows[].fail_reason | string | `failed`／`returned` 的原因（見 9.6、9.7）；其餘為 `""` |
| rows[].dispatched_at | array | 發放成功時間；未發放為 `[]` |
| rows[].dispatched_by | object | 發放人 `{name, code}`；未發放為 `{}` |
| rows[].email | string | 員工 email（查詢當下依員編查人員資料，不是名冊快照）；沒有為 `""`。前端用來計算信件通知視窗的「將寄出」人數 |
| rows[].mail_status | string | 信件狀態 `""`／`sending`／`sent`／`failed`（見上方信件狀態） |
| rows[].notified_at | array | 最近一次信件通知（9.8）的送出時間 `["yyyy-MM-dd","hh:mm"]`，查無 email 或格式錯誤而沒寄出的也有值；從未寄過為 `[]` |
| rows[].mail_fail_reason | string | `failed` 的原因（見上方信件狀態與 9.8）；其餘為 `""` |

> 與一般列表 API 不同：`data` 為物件 `{ application, rows }`（非陣列），`page` 仍放在回應最上層。原 `application.counts` 移除（設計稿不再顯示人數統計）。

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "page": { "total": 1, "count_total": 5, "page": 1 },
  "data": {
    "application": {
      "id": 55,
      "grant_type": 2,
      "item_name": "2026中秋禮金",
      "send_mode": 2,
      "choose_start": "2026-09-01",
      "choose_end": "2026-09-20",
      "voucher_start": "2026-09-01",
      "voucher_end": "2026-12-31",
      "plans": [
        { "id": 11, "label": "喜鴻購物金", "is_default": true },
        { "id": 12, "label": "喜鴻購物金＋現金", "is_default": false },
        { "id": 13, "label": "現金", "is_default": false }
      ]
    },
    "rows": [
      { "id": 101, "code": "E0101", "name": "張小華", "division": "資訊部", "employee_type": "nonregular", "status": "chosen", "plan_id": 12, "amount": 3000, "vouchers": [{ "name": "喜鴻購物金", "amount": 2000 }, { "name": "現金", "amount": 1000 }], "voucher_amount": 2000, "account": "test1@example.com", "chosen_at": ["2026-09-02", "10:00"], "fail_reason": "", "dispatched_at": [], "dispatched_by": {}, "email": "xiaohua@example.com", "mail_status": "sent", "notified_at": ["2026-09-01", "10:00"], "mail_fail_reason": "" },
      { "id": 102, "code": "E0102", "name": "王小明", "division": "行銷部", "employee_type": "regular", "status": "dispatched", "plan_id": 11, "amount": 6000, "vouchers": [{ "name": "喜鴻購物金", "amount": 6000 }], "voucher_amount": 6000, "account": "test2@example.com", "chosen_at": ["2026-09-03", "14:20"], "fail_reason": "", "dispatched_at": ["2026-09-25", "11:00"], "dispatched_by": { "name": "林志明", "code": "A011" }, "email": "xiaoming@example.com", "mail_status": "sent", "notified_at": ["2026-09-01", "10:00"], "mail_fail_reason": "" },
      { "id": 103, "code": "E0103", "name": "陳大華", "division": "人資部", "employee_type": "regular", "status": "pending", "plan_id": null, "amount": null, "vouchers": [], "voucher_amount": 0, "account": "", "chosen_at": [], "fail_reason": "", "dispatched_at": [], "dispatched_by": {}, "email": "", "mail_status": "failed", "notified_at": ["2026-09-01", "10:00"], "mail_fail_reason": "無 Email" },
      { "id": 104, "code": "E0104", "name": "林美玲", "division": "財務部", "employee_type": "regular", "status": "failed", "plan_id": 11, "amount": 6000, "vouchers": [{ "name": "喜鴻購物金", "amount": 6000 }], "voucher_amount": 6000, "account": "test3@example.com", "chosen_at": ["2026-09-05", "09:00"], "fail_reason": "帳號尚未註冊", "dispatched_at": [], "dispatched_by": {}, "email": "meiling@example.com", "mail_status": "failed", "notified_at": ["2026-09-01", "10:00"], "mail_fail_reason": "寄送失敗，請稍後重新寄送" },
      { "id": 105, "code": "E0105", "name": "張志豪", "division": "財務部", "employee_type": "regular", "status": "chosen", "plan_id": 11, "amount": 6000, "vouchers": [{ "name": "喜鴻購物金", "amount": 6000 }], "voucher_amount": 6000, "account": "", "chosen_at": [], "fail_reason": "", "dispatched_at": [], "dispatched_by": {}, "email": "zhihao@example.com", "mail_status": "", "notified_at": [], "mail_fail_reason": "" }
    ]
  }
}
```

**錯誤情境**

| 情境 | code | 說明 |
|---|---|---|
| 非當屆福委，也未持有選單權限 10-3 | 05 | 「僅限當屆福委查看」 |
| 申請不存在或沒有名冊 | 05 | 「查無此名冊」 |
| 缺 `application_id` | 01 | 請求參數錯誤 |

### 9.2 選擇頁資料

`GET welfare/subsidy_grants/detail`

**只限本人**：名冊紀錄必須屬於 token 員編本人，否則回 05「僅限本人查看」。

前端入口：
- 公司統一發放：2.1 個人列 → 選擇頁 `/welfareCommittee/WC-subsidyApplication/grant/{名冊紀錄 id}`。信件通知（9.8）的連結一律是補助申請列表 `/welfareCommittee/WC-subsidyApplication`，員工從列表的個人列進入選擇頁；退回通知（9.7）仍直接連到選擇頁。
- 自行申請：申請人自己的申請明細頁（2.4 `recipient.id`）。2026-12-03 起帳號在申請時就填好，申請人只在發放失敗被退回時回明細頁重填（退回通知信連結 → `/welfareCommittee/WC-subsidyApplication/detail/{申請 id}`）。

**Request（Query Params）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 名冊紀錄 id。來源：2.1 個人列 `recipient_id` 或 2.4 `recipient.id` |

**Request JSON**（以 query string 傳送）

```json
{ "id": 101 }
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| id | number | 名冊紀錄 id |
| application_id | number | 所屬申請 id |
| grant_type | number | 1 自行申請／2 公司統一發放 |
| item_name | string | 項目名稱 |
| employee | object | 本人 `{name, code, division, title}`（頁首申請人資料列用） |
| status | string | 本人名冊狀態（見本章名冊狀態） |
| employee_type | string | `regular`／`nonregular` |
| choose_start | string | 開放選擇起日（Y-m-d）；只有公司統一發放＋員工自選有值，其餘 null |
| choose_end | string | 開放選擇迄日（Y-m-d）；同上 |
| plans | array | 方案；方案已定的人（固定選項、只有 1 個方案、自行申請）只回該方案 |
| plans[].id | number | 方案 id |
| plans[].label | string | 方案名稱（券別名稱依 `items` 順序以「＋」串接） |
| plans[].is_default | boolean | 是否預設方案（前端顯示「預設」標籤） |
| plans[].amount | number | **該員工身分**對應的方案總額（`items` 加總） |
| plans[].vouchers | array | `[{name, amount}]` 各券別名稱與該員工身分的金額 |
| plans[].voucher_amount | number | 方案中喜鴻購物金的金額；不含購物金為 0。前端以此決定選到該方案時是否顯示必填的「喜鴻購物網帳號」 |
| plan_id | number／null | 本人目前方案 id；員工自選還沒選為 null |
| plan_selectable | boolean | 是否可選方案：公司統一發放＋員工自選且方案 ≥ 2 時為 true（其餘方案已定，只能填帳號） |
| account | string | 目前的喜鴻購物網帳號；未填為 `""` |
| fail_reason | string | `returned` 時為退回原因（前端在帳號欄位下方以紅字顯示）；其餘 `""` |
| can_submit | boolean | 是否可送出，**前端以此欄決定唯讀或可編輯，不自行用時間判斷**。true 的情況：`returned`（不限期間）；`pending`／`chosen` 且（方案已定，或在開放期間內） |
| stop_reason | string | `can_submit=false` 的原因：`not_open`（開放起日前）／`closed`（開放迄日後）／`dispatched`（已發放）／`failed`（發放失敗，等福委退回）／`""` |

頁面行為（供後端了解）：
- `can_submit=true`、`plan_selectable=true`：方案單選＋（選到含購物金的方案時）必填帳號＋送出；開放期間內可改選。
- `can_submit=true`、`plan_selectable=false`：顯示已定的方案；方案含購物金時顯示必填帳號＋送出；方案不含購物金時沒有可送出的內容，前端只顯示方案（後端此情況回 `can_submit=false`、`stop_reason=""` 亦可）。
- `can_submit=false`：唯讀，顯示最終方案（`dispatched`、截止後等）。

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "id": 101,
    "application_id": 55,
    "grant_type": 2,
    "item_name": "2026中秋禮金",
    "employee": { "name": "張小華", "code": "E0101", "division": "資訊部", "title": "工程師" },
    "status": "returned",
    "employee_type": "regular",
    "choose_start": "2026-09-01",
    "choose_end": "2026-09-20",
    "plans": [
      { "id": 11, "label": "喜鴻購物金", "is_default": true, "amount": 6000, "vouchers": [{ "name": "喜鴻購物金", "amount": 6000 }], "voucher_amount": 6000 },
      { "id": 12, "label": "喜鴻購物金＋現金", "is_default": false, "amount": 6000, "vouchers": [{ "name": "喜鴻購物金", "amount": 4000 }, { "name": "現金", "amount": 2000 }], "voucher_amount": 4000 },
      { "id": 13, "label": "現金", "is_default": false, "amount": 6000, "vouchers": [{ "name": "現金", "amount": 6000 }], "voucher_amount": 0 }
    ],
    "plan_id": 11,
    "plan_selectable": true,
    "account": "test3@example.com",
    "fail_reason": "帳號尚未註冊",
    "can_submit": true,
    "stop_reason": ""
  }
}
```

**錯誤情境**

| 情境 | code | 說明 |
|---|---|---|
| 名冊紀錄不是本人的（含福委查看他人） | 05 | 「僅限本人查看」 |
| 名冊紀錄 id 不存在 | 05 | 「查無此名冊紀錄」 |
| 缺 `id` | 01 | 請求參數錯誤 |

### 9.3 送出選擇

`PATCH welfare/subsidy_grants/choose/{id}`

**只限本人**。可重複呼叫（改選、改帳號），後端記錄最後一次的方案、帳號與時間，狀態改為 `chosen`，`fail_reason` 清空。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。名冊紀錄 id |
| plan_id | number | Y | Body。所選方案 id，來源：9.2 `plans[].id`，必須屬於此項目；方案已定的人送 9.2 回傳的 `plan_id` |
| account | string | Y | Body。喜鴻購物網帳號（email），最長 100 字元。所選方案含購物金（`voucher_amount > 0`）時必填且須為 email 格式；不含購物金送 `""`（後端存 `""`） |

**Request JSON**

```json
{ "plan_id": 11, "account": "test3@example.com" }
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

**錯誤情境**

| 情境 | code | 說明 |
|---|---|---|
| 名冊紀錄不是本人的 | 05 | 「僅限本人操作」 |
| `can_submit=false` 的情況：開放期間外（員工自選且非 `returned`） | 05 | 「不在開放選擇期間」 |
| `can_submit=false` 的情況：`dispatched` | 05 | 「購物金已發放，無法修改」 |
| `can_submit=false` 的情況：`failed` | 05 | 「發放失敗，請等候福委退回後再填寫」 |
| 方案已定的人送了不同的 `plan_id`，或 `plan_id` 不屬於此項目 | 01 | 請求參數錯誤（`data.error.plan_id`） |
| 方案含購物金但 `account` 空白、不是 email 格式或超過 100 字元 | 01 | 欄位錯誤（`data.error.account`） |
| 名冊紀錄 id 不存在 | 05 | 「查無此名冊紀錄」 |

後端副作用：公司統一發放＋員工自選的名冊，本次送出後若**沒有任何人是 `pending`**，立即寄「全員完成」通知（見 9.4，只寄一次）。

### 9.4 產生名冊與通知（後端內部）

**觸發點**

- 公司統一發放：申請由主委同意（`unreviewed` → `audit`）。
- 自行申請（2026-11-06 新增；2026-12-03 改版）：申請由主委同意（`unreviewed` → `audit`），且申請送出時的方案快照含喜鴻購物金 → 產生只有申請人一人的名冊，方案＝申請時的方案，帳號＝申請時填的帳號（2.2 `account`），狀態 `chosen`，**不寄通知信**。改版前送出、沒有帳號的舊申請，沿用舊規則：狀態 `pending`，並寄「請填寫喜鴻購物網帳號」通知（下表）。方案不含購物金不產生。名冊上的各券別金額（9.1 `amount`／`vouchers`／`voucher_amount`、9.2 `plans[]`）與發放的購物金點數，皆依申請的人數計算：各券別正職金額 × `regular_headcount`＋非正職金額 × `nonregular_headcount`（2026-12-01 補充）。

**快照**：產生名冊時，存下購物金有效期限（`voucher_start`／`voucher_end`）與方案內容；之後項目被修改不影響已產生的名冊。來源：自行申請用申請時的方案快照；公司統一發放自 2026-12-03 起用申請送出時的項目設定快照（§2 章首「公司統一發放申請的項目快照」），不讀項目目前的設定，正職判斷、開放方案選擇日期、預設方案也依快照。

**名冊部門**（2026-11-19 補充）：產生名冊時存下每位員工的部門名稱與代碼（9.1 `rows[].division`、2.1 個人列 `applicant.division` 與 `division_code` 篩選都用這份快照），依組織架構（`GET division`）判斷：

1. 從人員的所屬單位往上找，找到部級單位（`level.level=10`）就存該部級單位；部級以下的課、組不另外存。例：資訊部 前端組 → 「資訊部」。
2. 往上都沒有部級單位（例如子公司、高層單位）→ 存人員直屬的單位。例：「喜多方科技」「KIKO Japan Travel Service」「總裁室」「業務總管理處」。
3. 同一人掛在多個單位 → 優先用有部級單位的那個；都沒有部級時，用組織架構由上而下、由前到後的第一個單位。例：同時掛在總裁室與投資管理部 → 「投資管理部」。
4. 組織架構找不到的人 → 部門名稱與代碼都存 `""`（前端顯示「-」）。
5. 既有名冊中部門為空的紀錄，依上述規則補上。

**正職判斷規則**

- **日期**（`regular_rule=date`）：到職日 ≤ 設定日期 → 正職；否則非正職。
- **自動判斷**（`regular_rule=auto`）：到「判斷基準日」為止，完整月數 ≥ 3 → 正職。完整月數算法同後端已確認的年資規則（例：10/15 到職，01/15 當天滿 3 個月；01/14 未滿）。
- **月底規則**：滿 N 個月的那一天＝到職日往後推 N 個月的同一日；該月沒有這一天時，以該月最後一天為滿月日。例：01/31 到職 → 02/28（閏年 02/29）滿 1 個月、03/31 滿 2 個月、04/30 滿 3 個月；11/30 到職 → 02/28 滿 3 個月。
- 判斷基準日：公司統一發放為主委同意日（產生名冊當天）；自行申請為申請日（沿用申請時的身分快照）。
- 到職日空白：不進名冊、不能申請。
- 非正職金額為 0 的項目：非正職員工不進名冊；自行申請時後端新增也要擋，回 05（2.2）。

**公司統一發放的狀態決定**

1. 依上列規則產生名冊（在職員工；判斷基準日＝主委同意日）並固定，之後不再變動（新到職不加入、離職不移出；離職者在發放時判定資格不符，見 9.6）。
2. 決定每人狀態：
   - 方案唯一（固定選項，或員工自選但只有 1 個方案）：方案含購物金 → `pending`（等填帳號，不限期間）；不含購物金 → `chosen`。
   - 員工自選且方案 ≥ 2：若主委同意時已過開放迄日 → 全員套用預設方案、`chosen`（方案含購物金者沒有帳號）；否則 `pending`。
3. 公司統一發放：**不寄信**，改由總幹事、主委在統計頁手動寄（9.8）。自行申請：申請時已填帳號不寄；改版前沒有帳號的舊申請才寄通知（下表）。

**通知與截止**

全部通知皆由**後端寄 email**。連結網域依環境（dev／test／master）由後端組成。補助申請簽核過程的通知（待審核、已簽核、未核准、需要補件）見 §2 章首「簽核通知信」。

| 時機 | 收件人 | 內容 | 連結 |
|---|---|---|---|
| 公司統一發放：總幹事、主委在統計頁按「信件通知」（9.8） | 勾選的員工 | 福委編輯的主旨與內文（前端預設內文含項目名稱、開放選擇期間），信尾由前端固定附加 | 補助申請列表 `https://{網域}/welfareCommittee/WC-subsidyApplication`（在信尾，由前端附加） |
| 自行申請：主委同意且方案含購物金，**只限改版前沒有帳號的舊申請**（2026-12-03 起新申請不寄） | 申請人 | 「您的 {項目名稱} 申請已簽核，請填寫喜鴻購物網帳號以領取購物金」 | 申請明細頁 `https://{網域}/welfareCommittee/WC-subsidyApplication/detail/{申請 id}` |
| 公司統一發放＋員工自選：最後一位員工送出（9.3 觸發，沒有人是 `pending`） | 當屆全部福委（總幹事、主委、財委、委員） | 「{項目名稱} 全員已完成選擇（共 N 人）」 | 申請明細頁 `https://{網域}/welfareCommittee/WC-subsidyApplication/detail/{申請 id}` |
| 開放迄日截止（仍有未選者） | 當屆全部福委 | 「{項目名稱} 已截止，N 人完成選擇，其中 K 人套用預設方案」（N 含 K） | 同上申請明細頁 |
| 福委退回（9.7） | 該員工 | 「您的 {項目名稱} 購物金未能發放（原因：{fail_reason}），請重新選擇方案或填寫帳號」 | 公司統一發放：選擇頁；自行申請：申請明細頁（同上） |

- **截止套用預設**：開放迄日當天 23:59:59（台灣時間）一過，後端排程將仍為 `pending` 的人（只限公司統一發放＋員工自選）套用預設方案（狀態改為 `chosen`，帳號為空），再寄截止通知。`returned` 的人不受截止影響。
- 截止前已全員選完（已寄過「全員完成」）時，截止時**不再寄第二封**。
- 本期不做截止日前的提醒信。
- **所有環境（開發站、測試站、正式站）都直接寄到收件人的真實 email**，不再轉寄測試信箱；在開發站、測試站操作也會寄給真實員工。

### 9.5 權限

| 端點 | 可呼叫者 | 不符時 |
|---|---|---|
| 9.1 名冊查詢 | 當屆福委（總幹事、主委、財委、委員；判定同 2.1，依人員管理「當屆」名單、以 token 員編比對），或持有選單權限 10-3 | 回 05 與錯誤訊息 |
| 9.2 選擇頁資料 | 名冊紀錄所屬的本人（token 員編） | 回 05 |
| 9.3 送出選擇 | 名冊紀錄所屬的本人（token 員編） | 回 05 |
| 9.6 發放購物金 | 當屆總幹事、主委，或持有選單權限 10-3 | 回 05「僅限總幹事、主委操作」 |
| 9.7 退回 | 當屆總幹事、主委，或持有選單權限 10-3 | 回 05「僅限總幹事、主委操作」 |
| 9.8 信件通知 | 當屆總幹事、主委，或持有選單權限 10-3 | 回 05「僅限總幹事、主委操作」 |

- 福委本人若也在名冊上，其個人列與選擇頁行為與一般員工相同。
- 福委不可代員工選擇方案或修改帳號。

### 9.6 發放購物金

`POST welfare/subsidy_grants/dispatch`

**限當屆總幹事、主委，或持有選單權限 10-3**。單筆「發放」與「批次發放」共用此 API（單筆時 `items` 只有一筆）。後端**逐筆**處理、逐筆回結果，某一筆失敗不影響其他筆；整體回 `code: "00"`，各筆結果看 `data.results`。

前端送出時一併帶上畫面上看到的方案與帳號，後端用來確認福委發放的內容與目前資料一致（例如福委開著頁面期間，員工改了方案或帳號）。

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| application_id | number | Y | 申請 id |
| items | array | Y | 要發放的名冊紀錄，至少 1 筆 |
| items[].id | number | Y | 名冊紀錄 id（9.1 `rows[].id`） |
| items[].plan_id | number | Y | 前端畫面上的方案 id（9.1 `rows[].plan_id`） |
| items[].account | string | Y | 前端畫面上的帳號（9.1 `rows[].account`） |

**Request JSON**

```json
{
  "application_id": 55,
  "items": [
    { "id": 101, "plan_id": 12, "account": "test1@example.com" },
    { "id": 104, "plan_id": 11, "account": "test3@example.com" }
  ]
}
```

**每筆處理順序**（每筆都要**鎖定該名冊紀錄**再處理，避免兩位福委同時按、或同一請求重送造成重複發放）

1. 檢查可發放：名冊紀錄屬於此申請、狀態 `chosen`、`voucher_amount > 0`、帳號不是空的。不符 → `result: "error"`，`reason`「此筆不可發放」，**狀態不變**。
2. 檢查資料一致：`plan_id`、`account` 與目前資料不同 → `result: "error"`，`reason`「資格條件不符或申請資訊已變更」，**狀態不變**（前端重新整理後再操作）。
3. 檢查購物金有效期限：今天已過 `voucher_end` → `result: "error"`，`reason`「購物金有效期限已過」，**狀態不變**。
4. 檢查資格：員工已離職（發放當下不在職）→ 狀態改 `failed`，`fail_reason`「資格條件不符或申請資訊已變更」，`result: "failed"`。
5. 呼叫購物網 `POST /api/welfare/dividend`：
   - `email`＝`account`
   - `dividend`＝`voucher_amount`（1 點＝1 元）
   - `note`＝「福委會補助：{項目名稱}」
   - `sdate`＝`voucher_start`（早於今天時送今天）；`edate`＝`voucher_end`
6. 依購物網回應：

| 購物網回應 | 名冊狀態 | `fail_reason`／`reason` | `result` |
|---|---|---|---|
| 成功（status 00） | `dispatched`，存 `dividend_id`、發放時間、發放人 | — | `dispatched` |
| E02 找不到會員（404） | `failed` | 「帳號尚未註冊」 | `failed` |
| E04 email 對到多個會員（409） | `failed` | 「帳號對應到多個會員」 | `failed` |
| E00 驗證失敗、E01 參數錯誤、E03 寫入失敗、逾時或連線失敗 | 不變（仍 `chosen`） | 「發放失敗，請稍後再試」 | `error` |

> 歸類原則：員工資料問題（重試也不會成功，需退回讓員工改帳號）→ `failed`；系統暫時問題（重試可能成功）→ `error`。購物網回應不在上表時依此原則歸類。

> 逾時風險：購物網可能已寫入但 ERP 沒收到回應。此時 ERP 狀態不變、福委可再按，有重複發放的可能；發錯只能請購物網人工處理（已知風險，福委已接受）。後端請在 log 保留每次呼叫購物網的請求與回應，供對帳。

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| results | array | 依 `items` 順序，每筆 `{id, result, reason}` |
| results[].id | number | 名冊紀錄 id |
| results[].result | string | `dispatched` 發放成功／`failed` 發放失敗（狀態已改 `failed`）／`error` 未發放（狀態不變） |
| results[].reason | string | `failed`／`error` 的原因；`dispatched` 為 `""` |

前端行為（供後端了解）：全部 `dispatched` → 關閉視窗、提示成功、重新載入名冊；有任何 `failed`／`error` → 視窗內只列出這些筆、標示警示圖示並顯示原因，「確認」停用，關閉視窗後重新載入名冊。

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "results": [
      { "id": 101, "result": "dispatched", "reason": "" },
      { "id": 104, "result": "failed", "reason": "帳號尚未註冊" }
    ]
  }
}
```

**錯誤情境**（整個請求失敗）

| 情境 | code | 說明 |
|---|---|---|
| 非當屆總幹事、主委，也未持有選單權限 10-3 | 05 | 「僅限總幹事、主委操作」 |
| 申請不存在或沒有名冊 | 05 | 「查無此名冊」 |
| `items` 為空或欄位缺漏 | 01 | 請求參數錯誤 |

### 9.7 退回

`PATCH welfare/subsidy_grants/return/{id}`

**限當屆總幹事、主委，或持有選單權限 10-3**。把名冊紀錄退回給員工，讓員工重新選擇方案（公司統一發放＋員工自選）或重新填寫帳號（方案已定的人），**不受開放期間限制**。前端按下後跳確認視窗，不另外填原因。

- 可退回的狀態：`failed`；或 `chosen` 且 `voucher_amount > 0` 且帳號為空（截止套用預設而沒有帳號的人）。
- 退回後狀態改 `returned`。`fail_reason`：`failed` 沿用發放失敗的原因；沒有帳號的人填「未填寫購物金帳號」。
- 寄 email 通知該員工（見 9.4 通知表）。
- 員工重新送出（9.3）後狀態回到 `chosen`，福委可再發放。

**Request**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| id | number | Y | 路由參數。名冊紀錄 id（9.1 `rows[].id`） |

**Request JSON**

```json
{}
```

**Response JSON**

```json
{ "code": "00", "msg": "ok", "data": {} }
```

**錯誤情境**

| 情境 | code | 說明 |
|---|---|---|
| 非當屆總幹事、主委，也未持有選單權限 10-3 | 05 | 「僅限總幹事、主委操作」 |
| 狀態不可退回（例如已是 `returned`、`dispatched`，或已有帳號的 `chosen`） | 05 | 「此筆不可退回」 |
| 名冊紀錄 id 不存在 | 05 | 「查無此名冊紀錄」 |

### 9.8 信件通知（2026-11-19 新增）

`POST welfare/subsidy_grants/notify`

**限當屆總幹事、主委，或持有選單權限 10-3**，**只限公司統一發放**（`grant_type=2`）的名冊；自行申請仍照 9.4 由後端自動寄。總幹事、主委在統計頁勾選員工（任何名冊狀態都可勾）、編輯主旨與內文後送出，所有收件人收到**同一份**主旨與內文。

**後端處理**（收到請求後同步完成 1～2，再回應；3 在背景執行）

1. 逐筆依員編查**目前**人員資料的 email：
   - 沒有 email → `mail_status` 改 `failed`，`mail_fail_reason`「無 Email」，不寄。
   - email 不符合格式 `^[^\s@]+@[^\s@]+\.[^\s@]+$` → `failed`，「Email 格式錯誤」，不寄。
   - 目前 `mail_status` 是 `sending`（前一次還沒寄完）→ 略過，紀錄不變，結果回 `skipped`。
   - 其餘 → `mail_status` 改 `sending`，`mail_fail_reason` 清為 `""`，排入寄送佇列。
2. 本次改為 `sending` 或 `failed` 的人，`notified_at` 都更新為本次請求時間。
3. 佇列**一人一封**寄出，收件人只有該員工本人（不用副本或密件副本合寄）：
   - 以公司 SMTP（`MAIL_MAILER`）的寄送結果判斷，不區分錯誤類型：
   - 寄送成功（SMTP 收下）→ `sent`。
   - 寄送失敗（SMTP 回錯誤、連線失敗、逾時或發生例外）→ 重試：第 2 次在第 1 次失敗 1 分鐘後、第 3 次在第 2 次失敗 5 分鐘後；共寄 3 次（含第一次）都失敗 → `failed`，`mail_fail_reason`「寄送失敗，請稍後重新寄送」。
   - 寄出後才退信的情況當下無法得知，狀態維持 `sent`（見上方信件狀態）。
   - **逾時保護**：排程每 5 分鐘檢查一次，`sending` 狀態從 `notified_at` 起超過 30 分鐘仍未結束（例如寄信程式中途中斷）→ `failed`，`mail_fail_reason`「寄送逾時，請重新寄送」；之後佇列若仍寄出，結果不再覆蓋。
4. 所有環境都寄到員工真實 email（同 9.4），不轉寄測試信箱。
5. 內文以 HTML 原樣寄出，後端只移除 `<script>`、`<iframe>` 標籤與 `on` 開頭的屬性（例如 `onclick`），不替換任何文字。信尾的補助申請列表連結由前端在送出前接在內文最後（見下方前端行為），後端不另外附加。

**Request（Body）**

| 欄位 | 型態 | 必填 | 說明 |
|---|---|---|---|
| application_id | number | Y | 申請 id |
| ids | array | Y | 勾選的名冊紀錄 id（9.1 `rows[].id`），至少 1 筆，不可重複 |
| subject | string | Y | 信件主旨，去掉前後空白後 1～500 字元 |
| content | string | Y | 信件內文（HTML）：福委在編輯器輸入的內容，加上前端接在最後的固定信尾（見下方前端行為）。福委輸入的部分去掉 HTML 標籤與空白後不可為空（前端檢查）；後端檢查整份 content 去掉 HTML 標籤與空白後不可為空 |

**Request JSON**

```json
{
  "application_id": 55,
  "ids": [101, 103, 104],
  "subject": "【福委會】2026中秋禮金 方案選擇通知",
  "content": "<p>親愛的同仁您好：</p><p>本次提供多種發送方案，請於指定期限內完成方案選擇。</p><p>活動名稱：2026中秋禮金<br>選擇期限：2026/09/01 - 2026/09/20</p><p>如需選擇方案、查詢補助申請明細或簽核進度，請至福委會補助申請頁面：<a href=\"https://erp.hsihung.com.tw/welfareCommittee/WC-subsidyApplication\">前往補助申請</a></p><p style=\"font-size:12px;opacity:0.6;\">本信件由系統自動發送，請勿直接回覆</p>"
}
```

**Response 欄位（data）**

| 欄位 | 型態 | 說明 |
|---|---|---|
| results | array | 依 `ids` 順序，每筆 `{id, result, reason}` |
| results[].id | number | 名冊紀錄 id |
| results[].result | string | `sending` 已排入佇列／`failed` 查無 email 或格式錯誤，沒有寄出／`skipped` 前一次還在寄送中，本次略過 |
| results[].reason | string | `failed` 為「無 Email」或「Email 格式錯誤」；`skipped` 為「前一次信件仍在寄送中」；`sending` 為 `""` |

**Response JSON**

```json
{
  "code": "00",
  "msg": "ok",
  "data": {
    "results": [
      { "id": 101, "result": "sending", "reason": "" },
      { "id": 103, "result": "failed", "reason": "無 Email" },
      { "id": 104, "result": "sending", "reason": "" }
    ]
  }
}
```

**錯誤情境**（整個請求失敗，任何一筆都不寄）

| 情境 | code | 說明 |
|---|---|---|
| 非當屆總幹事、主委，也未持有選單權限 10-3 | 05 | 「僅限總幹事、主委操作」 |
| 申請不存在或沒有名冊 | 05 | 「查無此名冊」 |
| 自行申請的名冊 | 05 | 「此申請不提供信件通知」 |
| `ids` 中有不屬於此申請的名冊紀錄 | 05 | 「查無此名冊紀錄」 |
| `ids` 為空或重複、`subject` 空白或超過 500 字元、`content` 沒有文字 | 01 | 欄位錯誤（`data.error.ids`／`subject`／`content`） |

**前端行為（供後端了解）**

- 統計頁表格最左欄勾選員工，勾選後按「信件通知」開視窗；沒勾選時按鈕停用。
- 視窗上方顯示將寄出（勾選的人中，9.1 `rows[].email` 有值且符合格式的人數）、收件對象（勾選人數）；福委填主旨、編輯內文後按「送出」呼叫 9.8（只有一步，不另列排除名單）。
- 預設內文帶入項目名稱與開放選擇期間（`choose_start`～`choose_end`），不含連結。
- 送出時前端在內文最後接上固定信尾（福委在編輯器裡看不到、不能修改；網域取目前網站）：
  - 「如需選擇方案、查詢補助申請明細或簽核進度，請至福委會補助申請頁面：前往補助申請」，「前往補助申請」連到 `https://{網域}/welfareCommittee/WC-subsidyApplication`。
  - 下一行灰色小字「本信件由系統自動發送，請勿直接回覆」。
- 送出成功後提示「送出成功」、關閉視窗並重新載入 9.1。實際排除以後端 `results` 為準。

---

## 變更紀錄

| 日期 | 版本 | 說明 |
|---|---|---|
| 2026-08-21 | v1.20260821 | 初版：公佈欄、補助申請、項目管理、募獎、獎項清單、人員管理共 27 支 API |
| 2026-08-21 | v1.20260821-2 | 補助對象擴充為 5 種；部門改用現有部門元件 |
| 2026-08-21 | v1.20260821-3 | 項目管理 `targets` 改群組制 |
| 2026-08-21 | v1.20260821-4 | `datetime` 改名 `date`；人員欄位統一為 `{name, code, division}` |
| 2026-08-21 | v1.20260821-5 | 移除公佈欄 `blocks[].sort` |
| 2026-08-21 | v1.20260821-6 | 新增排獎四支 API |
| 2026-08-24 | v1.20260824 | 文件搬移，內容無異動 |
| 2026-08-26 | v1.20260826 | 「輔助申請」正名為「補助申請」 |
| 2026-09-01 | v1.20260901 | 公佈欄 `publisher` 改 `created_by`；列表新增 `page_size`／`status`／`created_by` |
| 2026-09-02 | v1.20260902 | 人員管理：編輯／刪除權限規則、委員改傳員編、新增明細與刪除 API |
| 2026-09-07 | v1.20260907 | 項目管理列表新增申請方式、金額、年資、啟用狀態篩選 |
| 2026-09-08 | v1.20260908 | 補助申請狀態新增審核中、結案 |
| 2026-09-09 | v1.20260909 | 補助申請狀態、委員、審核結果改英文代碼；編號格式改 26090801 |
| 2026-09-14 | v1.20260914 | 公佈欄 `status` 改英文代碼；補助申請新增狀態列舉表與合法轉換表 |
| 2026-09-14 | v1.20260914-2 | `blocks[].type`、`fields[].type` 改英文代碼；項目 `enabled` 改名 `status` |
| 2026-09-15 | v1.20260915 | 依 Figma 複核：公佈欄狀態轉換與過期發佈規則、補助申請 `review_status`／`reviews`、檔案限制、`fields[].type` 新增 textarea 等 |
| 2026-09-15 | v1.20260915-2 | 拍板事項寫入（Q-02～Q-23）：後台權限表、草稿規則、簽核例外規則、`skip`、財委不審申請等 |
| 2026-09-23 | v1.20260923 | 補件代碼 `return` 改 `supplement` |
| 2026-10-01 | v1.20261001 | 獎項部門改 `department` 物件；排獎組合改前端計算，新增 `price_twd` 與庫存驗證 |
| 2026-10-02 | v1.20261002 | 自動排獎改版：新增 `value`、`group_count`；6.5 改批次儲存 |
| 2026-10-06 | v1.20261006 | 部門篩選改前綴比對，存申請當下的部門快照 |
| 2026-10-14 | v1.20261014 | 新增 `updater` 更新規則；項目啟停用免確認、啟用中不可刪除 |
| 2026-10-22 | v1.20261022 | 待處理關卡簽核人改依當屆名單即時帶出 |
| 2026-10-27 | v1.20261027 | 年資改以月計；募獎新增開放狀態（4.5）；獎項新增 `type`、一般員工權限與刪除規則 |
| 2026-11-02 | v1.20261102 | 募獎新增開放期間 |
| 2026-11-02 | v1.20261102-2 | 新增自動發送（已由 v1.20261105 取代） |
| 2026-11-05 | v1.20261105 | 補助項目改版：公司統一發放改走申請與簽核；項目改正職／非正職金額、正職判斷、發送方式與方案 `plans`；新增 §9 名冊與員工選擇 |
| 2026-11-06 | v1.20261106 | 喜鴻購物金發放：名冊狀態改版、自行申請購物金名冊、9.6 發放、9.7 退回；項目新增購物金有效期限 |
| 2026-11-10 | v1.20261110 | 獎項類型擴充為 6 種 |
| 2026-11-17 | v1.20261117 | 2.1 個人列新增 `submitter` |
| 2026-11-19 | v1.20261119 | 公司統一發放通知信改由統計頁手動寄（9.8），新增信件狀態；所有環境寄真實 email |
| 2026-11-19 | v1.20261119-2 | 9.4 新增名冊部門規則 |
| 2026-11-20 | v1.20261120 | 9.6 新增「綁定 Email 不符」歸類為 `failed` |
| 2026-12-01 | v1.20261201 | 補助申請新增正職、非正職人數 `regular_headcount`／`nonregular_headcount`（各為 0 以上整數、合計至少 1 人，前端依申請人身分預設 1／0 或 0／1）；`amount`、`plan.amount` 與自行申請購物金名冊金額、發放點數依兩種人數計算 |
| 2026-12-02 | v1.20261202 | 持有選單權限 10-3 福委管理的帳號，權限等同總幹事、主委（2.6 審核除外）：2.1／2.4 回全部申請、2.2 可申請公司統一發放項目、9.1 可查名冊、9.6～9.8 可發放／退回／寄信；4.1 回全部募獎（含未開放），5.1 回所有人的獎項，5.3／5.4 可改刪他人獎項，未開放的募獎也可操作。權限表新增 10-3 列；委員、財委的募獎／獎項清單／排獎改為比照一般員工 |
| 2026-12-03 | v1.20261203 | 自行申請改在送出時填喜鴻購物網帳號：2.2／2.3 新增 `account`、2.4 回 `account`；主委同意後名冊直接為 `chosen`，不再寄填帳號通知（舊申請沿用舊規則）。項目新增申請類型 `apply_type`（1 單次申請／2 重複申請，只有公司統一發放；既有資料補 1）：重複申請不限有效申請筆數、有申請後仍可編輯；單次申請建立有效申請時後端自動停用項目，期間 3.6 不可啟用。公司統一發放申請送出時存項目設定快照，9.4 依快照產生名冊。2.2 新增「項目已停用」檢查（2.3 不檢查）。新增 3.7 項目歷程（3.2 新增、3.4 編輯時由後端寫入異動文字）。2.1 明確規定自行申請的名冊不回 `auto` 個人列 |
| 2026-12-04 | v1.20261204 | 3.7 異動文字規則改為後端實作的寫法（「{欄位}從「舊值」改為「新值」」，含舊值；日期區間用「～」）；2.2 註明先檢查「項目已停用」再檢查「已有有效申請」，單次申請項目重複送出回「此項目已停用，無法申請」；2.4 新增 `regular_amount`／`nonregular_amount`（送出時的正職、非正職單人金額快照），供明細頁顯示請款金額拆分 |
| 2026-12-08 | v1.20261208 | 購物金發放不再要求員工在購物網綁定消費者帳號：購物網只依員工填的 Email 發放（比照購物網後台「手動發放紅利」以會員 E-mail 匯入），9.6 移除「員工綁定的消費者 Email 與請求不符」，也不會再出現「員工尚未綁定消費者帳號」。§9 章首連到新增的購物網 API 文件 `bestselection-dividend-api.md` |
| 2026-12-15 | v1.20261215 | 新增補助申請簽核通知信（§2 章首）：送出、補件重送寄給當屆總幹事，總幹事同意後寄給當屆主委（主委自己的申請直接寄主委）；主委同意、不同意、退回補件寄給申請人。2.2、2.3、2.6 補後端副作用說明，9.4 通知表註明簽核通知另見 §2 |
| 2026-12-17 | v1.20261217 | 獎項新增簽收：§5 章首加簽收規則；5.1 `rows[]` 新增 `signed`／`signer`／`creator`；新增 5.5 單筆明細、5.6 簽收／取消簽收；5.3、5.4 已簽收的獎項一律回 05 |
| 2026-12-17 | v1.20261217-2 | 已簽收的獎項改為總幹事、主委、持有 10-3 仍可編輯（§5 章首、5.3）：福委收到獎項後會更正品項等資料，簽收只是收到物品的紀錄；其他人編輯已簽收的獎項仍回 05「此獎項已簽收，不可修改」，刪除仍一律不可（5.4 不變） |
| 2026-12-18 | v1.20261218 | 新增獎項簽收歷程（§5 章首「簽收歷程」）：5.6 每次簽收／取消簽收成功寫一筆，記錄操作人、時間、動作與操作當下的當屆身分；5.5 新增 `sign_logs`（新到舊）。新增前已簽收的獎項補一筆簽收歷程 |
