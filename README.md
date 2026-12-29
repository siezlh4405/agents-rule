# AI Coding Guidelines

集中維護專案用的 AI Coding Guidelines 範本庫，設計上與 Global `AGENTS.md`（行為紀律層）互補、不重複。

## 目錄結構

```text
.
├── README.md
├── base/
│   ├── coding-general.md    # 跨語言通用寫碼與安全規範
│   └── git.md               # Git 操作限制與 Conventional Commits 規範
├── languages/
│   ├── python.md            # Python 規範（PEP 8 / Type Hints / Ruff）
│   ├── angular.md           # Angular & TypeScript 規範（Signals / RxJS）
│   ├── java.md              # Java 規範（Effective Java / Modern JDK）
│   └── html-css.md          # HTML & CSS 規範（Semantic / A11y / Modern CSS）
└── templates/
    ├── .editorconfig        # 跨語言通用排版設定範本（複製到專案根目錄使用）
    ├── .prettierrc          # 前端 Prettier 排版設定範本（JS / TS / Angular / HTML / CSS）
    ├── ruff.toml            # Python Ruff Linter & Formatter 範本
    └── checkstyle.xml       # Java Checkstyle 靜態檢查範本（4 spaces / 120 chars）
```

## 專案取用方式

### 方式一：參考索引法（推薦，適合多語言或中大型專案）

將需要的規範檔複製到專案的 `.agents/guidelines/`，並在專案根目錄的 `AGENTS.md` 加上索引：

```markdown
## Guidelines

撰寫或修改程式碼前，必須先閱讀並遵守對應規範：
- 通用寫碼規範：`.agents/guidelines/coding-general.md`
- 語言規範：`.agents/guidelines/<language>.md`
- 執行 git 操作或撰寫 commit message 前，必須先閱讀：`.agents/guidelines/git.md`
```

日後範本庫更新時，直接覆蓋對應檔案即可。

### 方式二：單檔合併法（適合單一語言小型專案）

直接將 `base/coding-general.md` 與對應語言規範的內容貼入專案根目錄的 `AGENTS.md`。

### 方式三：子目錄覆蓋法（適合前後端分離 / Monorepo）

- 專案根目錄 `AGENTS.md`：放通用規範與專案指令。
- 子目錄（例如 `backend/AGENTS.md`、`frontend/AGENTS.md`）：將對應語言規範複製並命名為 `AGENTS.md`。

## 設計原則與參考來源

- **設計原則**：高訊噪比、精簡篇幅、採用強制語氣（必須 / 禁止 / 不得），不重抄各語言官方基礎語法；排版交給專案既有的 Formatter / Linter。
- **工程規範參考**：
  - *Clean Code*（Robert C. Martin）、*Refactoring*（Martin Fowler）、*The Pragmatic Programmer*、*Code Complete*
  - Google Style Guides、SonarQube 認知複雜度規則
  - OWASP Top 10 & OWASP Cheat Sheet Series（Injection、XSS、Secrets、Error Handling & Logging）
  - AI Coding Agent 最佳實踐（Anthropic / OpenAI `AGENTS.md` 指南）
- **各語言規範參考**：
  - **Python**：PEP 8、PEP 484 / 585 / 604、Google Python Style Guide、Ruff / flake8-bugbear
  - **Angular & TypeScript**：Angular 官方 Style Guide & 現代文件（Standalone / Control Flow / Signals）、TypeScript Strict Mode、RxJS Best Practices
  - **Java**：*Effective Java*（3rd Edition）、Google Java Style Guide、Spring 官方文件
  - **HTML & CSS**：MDN Web Docs、W3C WCAG 2.1（AA）、Google HTML/CSS Style Guide
- **搭配建議**：本庫預設與 Global 行為規範（如 `andrej-karpathy-skills`）互補使用，不重複定義思考流程、簡潔原則與修改範圍限制。

