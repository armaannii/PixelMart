# PixelMart

PixelMart is a multi-vendor digital product marketplace for templates, fonts, UI kits,
icons, and other downloadable digital goods. Buyers discover and purchase approved products,
sellers apply, get verified, list products through an admin moderation queue, and earn from
verified sales (90% net after a 10% commission), and admins operate the whole marketplace.

## Live URL

**Not deployed yet.** PixelMart currently runs locally only
(frontend `http://localhost:3000`, API `http://localhost:5000`).
Deployment requires the production environment configuration described in
[`server/.env.example`](./server/.env.example) (public `BETTER_AUTH_URL`, live frontend origin
in `CORS_ORIGINS`, gateway credentials, and a publicly reachable HTTPS API URL for payment
webhooks). No live deployment has been verified as part of this repository's test runs.

## Repository layout

| Path                          | Contents                                                                                     |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| [`client/`](./client)         | Next.js 15 (App Router) storefront + dashboards — **its own Git repository**                   |
| [`server/`](./server)         | Express API (TypeScript, modular) — **its own Git repository**                                 |
| [`AGENTS.md`](./AGENTS.md)    | Permanent project rules (stack, roles, collections, security invariants)                       |
| [`PROJECT_PLAN.md`](./PROJECT_PLAN.md) | Architecture, domain-model relationships, API and workflow documentation            |

Each app is an independent Git repository with its own `package.json`, lockfile, and tooling.
No git remotes are configured yet — after creating GitHub/GitLab repositories, add them with
`git -C client remote add origin <url>` and `git -C server remote add origin <url>` and link
them here.

## Features

**Storefront**
- Editorial homepage (hero search, asset showcase, featured/trending/recent products,
  featured creators, verified reviews, how-it-works, become-a-seller CTA)
- Explore with MongoDB-powered search (name/description/tags), category/price/rating/file-type
  filters, 5 sort orders, backend pagination, and full URL query synchronization
- AI recommendations (`/recommendations`): natural-language discovery via Gemini, grounded in
  real catalog IDs validated against MongoDB
- Product details (gallery, seller profile with verified badge, file metadata, tags),
  Buy Now / Add to Cart, wishlist hearts, product comparison (up to 3, persisted locally)

**Accounts & dashboards**
- Better Auth: email/password (min. 6 chars, upper + lowercase), Google OAuth, persistent
  sessions, JWT plugin for API tokens; three roles — Admin, Seller, Buyer — always assigned
  by the server
- Seller flow: apply → admin approval promotes Buyer→Seller atomically; seller verification
  with admin approval and verified badges
- Seller dashboard: overview stats, product CRUD with re-approval on important edits,
  image/private-file uploads, sales, earnings (gross/10% commission/90% net), monthly charts,
  best sellers, read-only reviews, profile
- Buyer dashboard: purchase/spending/download/review overview, purchases with transaction
  details, review management, profile
- Admin dashboard: dynamic totals and verified revenue, monthly registrations & revenue
  charts, category distribution, user role/block management (sole-admin protected),
  seller applications & verifications, product moderation, orders, payments, review moderation

**Commerce**
- Embedded cart in the user document (duplicate-safe, server-side purchasable checks)
- Checkout creates pending orders with immutable price/product snapshots; totals are always
  computed server-side
- **Stripe Checkout** (the only gateway) payment initiation; orders become paid only
  after signature-verified Stripe webhooks, with idempotent callback handling and
  retry support; free ($0) orders complete without a gateway
- Secure downloads: verified purchasers only, short-lived signed Supabase S3 URLs,
  download events recorded on the order
- Verified-purchase reviews (one per buyer per product) with aggregate rating maintenance
  and admin moderation with required reasons
- Product-update notifications to previous purchasers (embedded in user documents),
  surfaced via a navbar notification bell

## Tech stack

| Area       | Choice                                                                                    |
| ---------- | ----------------------------------------------------------------------------------------- |
| Client     | Next.js 15 App Router, TypeScript (strict), Tailwind CSS 3, shadcn/ui components, Motion  |
| Server     | Express 4, TypeScript (strict), MongoDB via Mongoose 9, modular architecture              |
| Auth       | Better Auth (MongoDB adapter, Google OAuth, JWT plugin + JWKS verification in Express)    |
| Payments   | Stripe Checkout (only gateway; see eligibility note in `server/.env.example`)              |
| AI         | Google Gemini (`@google/genai`, server-only)                                                |
| Storage    | Public images via an image hosting service; private files in Supabase Storage (S3-compatible) |

