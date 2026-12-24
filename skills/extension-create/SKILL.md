---
name: extension-create
description: "Scaffolds a new browser extension (Manifest V3, WXT). Use when asked to create or start an extension. Not for existing projects (extension-dev)."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension Create

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Turn a request like "make me an extension that…" into a building, loadable MV3 project with the right entrypoints. If the working directory already holds an extension (`wxt.config.ts`, `package.json` depending on `plasmo`/`@crxjs/vite-plugin`, or a `manifest.json`), this is feature work, which belongs to extension-dev.

## Defaults

| Decision | Default | Escape hatch |
|---|---|---|
| Scaffolder | **WXT** (`wxt init`) for every UI framework | Plasmo, CRXJS or no-build vanilla only when the user asks or the project (or surrounding monorepo) already uses one; read [other-scaffolders.md](references/other-scaffolders.md) then |
| Language | TypeScript | JS only if asked (rename files) |
| Package manager | pnpm if installed, else npm | whatever the user names |
| UI framework | React when the extension has UI and none was named; `vanilla` when there is no UI (content script / service worker only) | Vue, Svelte, Solid when named |
| Target | Chrome MV3 | Firefox/Edge/Safari builds come free with WXT (`-b firefox`) |
| Permissions | the minimum for the features; `activeTab` over host permissions | detailed audit: extension-manifest |

Why WXT: it is actively maintained (frequent releases, Vite-based, file-based entrypoints that generate the manifest, cross-browser builds). Plasmo has had no release or commit on its main branch since May 2025, so new projects should not start on it unless the user insists.

Derive the name (kebab-case from the purpose; folder and `package.json` `name`), a one-sentence description, entrypoints and framework from the request. Ask only if the purpose is unknown: one batched question covering purpose and any framework preference.

## Workflow

1. **Scaffold** from the parent directory:
   ```bash
   pnpm dlx wxt@latest init <name> -t <react|vue|svelte|solid|vanilla> --pm pnpm
   # npm: npx wxt@latest init <name> -t react --pm npm
   ```
   With `-t` and `--pm` it runs without prompts. It downloads the template only; it does not install. Read [wxt-scaffold-guide.md](references/wxt-scaffold-guide.md) when editing config, disabling the dev browser, or something in the generated project surprises you.
2. **Identity.** Replace the template `name`, `description` and `version: "0.0.0"`; Chrome rejects an all-zero version, so start at `0.1.0`. Put a readable `name`, `description`, and the minimal `permissions` / `host_permissions` in `wxt.config.ts` `manifest`.
3. **Entrypoints.** Templates include `popup/`, `content.ts` (matching `*://*.google.com/*`) and `background.ts`. Delete what the extension does not need (an unused content script adds a scary host-permission warning) and retarget `matches`. Read [wxt-entrypoints.md](references/wxt-entrypoints.md) to map features to entrypoints and add starter logic; read [chrome-samples-reference.md](references/chrome-samples-reference.md) when you want a canonical Chrome sample to port.
4. **Build and check.**
   ```bash
   cd <name> && pnpm install   # postinstall runs `wxt prepare` (generates .wxt/ types)
   pnpm compile                # tsc --noEmit
   pnpm build                  # → .output/chrome-mv3/
   ```
   Confirm entrypoints and permissions in `.output/chrome-mv3/manifest.json`. If you can drive a browser, load it (`chrome://extensions` → **Developer mode** → **Load unpacked**, or `pnpm dev`, which builds `.output/chrome-mv3-dev/` with HMR and a fresh profile) and check the contexts you built: card **Errors** button, **Service worker** console, popup/side panel Inspect, page console on a matching URL. For automated loading use Playwright's bundled Chromium; branded Chrome ignores `--load-extension`.

## Gotchas

- Code in `background.ts` and content scripts must live inside `main()` / the `defineBackground` callback; WXT imports these files in Node at build time, so top-level `browser.*` or DOM access breaks the build.
- Put helpers in an entrypoint folder (`entrypoints/popup/App.tsx`) or outside `entrypoints/`; loose files directly in `entrypoints/` are treated as entrypoints.
- Use `browser.*` (auto-imported from `wxt/browser`, it is `chrome` on Chromium with promise APIs and `@types/chrome` typings). Imports for WXT utilities come from `#imports`; the old `wxt/client` / `wxt/sandbox` paths and the `extensionApi` config were removed in WXT 0.20.
- `action.onClicked` never fires while a popup is set. To open a side panel from the toolbar icon, remove the popup entrypoint and call `browser.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })` in the service worker.

## Done when

`<cwd>/<name>/` installs and builds cleanly. The final message states the project path, scaffolder/template (why, if not WXT) and defaults chosen; entrypoints and permissions; `pnpm dev` / `build` / `zip` and the folder to load unpacked; what was verified (or that manual loading is still needed); next steps by sibling skill (extension-ui, extension-dev, extension-assets, extension-publish).
