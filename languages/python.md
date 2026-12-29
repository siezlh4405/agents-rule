# Python Coding Guidelines

## 1. 版本相容性

- 撰寫程式碼前，必須先檢查 `pyproject.toml`、`.python-version` 或專案設定檔確認 Python 版本。
- 僅可使用專案版本支援的語法：
  - Python 3.10+：Union 型別一律使用 `X | Y` 與 `X | None`。
  - Python 3.9+：內建容器泛型一律使用 `list[str]`、`dict[str, int]`，不從 `typing` 匯入 `List`、`Dict`。
  - 舊版 Python：依專案版本改用 `typing.Optional`、`typing.Union` 等相容寫法。

## 2. 型別與資料模型

- 所有公開函式、方法的參數與回傳值必須加上 Type Hints。
- **禁止**濫用 `Any`；僅允許在接收動態外部資料的邊界使用，且必須在該邊界內立即驗證並轉為明確型別。
- 結構化資料一律使用 `dataclass`、`TypedDict`、`NamedTuple` 或專案既有的資料驗證套件（如 Pydantic），禁止傳遞結構不明的深層巢狀 `dict`。

## 3. 語言慣例與資源管理

- 檔案、網路連線、資料庫 Session、Lock 等資源一律使用 `with`（Context Manager）管理生命週期。
- 檔案路徑操作一律使用標準庫 `pathlib.Path`，禁止使用 `os.path` 或手動拼接路徑字串。
- 字串格式化一律使用 f-string；但 `logging` 呼叫必須使用參數化格式（例如 `logger.info("user=%s", user_id)`），禁止在 log 呼叫中預先組裝 f-string。
- 單層簡單轉換使用 list/dict/set comprehension 或 generator expression；超過一層巢狀或包含多組條件時，必須改寫為一般 `for` 迴圈。

## 4. 禁止的反模式（Anti-patterns）

- **禁止可變預設參數**：不得撰寫 `def fn(items: list[str] = [])` 或 `= {}`；一律預設為 `None` 並在函式內初始化。
- **禁止裸 `except:`**：捕捉例外必須明確指定例外型別（如 `except ValueError:`），不得無差別攔截 `BaseException`。
- **檢查 `None` 一律使用身份比較**：必須寫 `is None` / `is not None`，禁止使用 `== None` 或 `!= None`。
- **禁止萬用匯入**：不得使用 `from module import *`。

## 5. 執行環境與驗證工具鏈（uv）

- 套件管理、腳本執行與測試一律使用 **`uv`**（例如 `uv run`、`uv sync`、`uv add`）。
- **禁止**直接使用裸 `python`、`pip`、`pip install`、`poetry` 或手動啟用 virtualenv。
- 修改完成後，必須透過 `uv run` 執行專案既有的檢查與測試（例如 `uv run ruff check`、`uv run ruff format --check`、`uv run mypy`、`uv run pytest`）並確認全部通過。
