# Commit 規範

本專案採用接近業界常見的 Conventional Commits 格式，讓提交紀錄能清楚呈現每次變更的目的、範圍與影響。

## Commit Message 格式

```text
<type>(<scope>): <subject>

<body>

<footer>
```

其中 `scope`、`body`、`footer` 可視情況省略。

## 標題規則

- 使用英文小寫 `type`。
- `subject` 使用簡短明確的祈使句或描述句。
- 標題建議控制在 72 個字元以內。
- 標題結尾不加句號。
- 一個 commit 盡量只描述一個主要目的。

## 常用 Type

- `feat`：新增功能、研究模組或新的實驗流程。
- `fix`：修正錯誤、文件錯字或錯誤設定。
- `docs`：新增或更新文件、研究筆記、README、規範。
- `refactor`：重構既有程式碼或資料夾結構，不改變外部行為。
- `test`：新增或更新測試。
- `chore`：維護性工作，例如設定檔、工具、格式化、依賴更新。
- `perf`：效能優化，例如推論速度、記憶體使用量改善。
- `experiment`：新增或調整研究實驗、benchmark、評估流程。
- `report`：新增或更新論文閱讀報告、survey、實驗分析結果。
- `data`：新增或更新資料集、文獻 metadata、實驗輸出摘要。

## 建議 Scope

- `readme`：專案 README。
- `reference`：候選論文、引用資料與文獻來源。
- `reports`：論文閱讀報告與 survey。
- `docs`：專案規範與流程文件。
- `experiment`：實驗設計與 benchmark。
- `runtime`：推論 runtime、部署或硬體相關設定。
- `model`：模型、壓縮、量化或能力強化相關變更。

## 範例

```text
docs(readme): add research scope and project structure
```

```text
report(quantization): add AWQ paper reading notes
```

```text
experiment(runtime): add local latency benchmark plan
```

```text
perf(inference): optimize KV cache memory usage
```

## Body 撰寫建議

當標題不足以說明脈絡時，可以在 body 補充：

- 這次變更的背景。
- 主要修改內容。
- 對研究流程、實驗結果或部署方式的影響。
- 尚未完成或需要後續追蹤的事項。

範例：

```text
docs(reference): add paper collection workflow

Define folders for candidate papers, citation metadata, and reading
reports so future literature review work follows a consistent process.
```

## Footer 撰寫建議

footer 可用於標註 issue、breaking change 或特殊說明。

```text
Refs: #12
```

```text
BREAKING CHANGE: change experiment output directory format
```

## 本專案建議提交粒度

- README、資料夾規劃、規範文件可以各自獨立提交。
- 單篇論文閱讀報告建議一篇論文一個 commit。
- 跨論文 survey 可依主題或章節階段提交。
- 實驗程式碼與實驗結果摘要建議分開提交，避免 diff 過大。
- 大型 PDF、模型權重、原始實驗輸出若檔案過大，應先確認是否需要 Git LFS 或改用外部儲存。

