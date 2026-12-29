# HTML & CSS Coding Guidelines

## 1. 語意化 HTML（Semantic HTML）

- 必須依據內容語意選用對應標籤（`<header>`、`<nav>`、`<main>`、`<section>`、`<article>`、`<footer>`、`<button>`、`<a>`）。
- **禁止**使用 `<div>` 或 `<span>` 綁定點擊事件來冒充按鈕或連結：觸發頁面內動作一律用 `<button type="button">`，導向 URL 一律用 `<a href="...">`。
- 標題層級（`<h1>`～`<h6>`）必須依文件結構順序使用，**禁止**為了視覺字級大小而跳階；每頁僅保留一個 `<h1>`。

## 2. 無障礙基本規範（Accessibility / WCAG 2.1）

- 所有 `<img>` 必須包含 `alt` 屬性；純裝飾性圖片必須明確設為 `alt=""`。
- 所有表單輸入元件必須搭配明確關聯的 `<label for="...">` 或 `aria-label`，不得僅靠 `placeholder` 取代標籤。
- 所有互動元件必須可透過鍵盤操作；**禁止**使用 `outline: none` 直接移除 `:focus` / `:focus-visible` 樣式（除非提供高對比度的替代焦點樣式）。

## 3. 現代 CSS 排版與設計系統

- 版面配置一律使用 **Flexbox** 或 **CSS Grid**，**禁止**使用 `float` 或 `<table>` 進行版面排版。
- 顏色、間距、字級、圓角等重複設計值，必須集中定義為 CSS Custom Properties（`--token`）或使用專案既有的 Design System / Tailwind 工具類別，禁止散落硬編碼色碼。
- 響應式設計採用 **Mobile-First**（`@media (min-width: ...)`）；字體大小一律使用 `rem` 或 `clamp()`，容器尺寸不得寫死固定 `px` 寬高造成破版（圖示與細框線如 `1px` 除外）。

## 4. 禁止的反模式（Anti-patterns）

- **禁止使用 `!important`**：僅在覆寫無法控制的第三方套件樣式時例外，且必須附註英文註解說明原因。
- **禁止使用行內樣式 `style="..."`**：僅在執行期動態計算值（例如進度條寬度、CSS 變數傳值）時例外。
- **禁止使用 ID 選擇器（`#id`）撰寫樣式**：樣式一律掛在 class 上以維持低權重與可複用性。
- **控制選擇器深度**：CSS / SCSS 巢狀選擇器**不得超過 3 層**；class 命名一律使用 `kebab-case`，並遵循專案既有的命名方法（如 BEM、Tailwind 或 CSS Modules）。
