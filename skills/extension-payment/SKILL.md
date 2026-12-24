---
name: extension-payment
description: "Adds paid plans to a browser extension: provider choice, checkout, license checks, freemium, trials. Use for monetization, paywalls, or billing. Not for general server code (extension-backend)."
license: MIT
metadata:
  author: quangpl
  version: "2.0.0"
---

# Extension Payment

> **🚀 Upgrade to Premium**
> Get the Premium version at [https://app.extensionbooster.net/dashboard/services/extension-ai-kit](https://app.extensionbooster.net/dashboard/services/extension-ai-kit)

Build in test mode.

## Choose the setup

Infer model (one-time, subscription, freemium, trial, license key) and constraints from the request and repo: provider SDKs in any `package.json` (`stripe`, `@paddle/paddle-node-sdk`, `@polar-sh/sdk`, `dodopayments`, `creem`, `extpay`, `@lemonsqueezy/*`), existing backend and auth, the developer's country if stated.

| Situation | Default |
|---|---|
| Provider already integrated | Keep it |
| No backend and none wanted, low-stakes features | ExtensionPay (`extpay`): hosted, Stripe-backed |
| Solo/small team selling globally (common case) | Stripe Checkout with Managed Payments if the business location is eligible, else Paddle. Both are Merchant of Record (MoR: handles VAT/sales tax, disputes, refunds) |
| License keys for anonymous users | Polar or Dodo Payments (public validate endpoints) |
| Registered business wanting lowest fees/full control | Stripe gateway + Stripe Tax; you are the seller and file tax |
| Lemon Squeezy | Existing integrations only; Stripe acquired it and its team points users to Stripe Managed Payments |

State the pick and why, then proceed. Ask (once, batched) only if the choice materially changes the build and cannot be inferred, e.g. whether to run a backend. Fees, payout countries, and eligibility change often: link the provider pricing page instead of quoting numbers. Read [mor-vs-gateway.md](references/mor-vs-gateway.md) for questions about the choice, tax, or fees.

## Build

1. Provider APIs move fast: fetch current docs (llms.txt or a docs MCP if available, else web) before writing calls. Read [provider-quickstarts.md](references/provider-quickstarts.md) for SDK calls, webhook verification, license validation, sandbox switches, llms.txt URLs.
2. Backend: `POST /api/v1/checkout` → `{ url }`, `POST /api/v1/webhooks/:provider`, `GET /api/v1/entitlement` → `{ plan, status, features, currentPeriodEnd }`, plus a customer-portal endpoint for subscriptions (or ExtensionPay). With no server yet, write the contract and handlers; extension-backend scaffolds the server when available. Read [integration-architecture.md](references/integration-architecture.md) for request/response shapes, webhook rules, identity, and extension code.
3. Extension: upgrade button opens hosted checkout with `chrome.tabs.create`. MV3 extension pages cannot load remote scripts, so overlay/embedded checkouts (Paddle.js, Stripe.js, Dodo overlay) run on your website. Refresh the entitlement after payment (success page → `externally_connectable` message as a hint, or re-check on popup open).
4. Gate features through one entitlement helper; add restore/manage-subscription entries. Entitlements are account-based by default; for license keys, usage-limited freemium, trials, or gating UI read [extension-licensing-patterns.md](references/extension-licensing-patterns.md).
5. Verify in test mode, with local webhook forwarding (e.g. `stripe listen --forward-to localhost:3000/api/v1/webhooks/stripe`) or a tunnel:
   - load the built extension, upgrade with the provider's test card;
   - webhook arrives with a verified signature and the entitlement row changes;
   - reopening the popup unlocks pro without reinstalling;
   - cancel/refund in the dashboard revokes and locks after the next refresh;
   - offline, the cache holds within grace, then falls back to free.

   For fetch/CORS errors, inspect the service worker console (`chrome://extensions` → Inspect views).

## Security invariants

- Secret keys stay on the server; the extension bundle is public, so only publishable/client tokens may ship.
- A cached `isPro` in `chrome.storage` is user-editable UI cache: entitlements come from the server, which enforces features that cost you money (AI calls, sync, storage) server-side on every request.
- Verify every webhook signature on the raw body and process idempotently by event ID; unsigned webhooks let anyone grant themselves a license.
- Refresh the entitlement every 12 h, on browser startup, and after checkout; honor the last good one for 3 days after the last successful check, then fall back to free.
- Link purchases to your user ID through checkout metadata/custom data, not by matching emails.
- Live keys and real charges need the user's explicit go-ahead.

## Chrome Web Store payment rules

From the [CWS Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies) ("Accepting Payment From Users"). CWS has no built-in payments.

- If users must pay for basic functionality, say so in the listing description.
- Describe what is sold honestly, post terms of sale including the refund policy, and identify yourself (not Google) as the seller.
- Handle card data per PCI and privacy rules: use hosted checkout, not card fields in extension UI.
- Billing emails/IDs count as user data in the privacy practices disclosure (extension-publish handles listings, if available).

## Done when

Extension code (entitlement helper, upgrade/restore hooks, checkout launch, each manifest addition justified: `identity` + `oauth2`, optional `externally_connectable`, API access via CORS for the extension origin rather than broad host permissions) and backend handlers or a contract file exist, with a test-mode `.env.example`. Final message: provider and why, files changed, test results actually observed (or what could not run), env/dashboard steps, live-mode switch (user's decision), listing disclosure.
