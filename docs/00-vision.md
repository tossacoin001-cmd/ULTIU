# 00: Vision & Positioning

## The one-sentence brief

ULTIU is a global sport-gear store, based in Richmond, Texas, where customers buy gear
and design their own pickleball paddle, in an experience that feels premium, fast, and
sporty enough to justify sitting beside the brands the owner admires (Nike, Adidas).

## What we are actually building

Not a Nike clone. Nike has 10,000 SKUs and a 200-person engineering team. We are building
the *feeling* of a premium sports brand with a tight, honest catalog:

- Soccer Ball: multiple sizes
- Pickleball Paddle: customizable
- Rookas FC Jersey

Three products. This is a feature, not a limitation. A small, confident, beautifully
presented catalog reads as *premium*. A sprawling, half-built one reads as cheap. Do not
add filtering, search, or mega-menus the catalog doesn't need. Restraint is the strategy.

## The brand thread

The assets tell a consistent story. The logo is an interlocked monoline mark: two strokes
weaving through each other, continuous, never breaking. Elegant, calligraphic, restrained.
The paddle sample carries a Pegasus and the line "Unlock the U Within."

The through-line is elevation: gear that unlocks a better version of the athlete. This
should inform copy, the hero, and the customizer framing ("design the paddle that's yours").

## The three things that make this a premium store (not a template)

### 1. Customization is a hero, not a buried feature
The customizer, designing your own paddle and watching it change in real time, is the
signature experience. It is what justifies premium pricing and makes the site memorable.
It gets a prominent place in the navigation and on the homepage. See `06-customizer-spec.md`.

### 2. Green as atmosphere, neutral for merchandise
The owner chose a green identity (a teal-to-emerald gradient, from the reference he supplied).
The discipline that makes it look expensive: **green owns the brand moments** (hero, banners,
footer, buttons, hover states) while **neutral surfaces own the merchandise** (product grids
and product pages sit on near-black or off-white so photography never fights the background).
This single rule protects the whole site. Full detail in `03-design-system.md`.

### 3. Motion = sportiness
Sporty means kinetic, not cluttered. Smooth page transitions, a hero product that drifts
subtly on cursor movement, orbital rings that rotate slowly, tactile hover states. Restrained,
purposeful motion. Never gratuitous.

## Layout language (from the owner's reference)

The owner supplied a hero reference (a green gradient landing page with a floating product,
orbital rings, left-aligned three-line headline, single CTA, vertical social icons). We keep
its **structure** and apply ULTIU's identity and products to it. The reference's composition
is genuinely strong; its specific brand ("VOLTIX") is irrelevant. See `03-design-system.md`
for the hero spec.

## Who maintains this

One person (the project lead) maintains and manages the build post-launch. This is why the
composable/self-owned architecture was chosen over Shopify: full control, no platform rent,
ability to update everything. It also means the maintenance runbook (`07-maintenance.md`)
matters: there is no platform support line to call.

## What "success" looks like

- A customer anywhere in the world can browse, customize a paddle, pay, and receive a
  confirmation, flawlessly, on mobile and desktop.
- The owner receives every order with enough detail (including a visual proof for custom
  paddles) to fulfill it.
- The site feels, to a stranger, like it cost $50-100k to build.
- The maintainer can add a product, fulfill an order, and issue a refund without fear.
