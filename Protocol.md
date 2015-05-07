## Flow

- 使用 [Guides wiki @GitHub](https://github.com/MDev-tw/Guides/wiki) 制訂通用標準及規範。
- 使用 [Hackpad](https://mdev.hackpad.com) 收集各式資源。
- 使用 Evernote 撰寫筆記。
- 使用 Slack 進行團隊討論。

### Asynchronous (異步)

- 夥伴工作時，請勿直接衝去找他談話、問問題，如此會打斷對方手上的工作或專注力 (除非是在同一張桌子共同作業可以直接對話、喊人)。應該以私訊請求討論、或完整描述問題狀況，待其工作到一段落時再處理。
- 非必要儘量不召開實體會議，若可以線上討論就線上討論，讓不在場的人也可以部分參與，並能直接留下電子化記錄以利日後回顧。

#### Callback (回呼)

- 收到夥伴私訊，或在工作頻道被 cue，若狀況許可應立即回應。就算無法立刻處理，也要讓發話者知道你知道了。
- 手上的工作若完成或遇到障礙，要立即通報讓大家知道。又或是記得更新專案管理系統中的任務狀態、push code。

## Git

無論如何，在專案之初就使用 Git 做版本控管。Project 剛 new 出來第一時間就要立即 git init 然後 commit，再做其他事。

### Committing Code

- 撰寫有意義的 commit message，儘量解釋更動的原因、方法，而不是描述更改的內容。
- Commit message 的首行為 summary，即該 commit 的扼要描述，不應超過 50 字，首字不得大寫、行末無需加上句號。
- Commit message 若有第二行則必為空行，其他詳細說明應由第三行開始寫起。
- 使用 [Semantic Commit Messages](http://seesparkbox.com/foundry/semantic_commit_messages) 時，首行格式應遵守 `Type: summary` 格式—— type 首字大寫，與一般 commit 區隔以便日後搜尋。可以使用的 type 與其意義如下：
  - `Feature: ` - 完成新功能。
  - `Docs: ` - 沒有更動程式碼，純粹新增註解或文件。
  - `Fix: ` - 修復 bug。
  - `Refactor: ` - 在不影響功能或無需改寫測試的情況下重構程式。
  - `Style: ` - 修正不良的 coding style，而沒有實際改動程式邏輯。
  - `Test: ` - 增加自動化測試。
  - `Deprecated: ` - 移除棄用的功能。

範例：

```
Refactor: kill N+1 query in User#owns_active_groups?

There was an N+1 query firing when we checked if a `user` owns
any `group` with more then one post.

This change refactors the check to a single query. It may make sense later to
move this query elsewhere entirely.
```

### Maintaining Repo

- 避免將專屬於個人使用的檔案 commit 進 repo。
- 避免將大檔案 (> 1MB) 納入版本控管。需要加入圖片時，請盡可能只放入最終成品、且壓縮過的檔案。
- 開 feature-branch 來寫新功能。
- 在 branch 上工作時，持續的 rebase 或 merge 來自 master 的變更，並及時解決整合問題。

## Server-Side Programming

- 遵守 [The Twelve-Factor App](http://12factor.net/) 宣言，使你的程式容易被其他人部署、相容於主流平台，易於維運並且保留水平擴展性。
- 由環境變數 (environment variable) 讀入所有因環境而異的配置 (config)，或不可放進版本控管中的秘密內容，例如資料庫連線資訊、第三方 API 的 secret key ...。
- 將範例的環境變數配置檔案 (例如 `.sample.env`) 納入版本控管中。

### 環境變數

增加新使用的環境變數時，需要檢查並更新的檔案 (若有)：

- `.sample.env` (範例配置)
- `app.json` ([app.json](https://github.com/app-json/app.json) 中的環境變數描述)

### Rails

[[Rails Protocol]]