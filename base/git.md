# Git & Commit Guidelines

## 1. Commit 格式（Conventional Commits）

- **格式**：`<type>(<scope>): <subject>`（`scope` 選填，單一模組或小改動直接省略）。
- **允許的 `type`**：僅限使用 `feat`、`fix`、`refactor`、`docs`、`test`、`chore`、`style`。
- **Subject 規則**：
  - 一律使用**英文**、祈使句（例如 `add`, `fix`, `remove`）、首字母小寫、結尾不加句號。
  - **不得超過 72 字元**，必須一眼看出這次改動的核心目的。
- **Body 規則（保持精簡）**：
  - **預設不寫 body**；單行標題已能說清楚時直接結束。
  - 僅在有 Breaking Change 或單靠標題無法說明「Why」時才加 body，且**不得超過 3 點條列**，禁止長篇流水帳。

## 2. 拆分原則（Atomic Commits）

- **一筆 Commit 只做一件事**：功能開發、修 bug、重構、排版、文件更新**必須分開 commit**，禁止把多個無關任務打包成單一 commit。
- **主動依任務拆 Commit**：完成各個獨立子任務並通過驗證後，可主動建立對應的本地 commit。
- **精準 Stage**：**禁止**使用 `git add .` 或 `git add -A` 盲目加入所有檔案；必須明確指定檔案（`git add <file>`），並在 commit 前執行 `git status` 與 `git diff --staged` 確認只包含該次任務的改動。
- **禁止提交敏感與暫存檔案**：不得將 `.env`、金鑰、憑證、log、編譯產物或本機暫存檔納入 commit。

## 3. Git 操作安全限制

- **絕對禁止自行 `git push`**：未經使用者明確指示，**禁止執行 `git push`**。
- **禁止破壞性與改寫歷史指令**（除非使用者明確指定）：
  - 禁止 `git push --force`（含 `-f`）、`git reset --hard`、`git clean -fd`、`git checkout -- .`。
  - 禁止對已推送至遠端的分支執行 `git rebase` 或 `git commit --amend`。
- **禁止繞過檢查**：禁止使用 `--no-verify` 跳過 git hooks（如 pre-commit、commit-msg）。
- **保護主分支**：不得在未經指示的情況下直接修改或推送至保護分支（如 `main`、`master`、`production`）。
