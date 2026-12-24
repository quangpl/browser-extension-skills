---
name: extension-migration
description: "Migrates a browser extension from Manifest V2 to V3. Use when asked to upgrade manifest_version 2 or fix an MV2 extension Chrome disabled."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension Migration (MV2 → MV3)

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Convert to MV3 with equivalent behavior and report what could not be preserved. [Official guide](https://developer.chrome.com/docs/extensions/develop/migrate).

## Platform status

- **Chrome**: MV2 extensions no longer run (disabled for all users from Chrome 138; the `ExtensionManifestV2Availability` enterprise policy is gone from Chrome 139). The Chrome Web Store (CWS) has removed all MV2 items, so an MV2 build can neither be published nor rolled back to. [Timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline).
- **Firefox**: supports both MV2 and MV3, keeps blocking `webRequest` in MV3, and Mozilla has [no plans to deprecate MV2](https://blog.mozilla.org/addons/2024/03/13/manifest-v3-manifest-v2-march-2024-update/). Firefox MV3 runs `background.scripts` (event page), not `service_worker`.
- **Safari**: accepts MV2 and MV3 and both `chrome.*`/`browser.*`; iOS requires `"persistent": false` in MV2 ([Apple: browser compatibility](https://developer.apple.com/documentation/safariservices/assessing-your-safari-web-extension-s-browser-compatibility)).

Target Chrome/Edge MV3; don't break Firefox/Safari.

## Defaults

| Situation | Default |
|---|---|
| Project has a bundler (Vite, webpack, Rollup, esbuild, WXT, Plasmo) | Migrate in place; keep the build system |
| Plain files, no build step | Migrate in place first; move onto WXT only if the user asks for tooling or multi-browser builds ([WXT migration guide](https://wxt.dev/guide/resources/migrate.html)). WXT builds MV2 for Firefox/Safari and MV3 elsewhere by default; pass `--mv3` to force MV3 |
| Needs Firefox too | `"background": { "service_worker": "bg.js", "scripts": ["bg.js"] }` — Chrome uses `service_worker`, Firefox uses `scripts` |
| Callback-style APIs | Convert to promises while touching the code; don't mix callback and promise on one call |

Ask only if a lost capability forces a product decision (e.g. per-request JS logic that DNR cannot express). Confirm before publishing to CWS.

## Workflow

1. **Inventory** from the repo root; list hits by feature. `document.`/`window.`/timer hits matter only in background code.

```bash
grep -rnIE --exclude-dir={node_modules,dist,build,.output,.git} \
  'manifest_version|"persistent"|"background"|browser_action|page_action|browserAction|pageAction|webRequestBlocking|"blocking"|onBeforeRequest|onBeforeSendHeaders|onHeadersReceived|tabs\.(executeScript|insertCSS|removeCSS|getSelected|getAllInWindow|sendRequest)|extension\.(getURL|getBackgroundPage|getExtensionTabs|getViews|sendMessage|sendRequest|onRequest|onMessage|connect|lastError)|runtime\.getBackgroundPage|localStorage|sessionStorage|XMLHttpRequest|setInterval|setTimeout|document\.|window\.|DOMParser|Audio\(|eval\(|new Function|content_security_policy|web_accessible_resources|<script[^>]+src="https?:' .
```

2. **Manifest and APIs** (`action`, `host_permissions`, CSP object, `web_accessible_resources` objects, `scripting`, bundled code, as CWS rejects remotely hosted code and MV3 bars `eval`). Read [manifest-and-api-changes.md](references/manifest-and-api-changes.md) when rewriting the manifest, CSP, `web_accessible_resources`, action, scripting or `chrome.extension.*` calls, or removing remote code.
3. **Background page → service worker.** Read [service-worker-migration.md](references/service-worker-migration.md) for listeners, state, alarms, offscreen documents, `localStorage` data migration and messaging.
4. **Blocking `webRequest` → `declarativeNetRequest`.** Read [network-request-migration.md](references/network-request-migration.md) when the extension blocks, redirects or rewrites headers (rule limits, use-case mapping). Observational listeners stay valid.
5. **Verify**: build, load unpacked (none to build for plain files), exercise every inventoried feature, then again after clicking "Stop" on the service worker (catches lost state and late listeners); check the card's Errors button. Read [verification.md](references/verification.md) for the test matrix, failure causes, upgrade-path (data loss) testing and release checks.

## Gotchas

- Register `chrome.*` listeners synchronously at the service worker's top level; ones added in callbacks or after `await` are missed on wake-up.
- The worker stops after ~30 s idle and globals reset. Survivors go in `chrome.storage.session` (cleared on browser restart) or `local`.
- Do not keep the worker alive with alarm or port pings; design for restart. Open WebSockets and active extension API calls already extend its lifetime.
- `runtime.onSuspend` and `window.onunload` cleanup will not run reliably; persist as you go.
- DNR evaluates rules without running your code. Logic based on request bodies, async lookups, or per-request user prompts has no direct equivalent — record it as a behavior difference.
- An MV3 update cannot read the old background page's `localStorage` from the service worker; use an offscreen document once on update.
- Firefox-origin code using `browser.*` works natively in Chrome 148+; for older Chrome keep `chrome.*` or use WXT's `browser`.

## Done when

Every inventoried feature works in MV3 or is recorded as a difference. The final message contains:

1. Table `| API / key (MV2) | Replacement (MV3) | File(s) |`, one row per changed item.
2. Unresolved behavior differences with the workaround or decision needed.
3. Build/load results, features exercised (also after worker stop), remaining errors or untested features.
