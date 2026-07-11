# 02: Stack & Installs

Exact packages, grouped by layer, with install order. Do not install everything at once;
install per phase (see `04-build-phases.md`). This file is the reference for *what* and
*why*; the phase doc controls *when*.

> Versions: pin to the latest stable at build time. Where a tool moves fast (Medusa, Next),
> check its current docs. Node 20+ required throughout.

---

## Layer 1: The commerce backend (Medusa)

Stood up first (Phase 1). Medusa v2 is the current major line; confirm latest at
`https://docs.medusajs.com`.

```bash
# scaffold the Medusa backend (creates its own folder + admin)
npx create-medusa-app@latest ultiu-backend
```

This provisions the Medusa server, the admin dashboard, and prompts for a Postgres
connection. Plugins added later:

```bash
cd ultiu-backend
# Stripe payments
npm install @medusajs/payment-stripe
# File storage for uploaded paddle graphics + generated proofs
npm install @medusajs/file-s3        # points at Cloudinary/S3-compatible storage
```

Backend infra services (accounts, not npm; see `05-env-and-accounts.md`):
- PostgreSQL: **Neon**
- Redis: **Upstash**

---

## Layer 2: The storefront (Next.js)

Stood up in Phase 3, styled in Phase 2's system.

```bash
# scaffold the storefront
npx create-next-app@latest ultiu-storefront --typescript --tailwind --eslint --app
cd ultiu-storefront
```

### Styling & UI
```bash
# Tailwind ships with create-next-app above. Add:
npm install clsx tailwind-merge          # clean conditional classes
npx shadcn@latest init                   # accessible base components we style to brand
# add components as needed, e.g.:
npx shadcn@latest add button dialog dropdown-menu sheet
```

### Motion
```bash
npm install framer-motion                # page transitions, hero drift, orbital rings
```

### Commerce client (talk to Medusa)
```bash
npm install @medusajs/js-sdk @medusajs/types
```

### Forms & validation
```bash
npm install react-hook-form zod @hookform/resolvers
```

### Icons
```bash
npm install lucide-react
```

---

## Layer 3: The customizer (Phase 5)

The paddle preview renders with layered canvas. Recommended:

```bash
npm install konva react-konva            # 2D canvas layers: shape, colors, graphic, text
# OR keep it dependency-light with layered inline SVG (no package); decide in Phase 5.
```

For generating the order **proof PNG** from the final design:
```bash
npm install html-to-image                # snapshot the preview node to PNG at checkout
```

For safe image uploads (client side of the upload -> Cloudinary flow):
```bash
# uploads go through the backend's file plugin; no extra client package strictly required.
```

---

## Layer 4: Payments, tax, email, shipping

- **Stripe** + **Stripe Tax**: enabled via the Medusa Stripe plugin (Layer 1) + Stripe
  dashboard config. Stripe Tax is toggled on in the Stripe dashboard, not a package.
- **Resend** (transactional email):
  ```bash
  # in the backend, for order confirmation notifications
  npm install resend
  ```
- **Shippo** (labels/rates): integrated via API from the backend when fulfillment is wired
  (Phase 7). Start with a Shippo account; add their SDK then:
  ```bash
  npm install shippo
  ```

---

## Layer 5: Analytics & quality (Phase 6-7)

```bash
# in the storefront
npm install @vercel/analytics
```
- GA4 and Meta Pixel are added via script tags / env IDs, not heavy packages.
- ESLint + Prettier: ESLint comes with create-next-app. Add Prettier:
  ```bash
  npm install -D prettier prettier-plugin-tailwindcss
  ```

---

## The two-repo (or monorepo) decision

Two clean options; pick one in Phase 0:

- **Two separate repos**: `ultiu-storefront` and `ultiu-backend`. Simplest mental model,
  deploy independently. **Recommended for a solo maintainer.**
- **Monorepo** (pnpm/turbo workspaces): everything in one place. Nicer for shared types,
  more setup overhead.

Recommendation: **two repos.** Less to reason about. This planning repo (`ultiu-store`)
stays as the docs/source-of-truth alongside them.

---

## Install order summary (do NOT front-load)

1. Phase 1: Medusa backend + Stripe plugin + Neon + Upstash
2. Phase 2: Next.js + Tailwind + shadcn + framer-motion (design system only)
3. Phase 3: Medusa JS SDK (wire storefront to backend)
4. Phase 4: Stripe config + Stripe Tax (checkout)
5. Phase 5: konva/react-konva (or SVG) + html-to-image (customizer)
6. Phase 6-7: analytics, Resend, Shippo, Prettier
