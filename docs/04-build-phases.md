# 04: Build Phases

The build is sequenced so **every phase ends in something that works**. Do not skip ahead.
Ugly-but-working beats pretty-but-broken. Each phase has an exit check; do not proceed
until it passes.

Legend: checkbox = task, exit check = the gate to the next phase.

---

## Phase 0: Foundations & accounts (no app code yet)

- [ ] Confirm brand name spelling: **ULTIU**. Buy the domain **ultiusport.com** (do this first).
- [ ] Create accounts: GitHub, Vercel, Railway (or Render), Stripe (test mode), Neon, Upstash,
  Cloudinary, Resend. (See `05-env-and-accounts.md`.)
- [ ] Decide repo layout: two repos (`ultiu-storefront`, `ultiu-backend`); recommended.
- [ ] Push this planning repo to GitHub.
- [ ] Owner-side (parallel, non-blocking for dev but blocking for launch): start Texas sales
  tax permit; confirm Rookas FC licensing; begin gathering/producing clean product photos;
  note global tax obligations.

**Exit check:** all accounts exist, domain purchased, planning repo on GitHub.

---

## Phase 1: The backend brain (Medusa)

- [ ] Scaffold `ultiu-backend` with `create-medusa-app`.
- [ ] Connect PostgreSQL (Neon) and Redis (Upstash) via env vars.
- [ ] Deploy the backend to Railway/Render; confirm the admin dashboard loads.
- [ ] Create an admin user.
- [ ] Add the 3 launch products with real data + variants:
  - Soccer Ball: variant axis: size (e.g. 3, 4, 5)
  - Pickleball Paddle: the customizable one (base product; customizer handled in Phase 5)
  - Rookas FC Jersey: variant axis: size (S-XXL)
- [ ] Set up currencies/regions for a **global** store (default USD; add key regions).

**Exit check:** the owner can log into the Medusa admin and see 3 products with variants.
The engine runs.

---

## Phase 2: The design system (before any pages)

- [ ] Scaffold `ultiu-storefront` (Next.js + TS + Tailwind + App Router).
- [ ] Put the color tokens from `03-design-system.md` into `tailwind.config`.
- [ ] Add the `.bg-court` gradient utility.
- [ ] Wire fonts via `next/font` (headline + body per `03`).
- [ ] Build the logo as an inline SVG component using `currentColor`.
- [ ] Init shadcn; add + brand the base components (button, dialog, sheet, dropdown).
- [ ] Add Framer Motion; define shared motion presets (fade-rise, page transition).
- [ ] Build the header (logo, nav, cart icon) and footer as reusable layout.

**Exit check:** a blank page renders the branded header/footer, correct fonts, correct
colors, and a styled button. The site *language* exists.

---

## Phase 3: The storefront skeleton

- [ ] Install Medusa JS SDK; create a typed client pointed at the backend API.
- [ ] Home route (placeholder hero for now; real hero in Phase 5).
- [ ] Shop / all-products grid pulling real products from Medusa.
- [ ] Product Detail Page (PDP): images, variant picker (size), price, add-to-cart.
- [ ] Cart (Medusa cart): add, update qty, remove, subtotal.
- [ ] Wire nav + cart badge to real cart state.

**Exit check:** a product goes grid -> PDP -> cart with correct price and variants. Plumbing
proven. (Styling can still be rough.)

---

## Phase 4: Checkout & payments (make-or-break)

- [ ] Add the Stripe plugin to Medusa; connect Stripe (test mode) keys.
- [ ] Enable **Stripe Tax** in the Stripe dashboard; confirm tax computes by destination.
- [ ] Build the checkout flow: contact -> shipping address -> shipping option -> payment.
- [ ] Support Apple Pay / Google Pay via Stripe where available.
- [ ] Test full purchase with Stripe test cards until an Order appears in Medusa admin.
- [ ] Test international destinations (global store): tax + address handling.

**Exit check:** a full test purchase (incl. an international address) completes and creates
an Order in the admin, with correct tax. **Nothing launches until this is bulletproof.**

---

## Phase 5: The hero experience & paddle customizer

- [ ] Build the real hero per `03-design-system.md` (Court gradient, floating paddle, orbital
  rings, three-line headline, CTA, vertical socials, motion).
- [ ] Build the customizer per `06-customizer-spec.md`:
  - Layered canvas preview (konva or SVG)
  - Visual options LIVE: face color, edge color, grip color, graphic (library + upload),
    custom text/name
  - Performance-spec options BUILT but dormant (feature-flagged off) until manufacturing
    is confirmed; see `06`
  - Tiered pricing (Base / Custom / Premium) with a live running total
  - Upload approval gate flagged on the resulting order
  - Generate a **PNG proof** of the final design and attach to the line item
  - Add-to-cart carries all selections as line-item metadata
- [ ] Homepage sections: featured products, brand statement, a Court-gradient banner.

**Exit check:** a customer can design a paddle, watch it update live, see the price change
by tier, add it to cart, and the cart line item carries the full spec + a proof image.

---

## Phase 6: Content, polish, trust

- [ ] About page (the Richmond, TX story; "Unlock the U Within").
- [ ] Policy pages: Shipping, Returns/Warranty, Terms, Privacy (required for trust + Stripe).
- [ ] Contact/support page.
- [ ] Mobile QA pass on every page (the customizer especially).
- [ ] Image optimization (`next/image` + Cloudinary), loading/skeleton states, empty states.
- [ ] SEO: metadata, titles, Open Graph share images, sitemap, robots.
- [ ] Accessibility pass (contrast, focus rings, alt text, reduced-motion).

**Exit check:** every page looks finished on mobile and desktop; policies live; Lighthouse
is healthy (performance/SEO/accessibility).

---

## Phase 7: Operations & launch

- [ ] Connect Shippo for labels + live shipping rates; confirm rates show at checkout globally.
- [ ] Wire Resend order-confirmation email (and custom-paddle proof in the owner's notification).
- [ ] Abandoned-cart email flow (Resend to start; Klaviyo later).
- [ ] Analytics live: Vercel Analytics + GA4 + Meta Pixel.
- [ ] Connect the domain `ultiusport.com` (Vercel).
- [ ] **Switch Stripe to live mode.** Re-test with a real card (small real purchase), refund it.
- [ ] Final pre-launch blocker review (README list); confirm all resolved by owner.

**Exit check:** a real purchase works end-to-end on the live domain, confirmation email
arrives, order + proof land in admin, refund works. **Go live.**

---

## Phase 8: Post-launch (the maintainer's world)

- [ ] Monitoring/uptime alerts on storefront + backend.
- [ ] DB backups (Neon) scheduled.
- [ ] Follow `07-maintenance.md` runbook: add a product, fulfill an order, issue a refund,
  approve a custom upload.
- [ ] Turn on dormant customizer options once the owner confirms real manufacturing.
- [ ] Review analytics; iterate.

**Exit check:** the maintainer can run all routine operations confidently and unaided.
