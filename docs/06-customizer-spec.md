# 06: Pickleball Paddle Customizer Spec

The signature feature. Grounded in the owner's reference (Third Shot Drop's "Build Your
Custom Paddle" configurator). Only the **pickleball paddle** is customizable at launch; the
system is built so more products can become customizable later without a rewrite.

---

## The single most important design principle

There are **two kinds of options**, handled by different machinery. Never conflate them.

**A. Spec options**: change the *physical paddle*, not primarily the picture:
shape, core material, surface material, handle shape, weight, grip circumference, grip style.
These are selections that affect price and manufacturing. In Medusa they are modeled as
selections/metadata (and where they change price, tied to the pricing tier).

**B. Visual options**: change *what you SEE* on the paddle:
edge color, face color, grip color, graphic (library or upload), custom text/name.
These drive the **live preview canvas**.

The live canvas is the hard, impressive, valuable part. Build it well.

---

## Launch scope (decided)

The owner has not confirmed a manufacturing/supply chain yet. To keep the store **honest on
day one**, options are split:

**LIVE at launch (safe to promise on essentially any blank paddle: visual layer):**
- Edge color (swatch)
- Face base color (swatch)
- Grip color (swatch)
- Graphic: choose from an ULTIU starter library (Pegasus + a few marks) OR upload your own
- Custom text / name / number (with a color choice)

**BUILT but DORMANT (feature-flagged OFF until the owner confirms he can produce them):**
- Shape (e.g. two silhouettes)
- Core material (Polymer / Aluminum / Nomex)
- Surface material (Carbon Fiber / Graphite / Fiberglass)
- Weight ranges
- Handle shape (octagonal / rounded square / oval)
- Grip circumference (4"-5")
- Grip style (ridged / smooth / stitched)

Implement all of these behind a single config object (see "Options config" below). Dormant
options are present in code but hidden by a flag. When the owner confirms real
manufacturing, flip flags on; no rebuild. **This is the answer to the manufacturing
question: the store never promises what can't be made, and grows into its supply chain.**

> Note (pre-launch blocker, README #1): before ANY real sale, the owner must confirm which
> options are physically producible. Do not enable dormant options on assumption.

---

## Tiered pricing (decided, modeled on Third Shot Drop)

Do NOT price every option a la carte. Bundle into tiers. The tier is derived automatically
from what the customer selects, and a running total is always visible.

- **Base**: a single color choice (edge/face/grip from swatches), no custom graphic/text.
  `base paddle price`
- **Custom**: custom colors + custom text/name + a graphic from the ULTIU library.
  `+ custom fee`
- **Premium**: upload-your-own graphic and/or a different design per side.
  `+ premium fee`

Exact fee amounts are set by the owner; put them in config as placeholders
(`BASE`, `CUSTOM_FEE`, `PREMIUM_FEE`) so they're one-line edits. Show the tier name + total
live as the customer designs.

---

## The live preview (technical approach)

A paddle is a flat 2D object; **no 3D needed.** Render with **layered canvas**
(konva/react-konva) or layered inline SVG. Layers, bottom to top:

1. **Shape/silhouette**: the paddle outline (swaps if shape option is enabled).
2. **Face base color**: filled to the chosen swatch.
3. **Edge**: stroked to the chosen edge swatch.
4. **Grip**: the handle wrap, colored to the grip swatch.
5. **Graphic**: the chosen/uploaded image, positioned + scaled on the face.
6. **Text**: the custom name/number, chosen font + color, positioned on the face.

Each selection updates exactly one layer: instant, sharp at any zoom, mobile-friendly.

**Side toggle (Premium):** allow front/back designs. Store two layer-sets (side A / side B).

Layout:
- Desktop: preview pinned beside the step controls (sticky).
- Mobile: preview pinned above the controls (sticky top), controls scroll beneath.

---

## The flow (customer's path)

1. **Colors**: edge, face, grip swatches. Preview updates live.
2. **Graphic**: pick from ULTIU library, or upload. (Upload triggers validation + moderation
   gate, below.) Position/scale on the face.
3. **Text**: optional name/number + color.
4. (Dormant, when enabled) **Shape & performance**: shape, core, surface, weight.
5. (Dormant, when enabled) **Handle & grip**: handle shape, circumference, grip style.
6. **Review**: final preview, tier + total, add to cart.

Keep copy light and encouraging ("Have fun" energy from the reference). Inline tooltips
explain any spec option (better UX than the reference's external links).

---

## Uploads: validation + moderation gate (decided, included)

Customers can upload their own graphic (Premium). Because ULTIU is global and solo-maintained:

- **Client validation:** file type (PNG/JPG/SVG), max size, min resolution for print.
- **Storage:** upload via backend to Cloudinary; store the URL on the order line item.
- **Moderation gate:** any order containing an uploaded graphic is flagged
  `requires_approval = true`. It appears in the admin needing the maintainer's **one-click
  approval** before it moves to production/fulfillment. Protects against copyrighted or
  offensive uploads and the legal exposure they carry.

---

## What the ORDER must carry (critical, the most-forgotten piece)

When a custom paddle is bought, the order line item MUST carry everything needed to actually
build it. Store as line-item metadata + file references in Medusa:

1. **All spec selections**: shape, core, surface, weight, handle shape, grip circumference,
   grip style (whichever are enabled).
2. **All color hex values**: edge, face, grip, text.
3. **The graphic**: library id OR uploaded file URL (Cloudinary), per side.
4. **Custom text**: the exact string + color + position.
5. **A rendered PNG proof**: auto-generated from the final preview (via `html-to-image` or
   canvas export) and attached to the order, so the maintainer/manufacturer sees exactly
   what the customer saw.
6. **The pricing tier** applied.
7. **`requires_approval`** flag if an upload is present.

Without the proof + spec sheet, an order reads "1 x Custom Paddle" and is unfulfillable.
This is the difference between a demo and a real store.

---

## Options config (single source; make everything a one-line edit)

Represent all options in one config object the storefront reads. Sketch:

```ts
export const paddleCustomizer = {
  pricing: { base: 0, customFee: 0, premiumFee: 0 }, // owner sets real numbers
  live: {
    edgeColors: [ /* swatch hexes */ ],
    faceColors: [ /* swatch hexes */ ],
    gripColors: [ /* swatch hexes */ ],
    graphics: [ /* {id, label, url} for ULTIU library */ ],
    allowUpload: true,
    text: { enabled: true, maxChars: 16, colors: [ /* hexes */ ] },
  },
  dormant: {   // built, hidden until manufacturing confirmed: flip enabled:true
    shape:       { enabled: false, options: ['A','B'] },
    core:        { enabled: false, options: ['Polymer','Aluminum','Nomex'] },
    surface:     { enabled: false, options: ['Carbon Fiber','Graphite','Fiberglass'] },
    weight:      { enabled: false, options: [/* 5 ranges */] },
    handleShape: { enabled: false, options: ['Octagonal','Rounded Square','Oval'] },
    gripCirc:    { enabled: false, options: [/* 4"-5" */] },
    gripStyle:   { enabled: false, options: ['Ridged','Smooth','Stitched'] },
  },
  upload: { requireApproval: true, maxSizeMB: 10, types: ['png','jpg','svg'] },
}
```

Turning on a dormant option = set `enabled: true`. No rebuild.

---

## Accessibility & mobile

- Every swatch is keyboard-selectable with a visible focus ring and a text label (never
  color alone).
- Preview stays visible while choosing on mobile (sticky).
- Live-announce tier/price changes for screen readers (aria-live on the total).
