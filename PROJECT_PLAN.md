# PixelMart — Project Plan

PixelMart is a multi-vendor digital product marketplace. Permanent rules live in
[`AGENTS.md`](./AGENTS.md); read them before making changes.

This stage initializes the separate `client/` and `server/` applications only.
No business features are implemented yet.

## Stack

| Area       | Choice                                                                                    |
| ---------- | ----------------------------------------------------------------------------------------- |
| Client     | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, Motion (later stages)           |
| Server     | Express.js, TypeScript, MongoDB, modular architecture                                     |
| Auth       | Better Auth (MongoDB adapter, Google OAuth, JWT plugin) — later stages                    |
| Payments   | SSLCommerz — later stages                                                                 |
| AI         | Gemini API — later stages                                                                 |
| Storage    | Public images via an image hosting service; private files via Supabase Storage (S3-compatible, `S3_*` env) |

## Repository Layout

```text
PixelMart/
  AGENTS.md          Permanent project rules
  PROJECT_PLAN.md    This document
  client/            Next.js application (separate Git repository)
  server/            Express application (separate Git repository)
```

Each app has its own `package.json`, `node_modules`, lockfile, ESLint, Prettier,
TypeScript config, scripts, `.env.example`, and Git repository. The root
repository only tracks `AGENTS.md`, `PROJECT_PLAN.md`, and `.gitignore`.

## Structure

Keep each app to the standard layout for its stack — no extra folders or files
beyond what the pattern and this stage need. New feature folders are added only
when a feature is implemented.

### Client (`client/`)

```text
src/
  app/
    layout.tsx       Root layout
    page.tsx         Homepage placeholder
    globals.css      Tailwind directives
```

Plus the standard Next.js/TS/Tailwind/ESLint config files at the root of `client/`.

### Server (`server/`)

Modular pattern: one folder per module under `src/modules/`, shared code under
`src/common/`, configuration under `src/config/`.

```text
src/
  server.ts                          Entry point: DB connect, listen, graceful shutdown
  app.ts                             Helmet, logging, CORS, rate limit, JSON, /api/v1 routes
  routes/index.ts                    API route aggregation (mounted at /api/v1)
  config/
    env.ts                           Zod-validated environment (fails fast on bad vars)
    database.ts                      Mongoose connection, status, and ping (Atlas via env)
  common/
    errors/ApiError.ts               Operational errors (status + message)
    middleware/
      errorHandler.ts                Centralized JSON errors + 404 handler
      validateRequest.ts             Zod validation for body/query/params
      requestLogger.ts               Method, path, status, duration per request
    utils/
      asyncHandler.ts                Forwards rejected promises to the error handler
      apiResponse.ts                 Consistent success envelope
  modules/health/
    health.routes.ts                 GET /api/v1/health, GET /api/v1/health/database
    health.controller.ts
    health.service.ts
    health.validation.ts             Zod query schema example
```

Domain modules follow the same route/controller/service/model/validation
pattern as they are implemented; no domain models exist yet.

Plus the standard TS/ESLint config files at the root of `server/`.

## Prerequisites

- Node.js 20+ and npm
- Git

## Setup

Run the client and server in two separate terminals.

### 1. Server

```powershell
cd server
copy .env.example .env
npm install
npm run dev
```

Server runs at <http://localhost:5000>. Health check:

```powershell
Invoke-RestMethod http://localhost:5000/api/v1/health
Invoke-RestMethod http://localhost:5000/api/v1/health/database
# Health responds without a database; the database endpoint reports
# connected/disconnected (with ping result) and never exposes the URI.
```

### 2. Client

```powershell
cd client
copy .env.example .env.local
npm install
npm run dev
```

Client runs at <http://localhost:3000> (homepage placeholder).

## Scripts

