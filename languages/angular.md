# Angular & TypeScript Coding Guidelines

## 1. 版本與架構對齊

- 撰寫程式碼前，必須先檢查 `package.json` 的 `@angular/core` 與 `typescript` 版本：
  - **Angular v17+**：一律使用 Standalone Components、內建控制流（`@if`、`@for`、`@switch`）與 Signals（`signal`、`computed`、`input`、`output`）；若舊專案仍全面使用 NgModule，則沿用既有架構，不得在同模組內混搭。
  - **Angular v16 以下**：嚴格遵循專案既有的 NgModule 與 `*ngIf` / `*ngFor` 慣例，禁止混用版本不支援的語法。

## 2. TypeScript 嚴格規範

- **禁止使用 `any`**：未知型別一律使用 `unknown`，並透過 Type Guard 或型別驗證縮小範圍後再操作。
- 所有公開 API、Service 方法與 Component I/O 必須具備明確的型別宣告；資料模型必須抽出為具名 `interface` 或 `type`，禁止在多處重複撰寫匿名物件型別。
- 類別中不需重新賦值的成員必須標記 `readonly`。
- **依賴注入（DI）**：專案已有既定風格時，一律沿用現有寫法；若為新專案或無既定慣例，Angular v16+ 一律使用 `inject()`（搭配 `private readonly`），v15 以下一律使用 constructor DI。**禁止在同一檔案混用兩種 DI 寫法。**

## 3. Component 與 Template 規範

- **關注點分離**：Component 僅負責畫面呈現與互動狀態協調；API 呼叫、商業邏輯與跨元件狀態管理必須抽離至 Service 或 Store。
- 新增 Component 一律採用 `ChangeDetectionStrategy.OnPush`，除非專案既有架構明確依賴預設變更偵測。
- **禁止在 Template 中呼叫函式**：不得在模板綁定會隨變更偵測重複執行的 method（事件處理如 `(click)` 除外）；改用 `computed` Signal、Pure Pipe 或預先計算屬性。
- 列表渲染必須提供唯一識別：`@for` 必須搭配穩定的 `track` 表達式（舊版 `*ngFor` 必須搭配 `trackBy`），禁止以陣列索引作為可變動列表的唯一 key。

## 4. 非同步與 RxJS 記憶體安全

- **禁止為模板顯示而手動 `subscribe()`**：使用 Signals 架構時一律透過 `toSignal()` 轉換，否則一律在模板中使用 `async` pipe。
- **禁止記憶體洩漏**：所有手動 `subscribe()` 必須透過 `takeUntilDestroyed()`、`DestroyRef` 或明確退訂機制釋放，禁止留下未清理的訂閱。
- **禁止巢狀 `subscribe()`**：相依的非同步串接一律改用高階運算子（`switchMap`、`concatMap`、`mergeMap`、`exhaustMap`）。

## 5. 命名與驗證工具鏈

- 檔案命名一律使用 `kebab-case`，並遵循專案既有的後綴慣例（例如 `.component.ts`、`.service.ts`）。
- 修改完成後，必須執行專案既有的檢查與建置指令（例如 `ng lint`、`ng build`、`ng test`）並確認全部通過。
