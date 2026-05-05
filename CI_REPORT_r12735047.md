# CI Pipeline Report

## 1. Pipeline 說明

本次作業新增的 workflow 檔案為 `.github/workflows/ci_r12735047.yaml`，觸發條件是 `push`。每次推送程式碼到 GitHub 時，GitHub Actions 會在 `ubuntu-latest` 環境中自動執行以下流程：

1. 使用 `actions/checkout@v4` 取得原始碼。
2. 使用 `actions/setup-node@v4` 安裝 Node.js 22，並啟用 npm cache。
3. 執行 `npm ci` 安裝依賴。
4. 執行 `npm run typecheck` 檢查 TypeScript 型別。
5. 執行 `npm run format:check` 檢查 Prettier 格式。
6. 執行 `npm run test:ci` 跑 Vitest 測試，並輸出 JUnit XML 測試報告。
7. 不論測試是否失敗，都使用 `actions/upload-artifact@v4` 上傳測試報告。
8. 不論測試是否失敗，都使用 `dorny/test-reporter@v2` 將 JUnit 測試結果發布到 GitHub Actions 結果頁面。
9. 最後用一個 gate step 統一檢查三個步驟的 outcome，只要其中任一項失敗，就讓整個 workflow 顯示 failed。

設計策略如下：

- 用單一 job 完成三種檢查，但把三個檢查都跑完，避免前一個步驟失敗後後續步驟直接中止。
- 測試步驟改成輸出 JUnit XML，這樣 GitHub Actions 可以額外解析並顯示測試結果。
- `Publish test results` 與 `Upload test results artifact` 都使用 `if: always()`，確保即使前面的測試失敗，仍然可以在 Actions 頁面看到報告與失敗明細。
- 三個主要檢查步驟都使用 `continue-on-error: true`，最後再由 gate step 統一決定 workflow 狀態，因此同時滿足「顯示測試結果」與「任一失敗則 pipeline failed」兩個要求。

## 2. Workflow 主要內容

```yaml
name: ci_r12735047

on:
  push:

permissions:
  contents: read
  checks: write

jobs:
  ci:
    name: Typecheck, Prettier, Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run TypeScript typecheck
        id: typecheck
        continue-on-error: true
        run: npm run typecheck

      - name: Run Prettier check
        id: prettier
        continue-on-error: true
        run: npm run format:check

      - name: Run tests
        id: test
        continue-on-error: true
        run: npm run test:ci

      - name: Upload test results artifact
        if: always() && hashFiles('reports/vitest.junit.xml') != ''
        uses: actions/upload-artifact@v4
        with:
          name: vitest-junit-report
          path: reports/vitest.junit.xml

      - name: Publish test results
        if: always() && hashFiles('reports/vitest.junit.xml') != ''
        uses: dorny/test-reporter@v2
        with:
          name: Vitest Results
          path: reports/vitest.junit.xml
          reporter: jest-junit

      - name: Fail workflow if any check failed
        if: always()
        run: |
          if [[ "${{ steps.typecheck.outcome }}" != "success" || "${{ steps.prettier.outcome }}" != "success" || "${{ steps.test.outcome }}" != "success" ]]; then
            echo "At least one CI check failed."
            exit 1
          fi
```

## 3. 使用工具與實作方式

- CI 平台：GitHub Actions
- Node.js 安裝與快取：`actions/setup-node@v4`
- 原始碼 checkout：`actions/checkout@v4`
- 測試框架：Vitest
- 測試報告格式：JUnit XML
- 測試結果顯示工具：`dorny/test-reporter@v2`
- 測試報告保存：`actions/upload-artifact@v4`

另外，為了讓測試結果能被 GitHub Actions 顯示，本專案在 `package.json` 中新增以下 script：

```json
"test:ci": "vitest run --reporter=default --reporter=junit --outputFile.junit=./reports/vitest.junit.xml"
```

這個 script 會同時保留終端輸出，以及額外產生 `reports/vitest.junit.xml` 給 Actions 解析。

## 4. CI 執行結果截圖

請在報告繳交前補上以下截圖：

1. 成功案例截圖
   - GitHub Actions workflow 成功執行的總覽畫面
   - `Vitest Results` 或 test summary 顯示畫面

2. 失敗案例截圖
   - GitHub Actions workflow 失敗的總覽畫面
   - 失敗步驟的錯誤訊息畫面

## 5. 失敗案例說明

本次報告採用「測試失敗」作為 failure case，做法是在 `test/app.test.ts` 新增一個故意不符合目前程式實作的測試：

```ts
it('GET /health returns detailed health metadata', async () => {
  const app = buildApp({ logger: false });
  const response = await app.inject({
    method: 'GET',
    url: '/health'
  });

  expect(response.statusCode).toBe(200);
  expect(response.json()).toEqual({
    status: 'ok',
    service: 'my-app',
    version: 'dev'
  });
  await app.close();
});
```

目前 `src/app.ts` 中的 `/health` route 只會回傳：

```ts
{ status: 'ok' }
```

因此在執行 `npm run test:ci` 時，Vitest 會出現 assertion failure，指出預期值包含 `service` 與 `version`，但實際回傳結果沒有這兩個欄位。這個失敗案例的優點是原因明確、容易重現，而且在 GitHub Actions 中可以直接看到是哪一個 test case 失敗。

操作流程如下：

1. 保留上述失敗測試並 push 到 GitHub。
2. workflow 會在 `Run tests` 這個步驟失敗，整體 pipeline 顯示 failed。
3. 在 GitHub Actions 頁面擷取 workflow failed 總覽，以及 `GET /health returns detailed health metadata` 的錯誤訊息畫面。
4. 若要恢復成功，可以修改 `src/app.ts` 讓 `/health` 補上 `service` 與 `version` 欄位，或移除這個故意設計的失敗測試。

## 6. 本地驗證結果

在本地端已驗證以下指令：

- `npm run typecheck`
- `npm run format:check`
- `npm run test:ci`

三者都通過後，代表 workflow 需要的核心步驟已可正常執行。
