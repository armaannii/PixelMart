# PixelMart — Project Rules

PixelMart is a multi-vendor digital product marketplace. These rules are permanent.

## Stack

- **Client:** Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, Motion.
- **Server:** Express.js, TypeScript, MongoDB, modular architecture.
- **Auth:** Better Auth with MongoDB adapter, Google OAuth, and JWT plugin.
- **Payments:** Stripe (only gateway). **AI:** Gemini API.
- **Storage:** Public images via an image hosting service; private product files via Supabase Storage (S3-compatible, `S3_*` env vars).

## Domain

- Exactly three marketplace roles: **Admin, Seller, Buyer**.
- Six marketplace collections: `users`, `products`, `categories`, `orders`, `reviews`, `sellerApplications`.
- Better Auth infrastructure collections are separate.

## Engineering

- Use strict TypeScript, reusable components, and modular services.
- Apply schema validation and consistent error handling everywhere.
- Avoid unnecessary dependencies and duplicated code.
- Inspect existing files before editing. Preserve working implementations.
- Implement only the requested stage. Do not prematurely build future stages.

## Security & Data Integrity

- Never trust client-provided roles, user IDs, prices, payment status, or ownership.
- Validate authorization and resource ownership on the server.
- Never expose secrets or private storage credentials.
- No fake dashboard statistics or hardcoded production data.

## UI

- Follow accessible, responsive, animation, and consistent UI design.

## Verification

- After each task, run relevant lint, typecheck, and tests; fix errors introduced by your changes.
