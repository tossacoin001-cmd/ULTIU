# 03: Design System

The identity is **green**, chosen by the owner from the hero reference he supplied. This
doc is binding: build the Tailwind config from these tokens before building any page
(Phase 2). Get the language right first; every page inherits it.

> Note for the maintainer: these greens and the Ember accent are a strong, defensible
> starting system derived from the owner's reference + the logo. The owner will review the
> built result and may adjust. Because everything derives from the tokens below, changing a
> value updates the whole site, so keep colors as tokens, never hardcoded.

---

## The core rule that protects the whole site

**Green = brand atmosphere and interaction. Neutral = merchandise.**

- Green owns: the hero, full-bleed brand banners, the footer, primary buttons, links,
  hover/active states, the customizer chrome.
- Neutral (near-black / off-white) owns: product grids and product detail pages, so
  photography never fights the background.

A navy paddle, a colored soccer ball, and a jersey are all different colors. Only a neutral
merchandise surface flatters all three. Follow this rule and the site looks intentional.

---

## Color tokens

### Brand gradient: "Court"
The signature. A diagonal teal-to-emerald sweep (135deg), taken from the reference.
- `--court-start: #1B6B70`  (deep teal)
- `--court-end:   #2FA84F`  (emerald)
- Usage: hero background, full-bleed brand sections, footer.

### Surfaces
- `--ink:   #0D0F0E`  (near-black, faint green undertone; product grids, PDPs, dark sections)
- `--paper: #F7F9F8`  (off-white, same undertone; alternate light sections)

### Accents
- `--signal: #2FA84F`  (emerald; buttons, links, active states)
- `--deep:   #14532D`  (forest green; button fills sitting ON the Court gradient, so they
  read as buttons not labels; this is the reference's CTA trick)
- `--ember:  #F97316`  (warm orange; the single micro-accent: cart-count badge, "in stock"
  dot, sale tag. Green's complement. Use on less than 1-2% of any screen. This is the
  detail that makes people ask who designed the site. Do not overuse.)

### Neutrals / support
- `--silver: #C8CDD4`  (borders, dividers, disabled states)
- `--graphite: #3A3A3A` (the logo's actual stroke color; secondary text on paper)
- White `#FFFFFF`: headlines and body on green/ink surfaces.

### Tailwind mapping (put in `tailwind.config` theme.extend.colors)
```js
colors: {
  court: { start: '#1B6B70', end: '#2FA84F' },
  ink: '#0D0F0E',
  paper: '#F7F9F8',
  signal: '#2FA84F',
  deep: '#14532D',
  ember: '#F97316',
  silver: '#C8CDD4',
  graphite: '#3A3A3A',
}
```
Court gradient utility:
```css
.bg-court { background-image: linear-gradient(135deg, #1B6B70 0%, #2FA84F 100%); }
```

---

## Typography

Sporty-premium means a confident, slightly condensed sans for headlines; a clean neutral
sans for body. Recommended (all free, Google-hostable via `next/font`):

- **Headlines:** a tight, characterful sans, **Clash Display**, **Space Grotesk**, or
  **Archivo** (Archivo has a good condensed axis). Big, tight leading, like the reference's
  three-line hero.
- **Body/UI:** **Inter** or **Geist**. Neutral, legible, global-language friendly.

Scale (fluid where possible):
- Hero headline: clamp ~3rem to 5.5rem, leading-[0.95], tracking tight
- Section headings: ~2rem to 3rem
- Body: 1rem to 1.125rem, leading-relaxed
- UI/labels: 0.875rem, medium weight

Load via `next/font/google` (or local for Clash Display) so there's no layout shift.

---

## The logo

An interlocked monoline mark. It is restrained, so the system around it must be restrained.
Rules:
- On green (Court) and ink surfaces: render the logo **white**.
- On paper: render it **graphite** (`#3A3A3A`) or ink.
- Give it generous clear space. Never crowd it. Never place it on a busy photo without a
  scrim behind it.
- Optional signature moment: a subtle one-time draw-on animation (the continuous line
  "drawing" itself) on first load of the homepage, via Framer Motion / SVG path animation.
  Once, tastefully, not on every navigation.
- Store the logo as an inline SVG component so it inherits `currentColor`.

---

## The hero (translated from the owner's reference)

Keep the reference's composition; apply ULTIU.

Layout:
- Full-bleed **Court** gradient background.
- Minimal top nav: logo left; Home, About, Shop centered or right; cart icon far right.
- Vertical social icons pinned to the left edge (LinkedIn, X, Instagram, Facebook).
- Left column: three-line headline, huge, white, `leading-[0.95]`, tight tracking.
  Register: "Unlock The U Within" energy. One muted-white supporting sentence beneath.
  One solid CTA button filled `--deep`, label "Shop Now" (or "Design Your Paddle").
- Right: the **pickleball paddle**, floated, angled ~15-20deg, with thin low-opacity white
  **orbital rings** behind it.

Motion:
- Orbital rings rotate slowly (very slow, ~40-60s per rotation).
- Paddle drifts a few pixels toward the cursor (subtle parallax).
- Content fades/rises in on load (Framer Motion stagger).

Art-direction requirement (critical): the paddle image MUST be a clean cut-out (transparent
background) with a soft drop shadow, sitting over a subtle dark radial vignette so its navy
reads correctly against the green. A photo-against-a-wall will look broken here. See the
photography note in `07-maintenance.md` and the pre-launch blockers in the README.

---

## Motion principles (site-wide)

- Page transitions: quick, smooth fades/slides (~200-300ms). Never slow.
- Hover states: tactile, a slight lift, a signal-green underline grow, or an ember spark
  on interactive elements.
- Respect `prefers-reduced-motion`: disable non-essential motion when the user asks.
- Motion is seasoning. If a motion doesn't add clarity or delight, cut it.

---

## Section rhythm

Alternate `--ink` and `--paper` sections down the page. That contrast alone creates drama
without needing more color. Reserve full **Court** gradient for 1-2 brand moments per page
(hero + one banner or the footer), so it stays special.

---

## Accessibility

- Body text must hit WCAG AA contrast. White on Court passes; check small graphite-on-paper.
- Never signal state by color alone (pair the ember "in stock" dot with a text label).
- All interactive elements keyboard-focusable with a visible focus ring (use `--signal`).
- Alt text on every product image.
