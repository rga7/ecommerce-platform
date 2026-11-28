# Project guide for Claude

## What this is
A single-store ecommerce platform built with **Next.js** and **Stripe**. Customers browse products, add them to a cart and check out with Stripe; admins manage products, inventory and orders.

## Stack
- Framework: Next.js (App Router, TypeScript)
- Payments: Stripe (Checkout or Payment Element; webhooks for order status)
- Database: `<TBD, e.g. Postgres + Prisma>`
- Auth: `<TBD, e.g. NextAuth / Clerk>`
- Hosting: `<TBD, e.g. Vercel>`

## Commands
<!-- Update once package.json exists -->
- Install: `npm install`
- Run locally: `npm run dev`
- Build: `npm run build`
- Test: `npm test`
- Lint / type check: `npm run lint` and `npx tsc --noEmit`
- Stripe webhooks locally: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`

## How we work
- New features go through the `feature-workflow` skill: planner → builder → tester → security-reviewer.
- Wait for the user's approval of the plan before building.
- Keep changes small and focused; match the existing style.
- A task is not done until lint, type check and tests pass and the security review has no open blocking findings.
- Report results honestly: if a test fails or a step was skipped, say so.

## Next.js conventions
- Default to Server Components; add `"use client"` only where interactivity needs it.
- Anything touching secrets, prices or the database runs on the server (Server Actions, Route Handlers, or server-only modules).
- Mark server-only modules with `import "server-only"`.
- Only `NEXT_PUBLIC_*` env vars reach the browser; never put a secret behind that prefix.

## Stripe rules
- Use **test mode** keys locally and in previews; live keys only in production env vars.
- Build Checkout Sessions / PaymentIntents from product IDs looked up on the server; never send a price from the client.
- An order is marked paid only from a verified Stripe webhook (`checkout.session.completed` / `payment_intent.succeeded`), never from the success-page redirect.
- Pass an idempotency key on create calls; make webhook handling idempotent (Stripe retries events).
- Store amounts as integer cents, as Stripe does.

## House rules
- Never commit secrets (`STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, DB URLs, auth secrets, `.env*` files).
- Never log card data, full addresses or other customer personal data.
- Never disable or skip a test to get a green run.