Both apps expose the same script names (run from each app's directory):

| Script              | Client                            | Server                                   |
| ------------------- | --------------------------------- | ---------------------------------------- |
| `npm run dev`       | `next dev`                        | `tsx watch src/server.ts` (auto-reload)  |
| `npm run build`     | `next build`                      | `tsc` → `dist/`                          |
| `npm run start`     | `next start`                      | `node dist/server.js`                    |
| `npm run lint`      | ESLint (Next.js flat config)      | ESLint (flat config + typescript-eslint) |
| `npm run typecheck` | `tsc --noEmit` (strict)           | `tsc --noEmit` (strict)                  |
| `npm run format`    | Prettier (write)                  | Prettier (write)                         |
| `npm run format:check` | Prettier (check)               | Prettier (check)                         |

## Environment Variables

See each app's `.env.example`. Copy it (`copy .env.example .env` on the server,
`copy .env.example .env.local` on the client) and fill in values locally.
Never commit secrets.

- Server: `PORT`, `NODE_ENV`, `CORS_ORIGINS` (comma-separated), `RATE_LIMIT_WINDOW_MS`,
  `RATE_LIMIT_MAX`, `MONGODB_URI` (required in production), plus Better Auth /
  Google OAuth placeholders reserved for later stages. All values are validated
  with Zod at startup.
- Client: `NEXT_PUBLIC_API_URL` (`http://localhost:5000/api/v1`), `NEXT_PUBLIC_APP_URL`,
  `NEXT_PUBLIC_APP_NAME`.

## Domain Models

Exactly six marketplace collections — no more. Each lives in its module as
`<name>.model.ts` with schema validation, enums, timestamps, and indexes:

| Collection           | Key fields                                                                                                                                                                | Relationships                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `users`              | `authUserId` (unique, links to Better Auth), `email`/`name`, `role` (`Admin`/`Seller`/`Buyer`), `accountStatus`, embedded `cart[]`, `wishlist[]`                         | Cart/wishlist reference `products`. A seller is a user with role `Seller` — no separate collection. |
| `categories`         | `name`/`slug` (both unique), `isActive`, `sortOrder`                                                                                                                      | Flat taxonomy; each product belongs to one category.                                               |
| `products`           | `name`, `slug` (unique), `price` + optional `discountPrice` (< price), `status` (`Pending`/`Approved`/`Rejected`/`Archived`), `thumbnailUrl`/preview images, `digitalFile` (S3 `storageKey`, `fileType`, `fileSize`), tags, `rejectionReason` | `seller` → `users`, `category` → `categories`. Denormalized `rating`, `reviewsCount`, `totalSales` maintained by review/order services. |
| `orders`             | `orderNumber` (unique), `buyer` + immutable buyer snapshot, totals + `currency`, `status` (`pending_payment`→`paid`→`delivered`, `cancelled`/`refunded`/`failed`)       | `items[]` are immutable snapshots (product/seller refs + title, price, quantity at purchase). `paymentTransactions[]` embed each SSLCommerz attempt. One order may span several sellers (seller lives on the item). |
| `reviews`            | `rating` (integer 1–5), `body`, `verifiedPurchase`, `status` (`published`/`hidden`)                                                                                      | `product` + `buyer` unique (one review per buyer per product); optional `order` ref proving a verified purchase — set only by the review service. |
| `sellerApplications` | store/contact fields, `status` (`pending`/`approved`/`rejected` + required rejection reason), `reviewedBy`/`reviewedAt`                                                 | `applicant` → `users`; approval promotes that user's role to `Seller`. Partial unique index allows only one pending application per applicant. |

Better Auth keeps its own internal collections (`user`, `session`, `account`,
`verification`) — the marketplace `users` collection never replaces them; it
only links via `authUserId` and holds marketplace profile data.

Lifecycle/enforcement boundary: models validate shape, enums, ranges, unique
and partial indexes, and snapshot immutability. Transitions (product approval,
role promotion on application approval, verified-purchase checks, totals
recomputation) belong to the service layer — clients never supply
roles, prices, payment status, or ownership facts.

