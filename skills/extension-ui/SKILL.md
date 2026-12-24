---
name: extension-ui
description: "Designs and polishes extension UI: popup, side panel, options page, content-script overlays. Use for layout, styling, or dark mode. Not for feature logic (extension-dev)."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension UI

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Make extension surfaces that fit the browser's size limits and work in light/dark mode and by keyboard.

## Stack default

Match what the repo already uses; a second UI library bloats bundles and forks the visual language.

| Repo has | Use |
|---|---|
| A component library / design tokens already | Extend it. Add tokens, don't replace them |
| React, no UI library | Tailwind CSS v4 + shadcn/ui (copy-in components, Radix a11y) |
| Vue / Svelte / Solid, no UI library | Tailwind CSS v4 + hand-written components from the shared tokens |
| No framework | Plain CSS with custom properties, no build-time CSS framework |

Read [design-system.md](references/design-system.md) when setting up tokens, Tailwind v4, shadcn/ui, daisyUI or a stored dark-mode override.

## Surface limits

| Surface | Hard facts that shape the design |
|---|---|
| Popup | Auto-sizes to content, clamped to 25×25–800×600 px. Set an explicit `body` width. Closes on blur, so the DOM is disposable: persist state to `chrome.storage` |
| Side panel | Width is set by the user (drag), not by the extension; Chrome enforces a minimum of roughly 320–360 px. Full window height, stays open across tabs. Can appear on the left or right |
| Options / new tab | Full tab. Constrain content width; new tab must paint instantly |
| Content-script UI | Lives inside someone else's page. Isolate with a Shadow DOM (or iframe); page CSS, `rem`, fonts and z-index all leak |

Read [surfaces.md](references/surfaces.md) when sizing or structuring a popup, side panel, options, new tab or DevTools panel, or wiring `chrome.sidePanel`, focus or `commands` shortcuts. Read [content-script-ui.md](references/content-script-ui.md) when injecting any UI into web pages.

## Design defaults

Unless the repo's design system says otherwise:

- **Width**: popup `360px` (range 320–400). Side panel fluid from 320 px up; test at 320 and 600.
- **Spacing**: 4 px scale: 4 / 8 / 12 / 16 / 24. Popup/side panel outer padding 12; gap between sections 16; inside a row 8.
- **Type** (system font stack, `system-ui`): 12 px meta, 13 px body in popup, 14 px body in side panel/options, 15–16 px/600 surface title. Line height 1.4. Two weights max (400, 600).
- **Controls**: 32 px tall in popup/side panel, 36 px on options; icon buttons 32×32 with 16 px icons; radius 6 (controls) / 8 (containers); 1 px borders, no shadows except overlays.
- **Color**: one accent (brand or `#1a73e8`), neutral grays, semantic red/amber/green only for status. Define light and dark tokens together; never ship light-only.
- **Structure**: header 40–44 px (16–20 px icon + name + one trailing action such as settings), scrollable body, optional sticky footer for the primary action. One primary button per view.
- **Avoid**: gradients and hero banners in a 360 px popup, cards nested in cards, emoji as icons, centered body text, more than one accent, placeholder lorem.
- **Motion**: 120–180 ms opacity/transform only, off under `prefers-reduced-motion`.

Every view that loads or depends on access renders loading, empty, error, permission-needed, unsupported-page and (with accounts or remote data) signed-out/offline states, each with one recovery action. Read [states-and-a11y.md](references/states-and-a11y.md) when writing these states or onboarding, or doing the accessibility pass.

## Workflow

1. **Inspect** `package.json`, `wxt.config.*` / Plasmo `package.json#manifest` / `manifest.json`, the surface entrypoints, existing tokens, Tailwind config or `@theme`, component folders, and current screenshots. If the user only asked for review, report prioritized findings (with file:line) before editing.
2. **Implement** in the existing file layout: layout, light + dark, all states. Put tokens in one shared CSS file imported by every extension page.
3. **Verify** once built and loaded unpacked. With a browser tool, open `chrome-extension://<id>/popup.html` (or `sidepanel.html`, `options.html`) at the surface size (e.g. 360×600, 320×800), screenshot with `prefers-color-scheme` light and dark, and check overflow, clipping, contrast, focus ring, empty/error states, Tab/Esc and focus on open. A tab does not auto-size like the real popup, so also check the real popup if possible. Without a browser tool, say the UI was not visually verified and list what to check.

## Gotchas

- Popup height is content-driven: an async render that starts empty makes the popup open tiny and then jump. Give the root a `min-height` that matches the loaded layout.
- `window.close()` or anything that moves focus away (e.g. `chrome.tabs.create({ active: true })`) closes the popup; write state first.
- Fonts: bundle `woff2` files in the extension. MV3's default CSP restricts scripts, not fonts, but remote fonts fail offline, flash on every popup open, and send a third-party request on each view. Prefer the system stack.
- Each surface evaluates `prefers-color-scheme` independently; content-script UI should follow the user's preference, not guess from the host page colors. Set `color-scheme: light dark`.
- The service worker has no DOM/`matchMedia`; theme-dependent action icons need a page (popup/offscreen) to report the scheme.

## Done when

The touched surfaces fit at minimum width with readable contrast in light and dark, visible focus, and every state rendering. The final message states surfaces changed; design decisions (width, tokens, stack) in a short list; screenshots taken or manual checks remaining; logic gaps to hand to extension-dev.