Domain data lives in exactly six collections — `users`, `products`, `categories`, `orders`,
`reviews`, `sellerApplications` — with Better Auth's internal collections kept separate.
See [`PROJECT_PLAN.md`](./PROJECT_PLAN.md) for the full schema relationship documentation.

## Quick start

Prerequisites: **Node.js 22.12+** (24 recommended) and npm. MongoDB Atlas (or any MongoDB)
for the API database; a Supabase project if you enable private file uploads.

```powershell
# 1) API
cd server
copy .env.example .env   # fill in MONGODB_URI, BETTER_AUTH_SECRET, GOOGLE_*, STRIPE_*, S3_*
npm install
npm run dev              # http://localhost:5000  (health: /api/v1/health)

# 2) Web app (second terminal)
cd client
copy .env.example .env.local   # NEXT_PUBLIC_API_URL defaults to http://localhost:5000/api/v1
npm install
npm run dev              # http://localhost:3000
```

Seed demo data (optional): sign up a seller and an admin through the UI/API, promote their
`users.role` in MongoDB (`Seller`/`Admin`), then create categories/products and approve them
from the admin dashboard.

## Scripts (each app)

| Script               | Client                                   | Server                                  |
| -------------------- | ---------------------------------------- | --------------------------------------- |
| `npm run dev`        | `next dev`                               | `tsx watch src/server.ts`               |
| `npm run build`      | `next build`                             | `tsc` → `dist/`                          |
| `npm run start`      | `next start`                             | `node dist/server.js`                   |
| `npm run lint`       | ESLint (Next flat config)                | ESLint (flat config + typescript-eslint)|
| `npm run typecheck`  | `tsc --noEmit` (strict)                  | `tsc --noEmit` (strict)                 |
| `npm run format`     | Prettier (write)                         | Prettier (write)                        |
| `npm run format:check` | Prettier (check)                       | Prettier (check)                        |

## Environment (summary)

Server variables are validated with Zod at startup and documented in
[`server/.env.example`](./server/.env.example): database URI, Better Auth secret/URL and
Google OAuth, CORS origins, rate limits, Supabase S3 storage (`S3_*`), image hosting key,
Stripe credentials/webhook secrets, Gemini key, download-link expiry, and
upload size limits. The client needs only `NEXT_PUBLIC_API_URL` (API base, baked in at build
time), `NEXT_PUBLIC_APP_URL`, and `NEXT_PUBLIC_APP_NAME` — see
[`client/.env.example`](./client/.env.example). **Never commit real secrets.**

## Architecture notes

- **Authorization**: JWTs are verified against Better Auth's JWKS (signature, issuer,
  audience, expiry); role/status/ownership are always re-read from MongoDB per request.
  Clients can never set roles, prices, payment status, or ownership facts.
- **Payments**: orders are created pending with immutable snapshots; paid status is applied
  only by verified gateway callbacks (signature-verified Stripe webhooks),
  atomically and idempotently. Automated seller payouts are not implemented.
- **Storage**: private deliverables live in Supabase Storage (S3 protocol, path-style);
  buyers receive short-lived signed URLs only after a verified purchase.
- **AI**: candidate products are retrieved from MongoDB first, only metadata is sent to
  Gemini, and every returned ID is re-validated against the database before display.

## Verification status

Lint, typecheck, and production builds pass for both apps. The full workflow (auth
persistence across restarts, RBAC/ownership, search/filter/pagination, checkout +
mock-gateway payment verification and idempotency, downloads, reviews, wishlist/compare,
notifications, seller verification, admin operations, AI recommendations with a mock Gemini
endpoint, CORS, and page rendering) has been exercised end-to-end against ephemeral MongoDB
instances per feature. Live production deployment, real Google OAuth callbacks, real
Stripe transactions, a real Gemini API key, and production Supabase uploads were
not verified end-to-end in this environment (Supabase S3 upload was verified against a real
bucket during development in a prior session).