### Products & Categories API (`/api/v1`)

- Categories: public `GET /categories`, `GET /categories/:slug` (active only);
  Admin `POST/PATCH/DELETE /categories` (delete blocked with 409 while products
  reference it). Slugs auto-generate from names; duplicates → 409.
- Products public: `GET /products` (Approved + active category only; search,
  category slug/id, tag, effective-price range, sort, pagination) and
  `GET /products/:slug`. Private `digitalFile` is stripped from public responses.
- Products seller (`verifySeller`, ownership-checked): `POST /products` (always
  starts `Pending`; server-owned fields are rejected), `GET/PATCH/DELETE
  /products/seller[/:id]`. Important edits (name, description, category, prices,
  images, digital file) to an Approved product return it to `Pending`; edits to a
  Rejected product resubmit it as `Pending`.
- Products admin (`verifyAdmin`): `GET /products/admin`,
  `PATCH /products/admin/:id/approve|reject|archive`, `DELETE /products/admin/:id`.
  Approval requires a digital file; rejection requires a reason.
- Explore (`/explore`): all searching/filtering/sorting/pagination runs in
  MongoDB via the public products API (`search` over name/description/tags,
  `category`, effective-price range, `minRating`, `fileType`, featured, sort,
  page/limit — responses carry `total`, `page`, `totalPages`, `limit`). The
  page URL mirrors every filter (`/explore?search=&category=&minPrice=&…`),
  so results are shareable and navigable with the back button.
- Product details (`/products/:slug`): gallery/previews, price/discount,
  rating + sales, safe file metadata (type/size — never the storage key),
  tags, seller profile with published count, and published reviews with
  verified-purchase badges. Buy Now / Add to Cart use the embedded cart API
  (`GET /cart`, `POST /cart/items`, `DELETE /cart/items/:productId`, all
  JWT-protected; products must be Approved in an active category). Guests are
  sent to `/login?returnTo=<product path>` and land back on the product after
  signing in (email or Google); `/cart` shows the saved cart with subtotal
  (checkout itself is a later stage).

## Seller Dashboard (`/dashboard/seller`)

Layout with responsive sidebar (desktop) + scrollable top navigation (mobile),
gated server-side by `verifySeller` (DB role) and client-side by the same
check — pending/rejected applicants see their application status instead.
Pages: Overview, Add Product, My Products (+ edit at `products/:id/edit`),
Sales, Earnings, Reviews, Profile.

- Analytics endpoints (`/api/v1/seller/stats/overview|monthly|best-selling`,
  `/seller/sales`, `/seller/reviews`) aggregate in MongoDB over **verified
  paid orders only** (status paid/delivered + a successful payment
  transaction), using immutable order-item snapshots scoped to the seller.
  Earnings: gross, 10% commission, 90% net. Monthly series zero-fills gaps.
- Product CRUD reuses the seller product APIs with ownership checks and
  rejection reasons surfaced in My Products; uploads go through
  `POST /api/v1/uploads/image` (public image hosting; JPEG/PNG/WebP/GIF/AVIF,
  ≤5 MB default) and `POST /api/v1/uploads/file` (private files in Supabase
  Storage via the S3 protocol — `S3_ENDPOINT`/`S3_REGION`/`S3_ACCESS_KEY_ID`/
  `S3_SECRET_ACCESS_KEY`/`S3_BUCKET_NAME`, path-style addressing). Both upload
  routes return 503 until `IMAGE_HOSTING_API_KEY` / `S3_*` env vars are
  configured (see
  `server/.env.example`); the product form also accepts pasted image URLs.
- Reviews page is read-only: average rating, 5→1 distribution, and the
  seller's published reviews with verified-purchase badges.

## Checkout & SSLCommerz Payments

