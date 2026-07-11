# 07: Maintenance Runbook

For the maintainer (the project lead). With a self-owned stack there is no platform support
line; this doc is that line. Keep it current as the build evolves.

---

## The pre-launch blockers (must ALL be resolved before taking real money)

These are non-technical; only the owner can resolve them.

1. **Paddle manufacturing / supply chain.** Confirm who physically makes a customized paddle
   and exactly which options can be produced. The customizer launches with only visual
   options live (safe to promise). Do NOT enable dormant spec options (core/surface/weight/
   shape/handle/grip) until the owner confirms he can actually make them. Selling an
   unfulfillable option means refunds + chargebacks.
2. **Rookas FC jersey licensing.** If Rookas FC is a real club, confirm the right to sell
   branded merchandise. Otherwise pull the product.
3. **Product photography.** Clean cut-out images (transparent background, soft shadow) are
   mandatory for the hero and customizer to look premium. A phone + lightbox +
   background-removal gets ~80% there. This is the top visual risk: a wall-photo breaks the
   green hero.
4. **Global tax registration.** Selling worldwide creates VAT/GST duties in some regions.
   Stripe Tax calculates; registration thresholds are the owner's responsibility. Get advice.
5. **Legal/business.** Texas sales tax permit; business entity; Terms, Privacy, Shipping,
   Returns/Warranty pages (Stripe also requires clear policies).

---

## Routine operations

### Add a product
1. Medusa admin -> Products -> Create.
2. Add title, description, images (Cloudinary), price, and variants (e.g. sizes).
3. Set inventory. Save. It appears on the storefront automatically.

### Fulfill an order
1. Medusa admin -> Orders -> open the order.
2. For a **custom paddle**: open the line-item metadata; review the spec sheet + PNG proof.
   If `requires_approval` (an uploaded graphic), approve it first (see below).
3. Create fulfillment -> generate a Shippo label -> mark shipped. Customer gets email.

### Approve a custom-paddle upload
1. Orders flagged `requires_approval` show a badge.
2. Open the order; review the uploaded graphic + proof.
3. Approve (proceed to production) or reject (contact the customer / refund).
   Reject anything copyrighted or offensive.

### Issue a refund
1. Medusa admin -> Orders -> open -> Refund.
2. Choose full/partial; Stripe processes it. Confirm it shows in the Stripe dashboard.

### Turn on a dormant customizer option (after manufacturing confirmed)
1. In the storefront customizer config (`06-customizer-spec.md`, options config), set the
   option's `enabled: true` and fill its real choices.
2. Confirm pricing tiers still make sense. Deploy. Test a design end-to-end.

---

## Deploys

- **Storefront (Vercel):** push to `main`, auto-deploy. Preview deploys on PRs.
- **Backend (Railway/Render):** push to `main`, auto-deploy. Watch logs on first deploy
  after any plugin/env change.
- After any env-var change in a dashboard, redeploy for it to take effect.

---

## Health, backups, monitoring

- **Backups:** enable scheduled Postgres backups in Neon. Verify restore at least once.
- **Uptime:** add a monitor (e.g. a free uptime checker) on the storefront URL and the
  backend health endpoint.
- **Stripe:** watch for disputes/chargebacks; respond promptly with the order proof as
  evidence (another reason the PNG proof matters).
- **Errors:** consider Sentry on the storefront for runtime errors as volume grows.

---

## When something breaks: first checks

1. **Storefront up, can't load products?** Backend down or CORS. Check Railway logs;
   confirm `STORE_CORS` includes the storefront origin; confirm
   `NEXT_PUBLIC_MEDUSA_BACKEND_URL` is correct.
2. **Checkout fails?** Stripe keys (test vs live mismatch), webhook secret, or Stripe Tax
   config. Check Stripe dashboard logs.
3. **Images missing?** Cloudinary/S3 env vars or the `next/image` remote-pattern allowlist.
4. **Email not sending?** Resend API key + verified sending domain.
5. **Custom order missing its design?** The line-item metadata/proof wasn't attached at
   add-to-cart; check the customizer's add-to-cart payload (`06`).

---

## Growth backlog (post-launch, optional)

- Klaviyo for richer abandoned-cart + welcome flows.
- More customizable products (the customizer is built to extend).
- Enable dormant paddle spec options as manufacturing allows.
- Reviews/social proof on PDPs.
- More languages/currencies as the global audience grows.
