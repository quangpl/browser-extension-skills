---
name: extension-backend
description: "Builds the server behind a Chrome extension: auth, licensing, webhooks, API-key proxy. Use when it needs a backend, accounts, or hidden keys. Not for payment provider choice (extension-payment)."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension Backend

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Extension-side API calls go through the service worker.

## Is a backend needed?

Decide from the request and repo, state why in one line, and continue. A server is needed for:

- paid or third-party API keys (everything in the extension bundle is public, so proxy them);
- accounts, data shared across devices or browsers, or data beyond `chrome.storage.sync` quotas;
- paid features, licenses, trials (entitlement must be decided where the user cannot patch the code);
- payment provider events (webhooks need a public HTTPS endpoint with signature verification).

Local-only features, settings that fit `chrome.storage.sync`, and public keyless APIs the service worker can call directly need none: say so and stop.

## Defaults

- **Existing backend** (Express/Fastify/Hono/NestJS, Next.js route handlers, Supabase/Firebase functions): add endpoints there using its conventions. Do not introduce NestJS beside it.
- **Otherwise**: NestJS 12 (ESM scaffold, Express 5 adapter) + MongoDB via `@nestjs/mongoose` 12 / Mongoose 9, in `server/` (`apps/api` in a monorepo).
- **Auth**: `chrome.identity.getAuthToken` (Chrome, Google accounts) → opaque access token, verified server-side via tokeninfo with an `aud` check; key users by `sub`, not email. `launchWebAuthFlow` for other OAuth providers or browsers without `getAuthToken`.
- **Payments**: Stripe webhook shape unless the repo or user names another provider.
- **Hosting**: any Node 22+ host. Build and run locally freely; deploy, set live payment keys, or register production webhooks only after the user confirms.

## Build

1. New NestJS project, or bootstrap/config changes: [nestjs-setup.md](references/nestjs-setup.md) has commands, `main.ts`, module, env schema, Express 5 gotchas.
2. Implement only the needed endpoints. Read [security-patterns.md](references/security-patterns.md) for token verification, guard, API-key proxy, webhooks, DTOs; [mongoose-patterns.md](references/mongoose-patterns.md) for schemas, license persistence, idempotent writes. Webhooks need the raw body (`rawBody: true`); providers retry and reorder, so dedupe on event ID and derive state from the object's current status. On another stack, port the logic.
3. Wire the extension: read [extension-api-patterns.md](references/extension-api-patterns.md) for the manifest (including API origin in `host_permissions`), the service-worker `api()` client with 401 retry, content-script messaging, and the cached entitlement check.
4. Verify: start MongoDB and the server (`pnpm start:dev`), curl `/health` and an authed route (401 without token), reload the unpacked extension, trigger the call, and check the server log line (status, user `sub`) and service-worker console. Failures: 401 → wrong `aud`/client ID or unpinned extension ID; CORS error → call came from a content script or origin missing from `ALLOWED_ORIGINS`; webhook 400 → raw body not enabled or wrong `whsec_`. Replay webhooks with `stripe listen` + `stripe trigger`.

## Endpoints

| Method | Path | Purpose | Protection |
|---|---|---|---|
| GET | `/health` | Liveness + smoke test | none, unthrottled |
| GET | `/api/v1/me` | Upsert user by Google `sub`, return profile | Bearer token |
| GET | `/api/v1/entitlement` | `{ plan: 'free' \| 'pro', status: 'active' \| 'trialing' \| 'past_due' \| 'canceled' \| 'none', features: string[], currentPeriodEnd: string \| null }` | Bearer token |
| POST | `/api/v1/checkout` | Create provider checkout session with `client_reference_id = sub`; return `{ url }` | Bearer token |
| POST | `/api/v1/webhooks/:provider` | Provider events → license upsert | Signature on raw body, idempotent by event ID |
| POST | `/api/v1/<feature>` | API-key proxy to a fixed upstream | Bearer token, tight throttle, per-user quota |

## Gotchas

- **Content scripts**: `fetch` uses the page's origin and CORS, even with host permissions; message the service worker instead.
- **CORS**: service worker, popup, and side panel send `Origin: chrome-extension://<id>`; with the API in `host_permissions` they bypass CORS. Still allowlist exact origins; a `chrome-extension://` regex admits every installed extension. Firefox origins are random per install, so rely on host permissions there. CORS is not auth; non-browser clients forge `Origin`.
- **Extension ID**: unpacked and CWS IDs differ unless the manifest pins `key`. The Google OAuth client and `ALLOWED_ORIGINS` must match the ID in use.
- **Throttling**: `ThrottlerModule` does nothing until `ThrottlerGuard` is bound (`APP_GUARD`). Behind a proxy set `trust proxy`, or all users share one IP bucket.
- **NoSQL injection**: Mongoose does not sanitize filters by default; validate DTO fields as strings and enable `sanitizeFilter`.
- **Gating**: the cached entitlement (refresh every 12 h, on startup, after checkout; 3-day offline grace) is UX only; enforce every paid feature call on the server.

## Done when

The needed endpoints run locally, the extension call succeeds end to end (or the blocker is named), and `.env.example` lists every required variable without real secrets (plus a run note in the backend README if one exists). Final message: backend decision and reason, endpoints, files changed, verification evidence, user actions left (OAuth client, secrets, webhook URL, deploy), risks.

Related, if installed: extension-payment (providers, paywall), extension-dev (features), extension-analyze (security audit).