- `POST /api/v1/orders/checkout` (JWT) builds a `pending_payment` order from
  the buyer's embedded cart, re-validating availability and re-pricing every
  item from MongoDB (client amounts are never accepted — strict schema).
  Line items are immutable snapshots (title, prices, seller at purchase
  time); subtotal/discount/grand total are computed server-side and the cart
  is cleared. `GET /orders/me[/:id]` lists the buyer's own orders.
- `POST /api/v1/payments/initiate` (JWT, buyer must own the order) creates a
  server-generated `tran_id`, records an `initiated` payment transaction, and
  starts an SSLCommerz session (form POST to the gateway with server-side
  store credentials, `SSLCOMMERZ_STORE_ID`/`SSLCOMMERZ_STORE_PASSWORD` env).
  Returns the gateway redirect URL; sandbox/live and base URL are env-driven
  (`SSLCOMMERZ_IS_SANDBOX`, `SSLCOMMERZ_BASE_URL`).
- Callbacks `POST /payments/sslcommerz/{success,fail,cancel,ipn}`: browser
  callbacks redirect (303) to `/checkout/result?status=…&order=…&id=…`; IPN
  answers JSON. **Orders become paid only after validation through the
  SSLCommerz validation API** (tran_id, amount, currency, and signature-side
  status must all match the stored transaction). Invalid/wrong-amount
  callbacks mark the transaction failed and leave the order pending for
  retry; duplicate callbacks are idempotent (no double sales counting, via
  an atomic pending→paid transition). Failed/cancelled attempts keep the
  order payable with a fresh transaction. Client-supplied amounts/statuses
  are never trusted. Automated seller payouts are out of scope.
- Client: `/checkout` (subtotal/discount/total review → gateway redirect)
  and `/checkout/result` (re-fetches the order by id with the buyer's JWT
  and displays the DB-confirmed status, with a retry-payment action for
  still-pending orders).

### Stripe (alternative gateway)

Stripe Checkout is integrated server-side via the official `stripe` SDK as an
independent alternative to SSLCommerz (both remain available;
`GET /api/v1/payments/methods` reports which are configured, and checkout
lets the buyer pick). Sessions are created server-side from the stored order
amount (`POST /payments/initiate` with `provider: "stripe"`); the session id
and PaymentIntent id are stored on the existing embedded payment transaction
(`provider: "stripe"`, `transactionId` = Checkout Session id,
`gatewayReference` = PaymentIntent id). Paid status is applied **only** from
signature-verified webhooks (`POST /api/v1/payments/stripe/webhook`, raw body
mounted before the JSON parser): `checkout.session.completed`
(`payment_status=paid`), `async_payment_succeeded`, and
`payment_intent.succeeded` finalize through the same atomic
pending→paid transition as SSLCommerz (amount/currency/metadata checked
against the stored transaction, duplicates idempotent);
`async_payment_failed`/expiry mark the transaction failed/cancelled and
leave the order payable. Success/cancel return to `/checkout/result`.

**Eligibility (important):** as of the Stripe global-availability page,
Bangladesh is **not** a supported merchant country, so a Bangladesh-based
account cannot onboard directly; production use requires an entity in a
supported country (e.g. a US company via Stripe Atlas) with local payout
banking. BDT is also not a chargeable Stripe currency, so Stripe charges use
`STRIPE_CURRENCY` (default `usd`) and convert BDT totals only via the
explicit `STRIPE_BDT_PER_USD` rate. Until an eligible account exists, Stripe
stays optional/unconfigured (503 on initiation, hidden/disabled in checkout)
and SSLCommerz remains the production gateway for Bangladesh. Setup:
`STRIPE_SECRET_KEY` + `STRIPE_WEBHOOK_SECRET` from the Dashboard, register
the webhook endpoint `<PUBLIC_API_URL>/api/v1/payments/stripe/webhook` for
the checkout-session/payment-intent events above, and test locally with
`stripe listen --forward-to localhost:5000/api/v1/payments/stripe/webhook`.

