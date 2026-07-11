# ULTIU: Store Planning Repository

This repository is the **single source of truth** for building the ULTIU online store
(`ultiusport.com`). It contains no application code yet. It is the complete blueprint:
the vision, the architecture, the exact stack, the design system, the build sequence,
and the specs. It is written to be handed directly to **Claude Code**.

## What ULTIU is

A global online store for sport gear, based in Richmond, Texas. Customers browse gear,
customize a pickleball paddle, and check out. Launch catalog: a soccer ball (multiple
sizes), a pickleball paddle, and the Rookas FC jersey. The paddle is customizable.

The brand owns a logo (an interlocked monoline mark) and has chosen a **green** visual
identity. There is no prior brand color beyond that choice.

## How to use this repo with Claude Code

1. Push this repo to GitHub (commands at the bottom of this file).
2. Open the project in Claude Code.
3. Tell it: **"Read the entire `docs/` folder, then start Phase 0 from `docs/04-build-phases.md`."**
4. Work phase by phase. Each phase in `04-build-phases.md` ends in something that works.
   Do not skip ahead: the order is deliberate.

Claude Code should treat every file in `docs/` as binding context for the whole build.

## The documents, in reading order

| File | What it covers |
|------|----------------|
| `docs/00-vision.md` | The brand, positioning, and the differentiators that make this a premium store |
| `docs/01-architecture.md` | The composable architecture and why each layer exists |
| `docs/02-stack-and-installs.md` | Every package, every account, exact install order |
| `docs/03-design-system.md` | The green identity: colors, type, motion, the logo rules |
| `docs/04-build-phases.md` | The phase-by-phase build sequence with checklists |
| `docs/05-env-and-accounts.md` | Every account to create and every environment variable |
| `docs/06-customizer-spec.md` | The pickleball paddle customizer, in full |
| `docs/07-maintenance.md` | Post-launch runbook for the maintainer |

## The three decisions already made (do not re-litigate)

- **Commerce model:** composable / self-owned (NOT Shopify). Next.js storefront +
  Medusa backend + Stripe. The owner owns the store outright. See `01-architecture.md`.
- **Identity:** green. See `03-design-system.md`.
- **Customizer:** tiered pricing (Base / Custom / Premium). Visual options live at launch;
  performance-spec options built but dormant until manufacturing is confirmed.
  See `06-customizer-spec.md`.

## The pre-launch blockers (READ THIS)

These are non-technical and only the owner can resolve them. They are listed again in
`07-maintenance.md`. The store must NOT take real money until these are settled:

1. **Manufacturing/supply chain for the paddle.** Who physically makes a customized
   paddle, and which options can they actually produce? The customizer is built so that
   only safe-to-promise visual options are live at launch. But before real sales, the
   owner must confirm what can be made. Selling an option that can't be fulfilled means
   refunds and chargebacks.
2. **Rookas FC jersey licensing.** If Rookas FC is a real club, confirm the owner has
   the right to sell branded merchandise.
3. **Product photography.** Clean cut-out product images are mandatory for the dark/green
   hero and the customizer to look premium. This is the top *visual* risk.
4. **Global tax registration.** Selling worldwide creates VAT/GST obligations in some
   regions. Stripe Tax calculates, but registration thresholds are the owner's duty.
5. **Business/legal:** Texas sales tax permit, business entity, terms/privacy/returns
   policies (also required by Stripe).

## Pushing this repo to GitHub

```bash
cd ultiu-store
git init
git add .
git commit -m "ULTIU store planning blueprint"
git branch -M main
# create an empty repo named ultiu-store on github.com first, then:
git remote add origin https://github.com/YOUR_USERNAME/ultiu-store.git
git push -u origin main
```

After pushing, open in Claude Code and say: *"Read docs/ and begin Phase 0."*
