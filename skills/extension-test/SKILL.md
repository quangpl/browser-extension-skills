---
name: extension-test
description: "Sets up and writes tests for MV3 extensions (Vitest, Playwright, chrome API mocks). Use when adding or fixing extension tests or running them in CI."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension Testing

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Add the smallest set of tests that proves the changed behavior, using the runner the repo already has.

## Defaults

| Layer | Default | Escape hatch |
|---|---|---|
| Unit / integration | Vitest + in-memory extension APIs: WXT uses `WxtVitest()`; others `@webext-core/fake-browser/auto` as a setup file | Repo on Jest: keep Jest, swap mocks to the same setup file |
| Popup / options components | Vitest + `jsdom` + the UI framework's Testing Library | — |
| E2E (built extension) | `@playwright/test`, `chromium.launchPersistentContext`, bundled Chromium (`channel: 'chromium'`) | Puppeteer for `browser.installExtension()`, `page.triggerExtensionAction()` (real popup), content-script realm evaluation, `worker.close()` |

`jest-chrome` and `sinon-chrome` are unmaintained (last releases 2022 and 2019); `fake-browser` behaves like the real APIs (storage persists, `sendMessage` fires `onMessage`), so assert outcomes, not mock calls.

## Write and run

1. Detect framework (`wxt.config.*`, `plasmo`, `@crxjs`), runner, existing tests, package manager. Pure logic, storage, messaging → unit/integration; real browser behavior (content script on a page, popup against the real service worker, SW restart) → E2E.
2. Add config only if missing. Read [unit-integration-testing.md](references/unit-integration-testing.md) for Vitest/Jest setup and unit, integration, or component tests; [chrome-api-mocks.md](references/chrome-api-mocks.md) when an API is unimplemented, or for event triggering, error paths, test data; [e2e-testing-playwright.md](references/e2e-testing-playwright.md) for E2E fixtures, extension pages, content scripts, worker termination, CI; [e2e-puppeteer.md](references/e2e-puppeteer.md) for the real toolbar popup, runtime install/uninstall, isolated-world evaluation, or an existing Puppeteer suite.
3. Cover the changed behavior: a bug fix gets one regression test; a feature gets its contract (happy path plus a failure/edge case); a broad suite only when the user asks for coverage.
4. Run the narrowest command (e.g. `npx vitest run src/foo.test.ts`, `npx playwright test e2e/popup.spec.ts`). E2E loads the build output, so build first (`wxt build`, `plasmo build`, `vite build`). Decide from the output whether a failure is a test bug or a product bug; fix or report the product bug.

## Gotchas

- **Branded Chrome ignores side-loading flags**: `--load-extension` was removed in Chrome 137 and `--disable-extensions-except` in 139 for official builds; Edge removed them too. Use Playwright's bundled Chromium or Puppeteer's Chrome for Testing; don't set `channel: 'chrome'`.
- **Headless works** (no `xvfb` in CI): Playwright needs `channel: 'chromium'` (default headless-shell doesn't load extensions); Puppeteer's default `headless: true` is new headless.
- **Build output**: WXT `.output/chrome-mv3`, Plasmo `build/chrome-mv3-prod`, Vite/CRXJS `dist`; must contain `manifest.json`.
- **Extension ID**: read from the service worker URL. For a stable ID across machines (server allow-lists), add a manifest `key`.
- **Popup as a tab** (`popup.html`) has no popup size, and `tabs.query({active: true})` returns its own tab: accept `?tab=<id>` in tests, or use Puppeteer's real popup.
- **SW restarts**: workers stop after ~30 s idle and lose memory. Terminate-then-retry E2E test any feature keeping state in globals.
- **fake-browser limits**: unimplemented APIs (`runtime.getManifest`, `tabs.sendMessage`, `scripting`, `sidePanel`, …) throw `MockNotImplementedError`; stub with `vi.spyOn`. Events other than `runtime.onMessage` and storage/tabs changes need `.trigger(...)`.
- **`fakeBrowser.reset()` drops listeners registered at import time**: register in an exported function called after reset, or re-import after `vi.resetModules()`.
- **WXT `#imports`**: mock the real path (`vi.mock('wxt/utils/inject-script', …)`); find it in `.wxt/types/imports-module.d.ts` (`wxt prepare` if missing).
- Content scripts don't run on `chrome://` or the Web Store; serve a local `http(s)` fixture page.
- Playwright E2E: `workers: 1`, since each test launches its own persistent context.

## Done when

The new tests pass (or a product bug is reported), with only missing config added, files next to code (`*.test.ts`) or in `e2e/` (`*.spec.ts`), and `test`/`test:e2e` scripts if absent. Final message: what is covered, exact command and result, what is not covered (e.g. real popup sizing, Firefox) and why.
