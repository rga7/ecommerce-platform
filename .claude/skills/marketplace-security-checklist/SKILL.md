---
name: marketplace-security-checklist
description: Use when reviewing code in this Next.js + Stripe ecommerce store for security issues, such as checkout, payments, orders, accounts, admin pages, or env vars.
---

# Ecommerce security checklist (Next.js + Stripe)

Skip items that don't apply to the change.

## Stripe and checkout
- [ ] Checkout Session / PaymentIntent line items are built on the server from product IDs; prices, discounts, tax and shipping never come from the client.
- [ ] Quantities are validated (positive integers, within stock and per-order limits).
- [ ] Orders are marked paid only from a webhook whose signature is verified with `stripe.webhooks.constructEvent` and `STRIPE_WEBHOOK_SECRET`, using the raw request body.
- [ ] Webhook handling is idempotent (store processed event IDs); duplicate or out-of-order events don't double-fulfil or double-refund.
- [ ] Stripe create calls pass an idempotency key.
- [ ] The success page only shows status; it doesn't fulfil the order.
- [ ] Refunds and coupon/promotion codes can only be issued by admins, and coupons can't be reused or stacked beyond their rules.
- [ ] No card data touches our servers or logs; payment details go through Stripe Checkout or Elements.
- [ ] Amounts are integer cents and the currency is fixed on the server.
- [ ] Stock is reserved or checked atomically, so two buyers can't both get the last item.

## Next.js specifics
- [ ] Secrets are only read in server code; nothing secret uses the `NEXT_PUBLIC_` prefix or is passed as a prop to a Client Component.
- [ ] Every Server Action and Route Handler checks authentication and authorization itself (they are public endpoints, even if no UI links to them).
- [ ] Middleware isn't the only auth check for sensitive routes; the handler checks too.
- [ ] Server Action and Route Handler inputs are validated (e.g. with zod).
- [ ] No user input reaches `dangerouslySetInnerHTML` without sanitizing.
- [ ] `next/image` remote patterns and any server-side fetches of user-supplied URLs are restricted (no SSRF).
- [ ] Cached or static pages never contain one user's private data.

## Accounts and admin
- [ ] Customers can only see or change their own orders, carts and addresses (no IDOR via guessable IDs).
- [ ] Admin pages and actions check the admin role on the server, and admin actions are logged.
- [ ] Login, signup and password reset are rate-limited; sessions expire and are invalidated on logout and password change.
- [ ] Changing email or saved addresses requires re-authentication.

## Data and secrets
- [ ] No `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, DB URL or auth secret in code, logs or the repo; `.env*` is in `.gitignore`.
- [ ] Test-mode keys in development and previews; live keys only in production.
- [ ] Database queries are parameterized (ORM or prepared statements).
- [ ] Customer personal data is collected only when needed and never logged in full.

## Abuse
- [ ] Rate limits on checkout, search, login and public APIs.
- [ ] Stripe Radar rules are considered for card-testing attacks on checkout.
- [ ] Errors don't leak stack traces or internal details to users.