## Authentication

Better Auth (MongoDB adapter, its own `user`/`session`/`account`/`verification`
+ plugin collections) serves at `/api/auth/*` on the server; the versioned
domain API stays under `/api/v1`. Client auth uses the official
`better-auth/react` client (`src/lib/auth-client.ts`) with the JWT client plugin.

- Email/password sign-up (`/signup`) and sign-in (`/login`): name, email,
  optional profile image URL, password. Password policy (enforced on the
  server and in the form): minimum 6 characters with uppercase and lowercase.
- Google OAuth (`Continue with Google`); register redirect URI
  `<BETTER_AUTH_URL>/api/auth/callback/google` in Google Cloud Console.
- Every registration starts as **Buyer**: the Better Auth `role` additional
  field is server-owned (`input: false`, default `Buyer`), so clients cannot
  specify a privileged role, and a marketplace `users` profile is created by
  a database hook on user creation.
- Sessions persist in MongoDB for 7 days (refreshed at most daily); expired
  sessions resolve to signed-out on the client. No email verification and no
  password-reset flow.
- JWT plugin: signed-in clients obtain 15-minute API tokens from
  `/api/auth/token` (payload includes id/email/name/image/role) and verifiers
  use `/api/auth/jwks`.
- Express JWT middleware (`src/common/middleware/verifyToken.ts`): verifies
  signature (JWKS, EdDSA), issuer, audience, and expiry with `jose`, then loads
  the marketplace user by token subject from MongoDB. `verifyToken`,
  `verifyAdmin`, `verifySeller`, and `verifyBuyer` (exact-role guards) attach
  that DB user as `req.currentUser`; token role claims are never trusted.
  Missing/invalid/expired tokens → 401, suspended/deactivated accounts →
  403, wrong role → 403. `requireResourceOwner` / `assertResourceOwnership`
  (`src/common/utils/ownership.ts`) enforce server-side ownership on
  protected operations (Admins bypass). Authenticated profile endpoints:
  `GET/PATCH /api/v1/auth/me` (strict schema — `role`, `accountStatus`, ids,
  and email in the body are rejected).
- Required env (server): `BETTER_AUTH_SECRET` (≥32 chars), `BETTER_AUTH_URL`,
  `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` — all required in production.

## Buyer Dashboard (`/dashboard/buyer`)

Same responsive sidebar/top-navigation pattern as the seller dashboard,
gated to signed-in users (guests redirect to login with a return path).
Pages: Overview, My Purchases, My Reviews, Profile. All data is the buyer's
own, scoped by the JWT subject against MongoDB:

- `GET /api/v1/buyer/stats/overview` aggregates verified purchases only
  (paid/delivered + successful transaction): total purchases, total spent,
  distinct downloadable products, review count, recent purchases, and recent
  downloads (from embedded `downloadEvents`).
- `GET /api/v1/buyer/eligible-products` lists purchased products the buyer
  has not reviewed yet (latest qualifying order per product) for the
  My Reviews page, which also provides edit/delete for existing reviews.
- Purchases page shows order ID, date, products, amount, payment status,
  and order status in a responsive table with an expandable detail panel
  (sanitized transaction history + per-item downloads) fed by
  `GET /orders/me/:id`.
- Profile edits name/avatar/bio/phone via `PATCH /auth/me`; email, role,
  and account status render read-only.

## Admin Dashboard (`/dashboard/admin`)

Sidebar/top-navigation layout gated to DB-verified Admins (same responsive
pattern as the other dashboards); every `/api/v1/admin/*` endpoint also
enforces `verifyAdmin` (DB role per request). Seller Applications and Reviews
reuse the existing `/admin/applications` and `/admin/reviews` pages.

- Overview: dynamic user/product counts, verified revenue (paid/delivered
  orders with a successful transaction only), pending queues, a dual
  monthly registrations + revenue chart, and category distribution — all
  MongoDB aggregations (`/admin/stats/overview|monthly|category-distribution`).
