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
| Storage    | Public images via an image hosting service; private files via Cloudflare R2 — later stages |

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
  server.ts                          Entry point (listen)
  app.ts                             Express app: CORS, JSON, routes, error handling
  config/env.ts                      Environment config (dotenv)
  common/middleware/errorHandler.ts  Consistent JSON errors + 404 handler
  modules/health/
    health.routes.ts                 GET /api/health
    health.controller.ts
```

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
Invoke-RestMethod http://localhost:5000/api/health
# { success: true, status: "ok", service: "pixelmart-server", timestamp: "..." }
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

- Server: `PORT`, `NODE_ENV`, `CLIENT_URL`, `MONGODB_URI`, plus Better Auth /
  Google OAuth placeholders reserved for later stages.
- Client: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_APP_NAME`.

## Domain (later stages)

- Roles: exactly **Admin, Seller, Buyer**.
- Collections: `users`, `products`, `categories`, `orders`, `reviews`,
  `sellerApplications` (Better Auth infrastructure collections are separate).

## Verification (this stage)

- `client`: `npm run lint`, `npm run typecheck`, `npm run build`, dev server smoke test.
- `server`: `npm run lint`, `npm run typecheck`, `npm run build`, dev server smoke test
  (`GET /api/health`, plus 404 JSON for an unknown route).
