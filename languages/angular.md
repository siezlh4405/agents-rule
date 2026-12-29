# Angular & TypeScript Coding Guidelines

## 1. 版本與架構對齊

- 撰寫程式碼前，必須先檢查 `package.json` 的 `@angular/core` 與 `typescript` 版本：
  - **Angular v17+**：優先使用 Standalone Components、內建控制流（`@if`、`@for`、`@switch`）與 Signals（`signal`、`computed`、`input`、`output`）。
  - **Angular v16 以下**：嚴格遵循專案既有的 NgModule 與 `*ngIf` / `*ngFor` 慣例，禁止混用版本不支援的語法。

## 2. TypeScript 嚴格規範

- **禁止使用 `any`**：未知型別一律使用 `unknown`，並透過 Type Guard 或型別驗證縮小範圍後再操作。
- 所有公開 API、Service 方法與 Component I/O 必須具備明確的型別宣告，優先使用 `interface` 或 `type` 定義資料模型。
- 類別中不需重新賦值的成員必須標記 `readonly`；依賴注入遵循專案既有一致風格（v16+ 優先使用 `inject()` 或統一 constructor DI）。

## 3. Component 與 Template 規範

- **關注點分離**：Component 僅負責畫面呈現與互動狀態協調；API 呼叫、商業邏輯與跨元件狀態管理必須抽離至 Service 或 Store。
- 在專案架構允許下，Component 優先採用 `ChangeDetectionStrategy.OnPush`。
- **禁止在 Template 中呼叫函式**：不得在模板綁定會隨變更偵測重複執行的 method（事件處理如 `(click)` 除外）；改用 `computed` Signal、Pure Pipe 或預先計算屬性。
- 列表渲染必須提供唯一識別：`@for` 必須搭配穩定的 `track` 表達式（舊版 `*ngFor` 必須搭配 `trackBy`），禁止以陣列索引作為可變動列表的唯一 key。

## 4. 非同步與 RxJS 記憶體安全

- Template 消費 Observable 一律優先使用 `async` pipe 或 `toSignal()`。
- **禁止記憶體洩漏**：所有手動 `subscribe()` 必須透過 `takeUntilDestroyed()`、`DestroyRef` 或明確退訂機制釋放，禁止留下未清理的訂閱。
- **禁止巢狀 `subscribe()`**：相依的非同步串接一律改用高階運算子（`switchMap`、`concatMap`、`mergeMap`、`exhaustMap`）。

## 5. 命名與驗證工具鏈

- 檔案命名一律使用 `kebab-case`，並遵循專案既有的後綴慣例（例如 `.component.ts`、`.service.ts`）。
- 修改完成後，必須執行專案既有的檢查與建置指令（例如 `ng lint`、`ng build`、`ng test`）並確認全部通過。
