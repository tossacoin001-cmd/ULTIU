# 01: Architecture

## The decision behind everything

ULTIU runs on a **composable, self-owned stack**, not Shopify. The owner wanted a true
"my own store." Shopify is rented (a forever monthly fee plus a cut of every sale) and
limits control. The trade-off: with a self-owned stack, the maintainer owns upkeep; there
is no platform to call at 2am. That trade was accepted knowingly because the project lead
is maintaining the build.

Critically, "self-owned" does NOT mean "build everything from scratch." It means a
**composable** stack: each responsibility is handled by a best-in-class service we control,
wired together. We do not hand-roll payments, tax, or fraud; those are solved problems and
getting them wrong is dangerous.

## The eight responsibilities a store must cover

Shopify quietly bundles these. We cover each explicitly:

| Responsibility | Handled by |
|---|---|
| Storefront + full design control | Next.js on Vercel |
| Products, inventory, carts, orders, admin | Medusa (self-hosted commerce engine) |
| Payments + PCI compliance + fraud | Stripe |
| Sales tax / VAT calculation | Stripe Tax |
| Product images (fast, optimized) | Cloudinary (or S3) |
| Editable marketing content | Sanity (optional) or Medusa content |
| Shipping labels + rates | Shippo (or EasyPost) |
| Transactional + marketing email | Resend (start), Klaviyo (growth) |

## The shape of the system

```
                        Customer's browser
                               |
                               v
        +------------------------------------------------+
        |   Next.js storefront  (Vercel)                  |
        |   - all pages, the design system, the           |
        |     paddle customizer canvas                    |
        +------------------------------------------------+
                               |  Medusa Store API (HTTP)
                               v
        +------------------------------------------------+
        |   Medusa backend  (Railway/Render)               |
        |   - products, variants, inventory                |
        |   - carts, orders, admin dashboard                |
        |   - custom paddle order metadata + proof          |
        +------------------------------------------------+
             |              |               |
             v              v               v
     PostgreSQL(Neon)  Redis(Upstash)   Stripe / Stripe Tax
                                         Shippo, Resend, Cloudinary
```

Two applications:
- **The storefront** (Next.js) is the showroom. It is what customers see. Lives on Vercel.
- **The backend** (Medusa) is the warehouse, cash register, and admin office. Lives on
  Railway or Render.

They talk over Medusa's Store API.

## Why Medusa can't live on Vercel (important)

Vercel runs *serverless* functions: short-lived, spin-up-per-request. Medusa is a
*long-running server* with background jobs, a persistent DB connection, and an admin app.
It needs a host that runs a continuous process: **Railway** (recommended, simplest) or
**Render**. This split, frontend on Vercel and backend on Railway, is the part people get
wrong. Keep them separate. They communicate over the API.

## Data flow: a normal purchase

1. Storefront fetches products from Medusa's Store API, renders the grid/PDP.
2. Customer adds to cart; cart lives in Medusa.
3. Checkout: Medusa creates a payment session with Stripe; Stripe Tax computes tax by
   destination; Stripe handles the card + fraud checks.
4. On success, Medusa creates an Order. Confirmation email via Resend.
5. Order appears in the Medusa admin dashboard for the owner to fulfill; label via Shippo.

## Data flow: a custom paddle purchase (the special case)

Same as above, plus the line item carries **custom metadata**: every spec + color selection,
any uploaded graphic (stored in Cloudinary, linked), the custom text, and an auto-generated
**PNG proof** of the final design. If the order includes an uploaded graphic, it is held for
the maintainer's **one-click approval** before production. Full spec in `06-customizer-spec.md`.

## Hosting & cost posture (starting point)

- Vercel: free/hobby to start, ~$20/mo Pro when needed
- Railway: ~$5-20/mo for the Medusa service + Postgres/Redis add-ons, or use Neon/Upstash
  free tiers and point Medusa at them
- Neon (Postgres): free tier to start
- Upstash (Redis): free tier to start
- Stripe: no monthly fee; ~2.9% + 30c per sale (unavoidable card processing, same as
  anyone including Shopify; the difference is no platform rent on top)
- Cloudinary / Resend / Shippo: free tiers cover launch volume

Net: near-zero fixed monthly cost at launch, scaling with actual sales. This is the payoff
of the composable choice.

## Non-negotiable principles for the build

- **Never store card data.** Stripe handles all of it. We never see a card number.
- **Frontend and backend stay decoupled.** The storefront only talks to Medusa's API.
- **Config over hardcoding.** Customizer options, currencies, and shipping regions live in
  editable config, not scattered through components.
- **Every phase ships something that works.** See `04-build-phases.md`.
