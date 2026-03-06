<!--
Sync Impact Report
- 版本變更: 模板預設值（未定義） -> 1.0.0
- 調整原則:
	- 模板原則 1 -> 一、需求與規格優先
	- 模板原則 2 -> 二、TDD（Red-Green-Refactor）為強制流程
	- 模板原則 3 -> 三、Git 狀態檢查為階段門檻
	- 模板原則 4 -> 四、規格檔保護與任務可追蹤
	- 模板原則 5 -> 五、預設交付策略與文件節制
- 新增章節:
	- 技術與交付約束
	- 開發流程與品質門檻
- 移除章節:
	- 無
- 模板同步狀態:
	- ✅ .specify/templates/plan-template.md
	- ✅ .specify/templates/spec-template.md
	- ✅ .specify/templates/tasks-template.md
	- ✅ .github/agents/speckit.implement.agent.md
	- ✅ .github/skills/speckit-implement.agent/SKILL.md
	- ✅ .github/agents/speckit.tasks.agent.md
	- ✅ .github/skills/speckit-tasks.agent/SKILL.md
	- ⚠ .specify/templates/commands/*.md（目錄不存在，無需更新）
- 後續 TODO:
	- 無
-->

# vibe02 專案憲章

## Core Principles

### 一、需求與規格優先
所有實作 MUST 先對齊 `spec.md`、`plan.md` 與 `tasks.md`，再進行程式變更。
若需求與現況衝突，MUST 先更新規格後再改碼。理由：降低返工與需求漂移。

### 二、TDD（Red-Green-Refactor）為強制流程
功能開發 MUST 採用 TDD，順序 MUST 為 Red -> Green -> Refactor。
每個故事或變更批次 MUST 先有失敗測試，再進入最小可行實作，最後重構且保持測試全綠。
理由：確保需求可驗證、降低回歸風險。

### 三、Git 狀態檢查為階段門檻
開發流程 MUST 至少在三個時點執行 `git status` 並確認結果合理：開始前、重大變更後、
結束前。若檢查結果異常，MUST 先處理再繼續。理由：避免混入非預期變更與遺漏提交。

### 四、規格檔保護與任務可追蹤
Implement 階段 MUST 隨進度即時更新 `tasks.md` 核取方塊（完成即標記為 X）。
同階段 MUST NOT 刪除或覆蓋規格文件（特別是套用框架模板時的覆蓋行為），
包含 `spec.md`、`plan.md`、`tasks.md` 及相關設計產物。理由：維持可追溯性與審計性。

### 五、預設交付策略與文件節制
若專案屬網站型態且未被使用者明確指定其他架構，MUST 預設為可部署至 GitHub Pages
的前端靜態網站。除非使用者明確要求，MUST NOT 新增僅用於「變更紀錄」或
「工作總結」的新 Markdown 文件。理由：降低維護成本並聚焦可交付成果。

## 技術與交付約束

- 需求未指定後端時，網站專案預設採靜態前端方案（HTML/CSS/JS 或等價靜態框架輸出）。
- 需新增文件時，應優先更新既有規格或 README，而非擴增重複性紀錄檔。
- 任何自動化腳本或模板套用流程，必須包含規格檔存在檢查與防覆蓋策略。

## 開發流程與品質門檻

1. 開始前：確認規格檔齊備，執行 `git status`，記錄或確認工作樹狀態。
2. 實作中：依 `tasks.md` 執行；每個任務遵循 Red -> Green -> Refactor；完成即勾選。
3. 重大變更後：再次執行 `git status` 與對應測試，確認無非預期差異。
4. 結束前：最終 `git status`、全測試或目標測試通過、規格檔未被刪除或覆蓋。

## Governance

本憲章高於一般工作習慣與臨時流程。修訂憲章 MUST 透過明確變更提案，並同步檢查
`.specify/templates/` 與相關代理/技能指引是否一致。

版本政策採語意化版本：
- MAJOR：移除或重定義既有原則，造成治理不相容。
- MINOR：新增原則或新增強制章節/門檻。
- PATCH：不改變治理語意的文字澄清或錯字修正。

每次規劃、任務分解與實作前後都 SHOULD 進行憲章符合性檢查；若發現違反 MUST 條款，
該變更不得視為完成。

**Version**: 1.0.0 | **Ratified**: 2026-03-06 | **Last Amended**: 2026-03-06
