<div align="center">

# Browser Extension Skills: Chrome Extension Development with AI Agents

### 12 agent skills for Claude Code, Codex, Cursor and other AI coding agents

Open-source `SKILL.md` skills that teach your AI agent to create, debug, test, audit, monetize and publish<br/>
**Manifest V3 Chrome extensions** with [WXT](https://wxt.dev/), [CRXJS](https://crxjs.dev/) or vanilla TypeScript.

```bash
npx skills add quangpl/browser-extension-skills
```

Created by [quangpl](https://github.com/quangpl)

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg?style=flat-square)](LICENSE)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-f97316.svg?style=flat-square)](https://developer.chrome.com/docs/extensions/develop/migrate)
[![Skills](https://img.shields.io/badge/Skills-12-3b82f6.svg?style=flat-square)](#chrome-extension-skills)
[![skills.sh](https://skills.sh/b/quangpl/browser-extension-skills)](https://skills.sh/quangpl/browser-extension-skills)
[![Sponsored by](https://img.shields.io/badge/Sponsored%20by-Extension%20Booster-7c3aed.svg?style=flat-square)](https://extensionbooster.net/)

**[Install](#installation)** · **[Skills](#chrome-extension-skills)** · **[Quick Start](#quick-start)** · **[Documentation](#skill-details)** · **[FAQ](#faq)** · **[Contributing](CONTRIBUTING.md)**

</div>

---

## Diamond Sponsor

<a href="https://extensionbooster.net/">
  <img src="https://extensionbooster.net/logo.webp" alt="Extension Booster" width="160" />
</a>

**Extension Booster** — Build, optimize, and grow Chrome extensions faster.

The all-in-one platform for Chrome extension developers. Provides analytics, A/B testing, user feedback, growth tooling, and revenue optimization in a single platform.

[![Visit Extension Booster](https://img.shields.io/badge/Visit-extensionbooster.net-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://extensionbooster.net/)

> Interested in becoming a sponsor? [Open an issue](https://github.com/quangpl/browser-extension-skills/issues) to reach the author.

---

## Compatible AI Coding Agents

Each skill is a folder with a `SKILL.md` file in the open [Agent Skills](https://agentskills.io) format. The [Skills CLI](https://github.com/vercel-labs/skills) installs them into [Claude Code](https://code.claude.com/docs/en/overview), Codex, Cursor, GitHub Copilot, Windsurf, Gemini CLI, Cline, OpenCode and [many more agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Claude Code users can also install them as a [plugin](#claude-code-plugin).

---

## Why These Skills?

Sponsored by [Extension Booster](https://extensionbooster.net/), these skills address the real pain points of Chrome extension development: scattered documentation, confusing permission warnings, multi-context debugging, and opaque Chrome Web Store reviews.

They turn your AI coding agent into an extension development expert that can:

- **Scaffold** a complete extension project in seconds
- **Develop** features with proper API usage and framework detection
- **Generate** optimized `manifest.json` with minimum permissions
- **Analyze** code for security vulnerabilities and CWS compliance
- **Test** across all extension contexts (service worker, content script, popup)
- **Create** all required icons and store listing assets
- **Publish** to Chrome Web Store with CI/CD automation
- **Migrate** existing extensions from Manifest V2 to V3

---

## Chrome Extension Skills

| Skill                                                | Description                                                            | Use When                             |
| ---------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------ |
| [`extension-create`](skills/extension-create/)       | Auto-scaffold with WXT or create-crxjs based on framework choice       | Starting a new extension project     |
| [`extension-dev`](skills/extension-dev/)             | Develop features with auto-detection for WXT, CRXJS, vanilla           | Building new features, debugging     |
| [`extension-manifest`](skills/extension-manifest/)   | Generate `manifest.json` or validate CRXJS auto-manifest               | Setting up or updating manifest      |
| [`extension-analyze`](skills/extension-analyze/)     | Security audit, best practices, CWS compliance (framework-aware)       | Pre-submission review, code quality  |
| [`extension-test`](skills/extension-test/)           | Unit, integration, and E2E testing with Puppeteer                      | Writing and running tests            |
| [`extension-assets`](skills/extension-assets/)       | Generate icons, screenshots, and store listing images                  | Preparing visual assets              |
| [`extension-payment`](skills/extension-payment/)     | Integrate payments (Stripe, Paddle, Lemon Squeezy, Polar, +10 more)    | Monetizing, subscriptions, licensing |
| [`extension-backend`](skills/extension-backend/)     | Build backend APIs with NestJS + MongoDB for auth, licensing, webhooks | Need server-side logic, API proxy    |
| [`extension-ui`](skills/extension-ui/)               | Polish extension UI/UX for popup, sidepanel, options (dark mode, a11y) | Building or improving extension UI   |
| [`extension-review`](skills/extension-review/)       | Scan code for CWS rejection risks, generate report with fixes          | Pre-submission review, compliance    |
| [`extension-publish`](skills/extension-publish/)     | Chrome Web Store submission, listing optimization, CI/CD               | Publishing and updates               |
| [`extension-migration`](skills/extension-migration/) | Migrate from Manifest V2 to V3 with step-by-step guidance              | Upgrading legacy extensions          |

---

## Installation

### Recommended: Using Skills CLI

Install all skills at once using the [Skills CLI](https://github.com/vercel-labs/skills) (needs Node.js 22.20 or newer):

```bash
# Install all skills to your project
npx skills add quangpl/browser-extension-skills

# Install globally (available in all projects)
npx skills add quangpl/browser-extension-skills -g

# Install specific skills only
npx skills add quangpl/browser-extension-skills -s extension-create,extension-dev

# List available skills before installing
npx skills add quangpl/browser-extension-skills -l

# Install for one agent only (claude-code, codex, cursor, ...)
npx skills add quangpl/browser-extension-skills -a cursor
```

### Claude Code plugin

Run inside Claude Code:

```
/plugin marketplace add quangpl/browser-extension-skills
/plugin install browser-extension-skills@browser-extension-skills
```

### Alternative: Manual Installation

```bash
# Clone the repository
git clone https://github.com/quangpl/browser-extension-skills.git

# Copy all skills to your project
cp -r browser-extension-skills/skills/* .claude/skills/

# Or copy to global Claude Code skills
cp -r browser-extension-skills/skills/* ~/.claude/skills/
```

### Alternative: Install Individual Skills

```bash
# Copy only the skills you need
cp -r browser-extension-skills/skills/extension-create .claude/skills/
cp -r browser-extension-skills/skills/extension-dev .claude/skills/
```

---

## Quick Start

### 1. Create a New Extension

```
> Create a Chrome extension that highlights all links on a page
```

Your agent activates `extension-create` → asks for framework preference → picks WXT or create-crxjs → scaffolds → sets up entrypoints → configures manifest.

### 2. Develop Features

```
> Add a popup that shows link count and lets users toggle highlighting
```

Your agent activates `extension-dev` → detects WXT + React → implements popup with `chrome.tabs` API.

### 3. Generate Assets

```
> Generate all icons and store listing screenshots for my extension
```

Your agent activates `extension-assets` → creates icons (16/32/48/128px) → generates listing images.

### 4. Analyze Before Publishing

```
> Analyze my extension for security issues and CWS compliance
```

Your agent activates `extension-analyze` → scans permissions, CSP, message handlers → reports issues.

### 5. Publish

```
> Prepare and publish my extension to Chrome Web Store
```

Your agent activates `extension-publish` → validates listing → packages → submits via CI/CD.

---

## Skill Details

### Create a Chrome extension with WXT or CRXJS: `extension-create`

Automatically scaffolds a Chrome extension using [WXT](https://wxt.dev/) or [create-crxjs](https://crxjs.dev/guide/installation/create-crxjs), chosen based on your UI framework. References [Chrome Extensions Samples](https://github.com/GoogleChrome/chrome-extensions-samples) for proven patterns.

**Scaffolder selection:**

| Framework    | Recommended | Why                                               |
| ------------ | ----------- | ------------------------------------------------- |
| React        | CRXJS       | Vite plugin integration, fast HMR, standard setup |
| Vue / Svelte | WXT         | First-class support, file-based entrypoints       |
| Vanilla TS   | WXT         | Lightest setup                                    |

**Supports:** React, Vue, Svelte, Solid, Vanilla TypeScript
**Features:** Auto-scaffold, framework-based scaffolder pick, entrypoint generation, CRXJS templates

### Develop and debug Chrome extensions: `extension-dev`

Auto-detects your framework (WXT, CRXJS, vanilla) and UI library, then finds proper documentation to implement features.

**References:**

- [Getting Started](https://developer.chrome.com/docs/extensions/get-started) · [Development Guide](https://developer.chrome.com/docs/extensions/develop)
- [API Reference](https://developer.chrome.com/docs/extensions/reference/api) · [Permissions List](https://developer.chrome.com/docs/extensions/reference/permissions-list)
- [WXT Docs](https://wxt.dev/) · [CRXJS Docs](https://crxjs.dev/)

### Generate a Manifest V3 `manifest.json`: `extension-manifest`

Generates optimal `manifest.json` by analyzing your codebase for Chrome API usage. For CRXJS projects, validates the auto-generated manifest and Vite overrides.

**References:**

- [Manifest Reference](https://developer.chrome.com/docs/extensions/reference/manifest)
- [Permissions List](https://developer.chrome.com/docs/extensions/reference/permissions-list)

### Chrome extension security audit: `extension-analyze`

Audits extensions for security vulnerabilities, performance issues, and Chrome Web Store policy compliance.

**Checks:** Permissions, CSP, message handlers, storage security, XSS vectors, dependencies, CWS compliance

### Test Chrome extensions (Jest, Puppeteer): `extension-test`

Sets up and runs unit, integration, and E2E tests for Chrome extensions.

**Stack:** Jest for unit/integration, Puppeteer for E2E, Chrome API mocks
**Key constraint:** Headless E2E needs Chrome's new headless mode; `chrome-headless-shell` cannot load extensions

### Extension icons and Chrome Web Store images: `extension-assets`

Generates all required icons and Chrome Web Store listing assets.

**Supports:** ImageMagick CLI generation, Gemini API for AI-generated images, prompt templates for manual generation

### Monetize a Chrome extension: `extension-payment`

Integrates payment gateways and Merchant of Record services into Chrome extensions. Asks user for provider preference, fetches docs, implements backend + extension integration.

**Providers:** Stripe, PayPal, Paddle, Lemon Squeezy, Polar, Creem, Dodo Payments, Razorpay, Adyen, Square, Braintree, Authorize.Net, FastSpring, Gumroad
**Patterns:** Account-based licensing, license keys, freemium with usage limits, trial periods
**AI-assisted docs:** Stripe ([llms.txt](https://docs.stripe.com/llms.txt)), Polar ([llms.txt](https://docs.polar.sh/llms-full.txt))

### Backend API for Chrome extensions: `extension-backend`

Builds a secure backend API for extensions that need server-side logic. Auto-activates when the agent detects a need for auth, licensing, webhooks, or API proxying.

**Recommended stack:** [NestJS](https://docs.nestjs.com/) + [MongoDB (Mongoose)](https://mongoosejs.com/docs/)
**Covers:** Google OAuth via `chrome.identity`, license verification, payment webhooks, CORS for extensions, rate limiting, input validation
**Style guides:** [Google TypeScript](https://google.github.io/styleguide/tsguide.html) · [Google JavaScript](https://google.github.io/styleguide/jsguide.html)

### Popup, side panel and options page UI: `extension-ui`

Builds polished, professional extension UIs. Analyzes existing UI and suggests improvements for popup, sidepanel, and options pages.

**Covers:** Extension UI constraints (popup 800x600, sidepanel 320-400px), design system setup (shadcn/ui, Tailwind, DaisyUI), dark mode, accessibility (WCAG AA), UX patterns (loading states, empty states, onboarding)
**Stacks:** React + shadcn/ui, Vue + DaisyUI, Svelte + Tailwind, vanilla

### Prevent Chrome Web Store rejection: `extension-review`

Scans extension source code for Chrome Web Store rejection risks based on [official troubleshooting docs](https://developer.chrome.com/docs/webstore/troubleshooting). Generates a clear Markdown or HTML report.

**Checks:** Remote code execution, code obfuscation, excessive permissions, missing privacy policy, single purpose, insecure transmission, keyword stuffing, minimum functionality, crypto mining, copyright circumvention, data disclosure
**Output:** Markdown or HTML report with severity, root cause, file locations, and step-by-step fixes
**Verdict:** LIKELY APPROVED / NEEDS FIXES / WILL BE REJECTED

### Publish to the Chrome Web Store: `extension-publish`

Handles Chrome Web Store submission, listing optimization, and CI/CD automation. Supports both standard `chrome-webstore-upload` and CRXJS workflows.

**Features:** Pre-submission checklist, listing SEO, common rejections guide, GitHub Actions workflow, CRXJS publish support

### Migrate from Manifest V2 to V3: `extension-migration`

Step-by-step migration from Manifest V2 to V3. Suggests adopting WXT or create-crxjs during migration for built-in MV3 support.

**Reference:** [Migration Guide](https://developer.chrome.com/docs/extensions/develop/migrate) · [WXT](https://wxt.dev/) · [CRXJS](https://crxjs.dev/)
**Covers:** Service workers, `declarativeNetRequest`, CSP changes, API replacements, framework adoption

---

## Requirements

| Requirement                                                | Details                                                |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| AI coding agent                                            | Any agent that reads `SKILL.md` skills                 |
| Node.js                                                    | 22.20+ for the Skills CLI                              |
| npm / pnpm / yarn / bun                                    | Any package manager                                    |
| Chrome                                                     | For testing and debugging                              |
| Gemini API Key                                             | Optional, for AI-generated assets (`extension-assets`) |

---

## Tips & Best Practices

### Permission Optimization

- Always prefer `activeTab` over broad `tabs` + host permissions
- Use optional permissions for non-essential features
- Run `extension-analyze` before every CWS submission

### Performance

- Keep content scripts under 50KB (lazy-load heavy logic)
- Service workers should be event-driven (no polling)
- Use `chrome.storage.session` for temporary data

### Security

- Validate all message senders (`sender.id === chrome.runtime.id`)
- Never use `innerHTML` with untrusted data
- No API keys in source code; use a proxy server

### Testing

- Load extensions in headed Chrome or new headless (`--headless=new`), not `chrome-headless-shell` ([Chrome docs](https://developer.chrome.com/docs/extensions/how-to/test/end-to-end-testing))
- Each E2E test should get a fresh browser instance
- Mock `chrome.*` APIs consistently with `jest-chrome` or manual mocks

### Publishing

- The manifest `description` (store summary) is limited to 132 characters; say what the extension does first
- Screenshots at 1280x800 showing features in action convert best
- Single-purpose policy: one clear function per extension

---

## FAQ

### How do I build a Chrome extension with Claude Code?

Install the skills with `npx skills add quangpl/browser-extension-skills`, open your project and describe the extension, for example "Create a Chrome extension that highlights all links on a page". `extension-create` scaffolds a Manifest V3 project with WXT or CRXJS, then `extension-dev` implements and debugs the features.

### Do these skills work with Codex, Cursor or GitHub Copilot?

Yes. They are plain `SKILL.md` folders. Install for a specific agent with `npx skills add quangpl/browser-extension-skills -a <agent>`.

### Can an AI agent migrate my extension from Manifest V2 to V3?

`extension-migration` guides the agent through replacing background pages with a service worker, moving blocking `webRequest` rules to `declarativeNetRequest`, and updating CSP and removed APIs. Review and test the changes before you publish.

### Why was my extension rejected by the Chrome Web Store?

Common causes are excessive permissions, remotely hosted code, obfuscation, a missing privacy policy and more than one purpose. `extension-review` scans your source for these and reports the file locations and fixes. It lowers the risk but cannot guarantee approval: Google makes the decision.

### How do I monetize a Chrome extension?

`extension-payment` covers Stripe, Paddle, Lemon Squeezy, Polar, PayPal and other providers, with license keys, subscriptions, freemium and trials. `extension-backend` adds the server that verifies licenses and receives webhooks.

### How is this different from Google's Chrome extension skill?

Google's [Modern Web Guidance](https://developer.chrome.com/docs/extensions/ai/build-with-ai) includes a `chrome-extensions` skill with current API guidance and best practices. This repository splits the product lifecycle into 12 task skills, including payments, backend, store assets, testing, UI and rejection review. You can install both, and add [Chrome DevTools for agents](https://developer.chrome.com/docs/devtools/agents) so the agent can load and debug the extension in Chrome.

---

## Architecture

Each skill follows the [progressive disclosure](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices) pattern for optimal token efficiency:

```
skills/
├── extension-create/
│   ├── SKILL.md              # Quick reference (< 150 lines, always loaded)
│   └── references/           # Detailed docs (loaded on-demand by Claude)
│       ├── wxt-scaffold-guide.md
│       ├── wxt-entrypoints.md
│       ├── extension-templates.md
│       └── chrome-samples-reference.md
├── extension-dev/
├── extension-analyze/
├── extension-assets/
├── extension-backend/
├── extension-manifest/
├── extension-migration/
├── extension-payment/
├── extension-publish/
├── extension-review/
├── extension-test/
└── extension-ui/
```

- **`SKILL.md`** — Always loaded when skill activates. Concise, actionable, < 150 lines.
- **`references/`** — Loaded only when Claude needs deeper context. < 150 lines each.

---

## Contributing

1. Fork the repository
2. Create your skill under `skills/` following the structure above
3. Ensure `SKILL.md` < 150 lines, each reference < 150 lines
4. Test the skill with Claude Code on real extension projects
5. Submit a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## License

[MIT](LICENSE) © [quangpl](https://github.com/quangpl)

---

<div align="center">

### Sponsored by Extension Booster

<a href="https://extensionbooster.net/">
  <img src="https://extensionbooster.net/logo.webp" alt="Extension Booster" width="80" />
</a>

**[extensionbooster.net](https://extensionbooster.net/)** — Supercharge your extension development workflow.

<sub>Made with care by <a href="https://github.com/quangpl">quangpl</a> for the Chrome extension developer community.</sub>

</div>
