# Threat Model

## Project Overview

This project is a public-facing streetwear storefront deployed at `https://tylayyships.online`. It uses a pnpm monorepo with a React/Vite storefront in `artifacts/store`, an Express 5 API in `artifacts/api-server`, PostgreSQL via Drizzle in `lib/db`, Clerk for user authentication, Stripe for card payments, and Resend for email notifications. In production, the Express server serves the built storefront and exposes the API at `/api/*`.

Production scope for security scanning is limited to code reachable from the deployed Express app and the storefront it serves. `artifacts/mockup-sandbox` is treated as dev-only unless production reachability is demonstrated. Assume `NODE_ENV=production` in production. Deployment visibility is public, so all public routes and unauthenticated endpoints are internet-reachable.

## Assets

- **Order records and customer data** — order IDs, customer names, customer emails, item selections, totals, delivery method, and payment state in `orders`.
- **Support and VIP contact data** — names, emails, phone numbers, and support message contents in `messages` and `vips`.
- **Administrative access** — the admin dashboard and its ability to read order/message/VIP data and modify order status.
- **Payment integrity** — Stripe checkout session creation, webhook processing, and the guarantee that paid orders reflect real successful payments for legitimate catalog items at server-authorized prices.
- **Authentication-linked order history** — `/api/my-orders` data returned for signed-in users based on Clerk identity.
- **Application secrets** — database credentials, Clerk secret key, Stripe secret/webhook secrets, Resend API key, and any admin secret.

## Trust Boundaries

- **Browser to API** — all storefront requests to `/api/*` cross from an untrusted client into trusted server logic.
- **Public to authenticated** — most shop flows are public, while `/api/my-orders` depends on a valid Clerk session.
- **Public to admin** — `/api/admin`, `/api/admin/data`, and `/api/admin/order/:orderId` expose highly sensitive data and state changes.
- **API to database** — API handlers can read and mutate all order, support, VIP, and product data.
- **API to third parties** — the server talks to Stripe, Clerk, and Resend using secrets.
- **Webhook boundary** — `/api/stripe-webhook` accepts inbound events from Stripe and must reject forged or replayed events.

## Scan Anchors

- **Production entry points**: `artifacts/api-server/src/index.ts`, `artifacts/api-server/src/app.ts`, `artifacts/api-server/src/routes/*`
- **Highest-risk areas**: `artifacts/api-server/src/routes/shop.ts`, `artifacts/api-server/src/routes/stripe.ts`, `artifacts/api-server/src/routes/webhook.ts`, `artifacts/api-server/src/routes/admin.ts`, `artifacts/api-server/src/middlewares/clerkProxyMiddleware.ts`
- **Authenticated surface**: `/api/my-orders` via `artifacts/api-server/src/routes/myOrders.ts`
- **Admin surface**: `/api/admin*` via `artifacts/api-server/src/routes/admin.ts`
- **Dev-only area to usually ignore**: `artifacts/mockup-sandbox/**`

## Threat Categories

### Spoofing

This app relies on Clerk for user authentication and a separate admin secret for the admin dashboard. Protected user endpoints must require a valid Clerk session, and any admin capability must resist credential leakage, brute force, and replay. Webhook requests must be accepted only from Stripe with valid signatures.

### Tampering

The storefront sends cart contents, totals, shipping choices, and other order details from the browser to the API. The server must treat all of that as untrusted and derive authoritative prices, products, payment state, and order status server-side. Administrative state changes must only be possible for authorized admins.

### Information Disclosure

Orders, support messages, VIP signups, and account-linked order history contain personal and business-sensitive data. Public endpoints must not expose order details beyond what the requester is authorized to see, and admin-only data must not leak through weak auth, reflected/stored content, logs, or error handling.

### Denial of Service

Public write endpoints (`/api/checkout`, `/api/cashapp-order`, `/api/support`, `/api/vip`, `/api/order-lookup`, `/api/log-client-error`) are internet-facing and can be abused. They must enforce bounded request sizes, rate limits, and avoid expensive unbounded work per request.

### Elevation of Privilege

The biggest privilege boundary is between public users and the admin dashboard, and between ordinary users and other users' order data. Server-side authorization must be enforced independently of the frontend. Untrusted input must not be executable in admin/browser contexts, and payment/order flows must not let a user create or mark privileged business records as paid without verified payment.