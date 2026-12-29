# Java Coding Guidelines

## 1. 版本相容性

- 撰寫程式碼前，必須先檢查 `pom.xml` 或 `build.gradle` 確認目標 JDK 版本。
- 僅可使用專案 JDK 支援的語法：
  - **Java 17+**：值物件與 DTO 一律優先使用 `record`；適時使用 `switch` expression、Text Blocks 與 `instanceof` pattern matching。
  - **舊版 JDK（如 Java 8 / 11）**：不得使用高版本語法或 API。

## 2. 不可變性與 Null 安全

- 優先設計不可變物件：不需重新賦值的欄位必須宣告為 `final`，集合回傳優先使用不可變集合（`List.of()`、`Collections.unmodifiable*`）。
- **集合禁止回傳 `null`**：無資料時必須回傳空集合（如 `List.of()` 或 `Collections.emptyList()`）。
- **`Optional<T>` 使用規則**：
  - 僅作為方法回傳值使用，**禁止**用於類別欄位、方法參數或集合元素。
  - **禁止**在未確認有值前直接呼叫 `.get()`；必須使用 `orElse`、`orElseGet`、`orElseThrow` 或 `map`/`ifPresent`。

## 3. 物件設計與資源管理

- 所有實作 `AutoCloseable` 的資源（I/O Stream、JDBC Connection / PreparedStatement / ResultSet）一律使用 `try-with-resources` 管理，禁止手動在 `finally` 關閉。
- 比較物件或字串相等一律使用 `Objects.equals(a, b)` 或 `.equals()`，**禁止**使用 `==` 比較非基本型別。
- 覆寫父類別或介面方法時，必須加上 `@Override`。
- 依賴注入（如 Spring / Jakarta EE）一律使用 **Constructor Injection**，**禁止**使用 Field Injection（例如在欄位上直接使用 `@Autowired`）。

## 4. 禁止的反模式（Anti-patterns）

- **禁止萬用匯入**：不得使用 `import package.*;`（Star Import）。
- **禁止使用 `System.out.println` / `printStackTrace()`**：日誌輸出必須使用專案既有的 Logging 框架（如 SLF4J）。
- **禁止在迴圈中以 `+` 拼接字串**：改用 `StringBuilder` 或 `String.join`。
- **禁止捕捉過於寬泛的例外**：不得無故捕捉 `Exception` 或 `Throwable`，必須處理具體例外型別並保留原始 cause。

## 5. 驗證工具鏈

- 修改完成後，必須執行專案既有的建置、測試與靜態檢查指令（例如 `mvn test` / `./gradlew check`、Checkstyle / Spotless）並確認全部通過。