- Users: search/filter/pagination with published counts; role changes and
  block/unblock (`PATCH /admin/users/:id/role|status`) sync the Better Auth
  role field. The **only active Admin** cannot be demoted or blocked (409),
  and admins cannot change their own role/status (403/409) — verified token
  checks then reject blocked users everywhere.
- Products: approve/reject (reason required)/archive/delete via the existing
  admin product endpoints.
- Orders & Payments: searchable/filterable/paginated lists with payment
  validation details (provider, transaction/gateway references, amounts,
  statuses, failure reasons). There is deliberately **no manual payment
  confirmation** — paid status only ever comes from verified gateway
  callbacks.

## Downloads & Reviews

- Downloads (`GET /api/v1/downloads/:productId[/access]`, JWT): only a verified
  purchaser (paid/delivered order with a successful payment transaction
  containing the product, buyer matched from the token subject on every
  request) can download. The API records a `downloadEvents` entry on the
  order (product, timestamp, IP, user agent — embedded, keeping the six
  collections) and returns a short-lived pre-signed Supabase S3 URL
  (`DOWNLOAD_URL_EXPIRES_SECONDS`, default 600s). Sellers/non-purchasers get
  403. UI: Download button on product details (purchasers only) and per-item
  buttons on `/orders`.
- Reviews: only verified purchasers can create (`POST /reviews`, sets
  `verifiedPurchase` + order ref server-side; sellers cannot review their own
  products), one per buyer per product (409 on duplicate). Owners can
  `PATCH`/`DELETE` their own published review; every create/update/delete/
  moderation recalculates the product's `rating`/`reviewsCount` aggregates
  from published reviews. Admins moderate via
  `GET /reviews/admin`, `PATCH /reviews/admin/:id/moderate`
  (hide requires a reason, recorded with reviewer + timestamp; publish
  restores), and `DELETE /reviews/admin/:id` (reason required, soft-removes
  to hidden). Product pages show a write/edit/delete review UI gated by the
  `GET /reviews/me/product/:productId` eligibility endpoint; the seller
  dashboard Reviews page remains read-only.

## AI Recommendations (`/recommendations`)

`POST /api/v1/ai/recommendations` (public, dedicated rate limit via
`AI_RATE_LIMIT_PER_MINUTE`, strict Zod body: `query` 3–300 chars, `limit` 1–12):

1. **Retrieve** up to 40 candidate products from MongoDB — keyword matches
   (name/description/tags) among Approved products in active categories,
   filled with best-selling approved products when the match pool is thin.
2. **Send only catalog metadata** (id, name, truncated description, category,
   seller, prices, tags, rating/sales, file type — never storage keys or
   credentials) to Gemini (`@google/genai` SDK, `GEMINI_API_KEY` server-only,
   model from `GEMINI_MODEL`, default `gemini-2.5-flash`) with a structured
   JSON schema response.
3. **Validate returned IDs against the database**: unknown/invented IDs are
   dropped, duplicates removed, order preserved, then products are re-fetched
   (Approved + active category rechecked) so prices/details always come from
   MongoDB. Each result carries the model's one-sentence explanation.
4. Missing key → 503; Gemini/parse failures → 502 (never invented products).

The frontend (`/recommendations`, linked from the navbar as “AI Discover”
and from Explore) provides natural-language search with suggestion chips,
loading skeletons, per-result explanations, and empty/error states.

## Verification (this stage)

- `client`: `npm run lint`, `npm run typecheck`, `npm run build`, dev server smoke test.
- `server`: `npm run lint`, `npm run typecheck`, `npm run build`, API smoke tests
  (`GET /api/v1/health`, `GET /api/v1/health/database`, 400 on invalid query/JSON,
  404 JSON for an unknown route, CORS/Helmet/rate-limit headers, invalid-env exit).
