# True East — Developer Handoff

## Overview
This package contains three fully designed, interactive HTML pages for the **True East** brand — a mission-driven lifestyle and merchandise brand. The files are **production-quality HTML/CSS/React** pages, not wireframes. They can be hosted directly as static files, or used as pixel-perfect references to implement in any framework.

## About These Files
The HTML files in this bundle are **ready to deploy as-is** for static hosting (Netlify, Vercel, GitHub Pages, AWS S3 + CloudFront, etc.). They use:
- **React 18** via CDN (no build step needed)
- **Babel Standalone** for JSX transpilation in-browser
- **Barlow** from Google Fonts
- **Unsplash** for placeholder photography (replace with real product shots)

To host: drop the HTML files on any static host. They are self-contained — no build tools, no node_modules, no dependencies to install.

If implementing in a framework (Next.js, Remix, etc.), use these as pixel-perfect design references and port the component logic across.

---

## Pages

### 1. `True East Shop.html`
Full e-commerce storefront.

**Sections:**
- Sticky nav (transparent → white on scroll, cart badge)
- Full-bleed hero (100vh, mountain photography, editorial headline)
- Mission strip (brand mark + impact statement)
- Product grid (8 products, category filter tabs)
- Editorial break (full-bleed quote)
- Sub-brands side-by-side (Her Light + MAVerick)
- Our Story section (dark bg, text + image)
- Footer (4-column links)

**Interactions:**
- Nav scroll transition
- Product card hover (zoom image, reveal quick-view bar)
- Product drawer (click card → slides in from right, size + colour picker, add to cart)
- Cart drawer (slides in from right, running total, remove items)
- Category filter (client-side)

### 2. `True East Our Story.html`
Full editorial brand story page.

**Sections:**
- Full-bleed hero
- Pull quote (dark bg, centred)
- Born from Conviction (text + image, alternating layout)
- Full-bleed landscape break
- The Mission (dark bg, text + image)
- Stats strip (Golden Hour bg, 4 columns)
- Every Line Has a Purpose (text + image)
- Sub-brands (Her Light + MAVerick, full-height, overlaid text)
- Newsletter signup (with confirmation state)
- Footer

### 3. `True East Brand Guidelines.html`
Full brand guidelines document with fixed sidebar nav.

**Sections:** Logo, Clearspace, Don'ts, Colour, Typography, Voice, Applications, Sub-Brands

---

## Design Tokens

```css
/* Colours */
--dark:    #1C1C1A   /* Deep Ground — primary dark */
--golden:  #C99A28   /* Golden Hour — arc / accent */
--ember:   #C4602A   /* Secondary accent */
--cream:   #F5F4F1   /* Warm off-white */
--white:   #FFFFFF
--canvas:  #EDECEA   /* Page background */
--growth:  #4A7A5C   /* New Growth (Her Light) */
--forest:  #1A2A1E   /* Deep Forest */
--sky:     #4A8BAD   /* Dawn Sky (Her Light accent) */
--dusk:    #7A5C8A   /* Dusk */

/* Typography */
font-family: 'Barlow', sans-serif;
/* Wordmark TRUE */  font-weight: 300; letter-spacing: 0.22em; text-transform: uppercase;
/* Wordmark EAST */  font-weight: 700; letter-spacing: 0.22em; text-transform: uppercase;
/* Display */        font-weight: 700; letter-spacing: 0.08–0.10em; text-transform: uppercase;
/* Label */          font-weight: 600; letter-spacing: 0.18–0.22em; text-transform: uppercase;
/* Body */           font-weight: 300; letter-spacing: 0.04em; line-height: 1.75;

/* Radius */
border-radius: 2px;   /* buttons, tags — near-square */
border-radius: 3px;   /* cards */

/* Shadows */
box-shadow: 0 2px 16px rgba(0,0,0,0.07);   /* card resting */
box-shadow: 0 8px 40px rgba(0,0,0,0.14);   /* card hovered */
box-shadow: -8px 0 48px rgba(0,0,0,0.18);  /* drawers */
```

## The Logo Mark — SVG

```svg
<!-- Two-colour, flat caps (butt) — the primary mark -->
<svg viewBox="0 0 72 52" fill="none">
  <!-- Ground line -->
  <line x1="4" y1="43" x2="68" y2="43"
        stroke="#1C1C1A" stroke-width="4.5" stroke-linecap="butt"/>
  <!-- Rising arc — Golden Hour -->
  <path d="M 18 37 A 18 18 0 0 1 54 37"
        stroke="#C99A28" stroke-width="4.0" fill="none" stroke-linecap="butt"/>
</svg>
```

**Rules:** Never round the stroke caps. Never add radiating rays. Never change the arc colour outside the brand palette. Minimum size: 24px wide digital, 12mm print.

## Combination Mark
Icon + thin divider (1px, 12% opacity) + wordmark on one line:
`TRUE` (Barlow 300, 0.22em tracking) + `EAST` (Barlow 700, 0.22em tracking)

## Photography
All images are Unsplash placeholders. Replace with:
- Hero: dramatic landscape, warm natural light, high contrast
- Products: clean studio or lifestyle shots on neutral backgrounds
- Her Light: lush landscape, soft greens, dawn light
- MAVerick: forest, mountain, purposeful human presence
- Story: expansive landscapes, horizon-heavy compositions

## Assets Included
```
assets/
  icon-horizon.svg          — Two-colour icon, dark on transparent
  icon-horizon-light.svg    — Light version for dark backgrounds
  icon-horizon-onecolour.svg — Single colour for embroidery/print
  logo-golden-light.png     — Combination mark, white bg (Arial substitute)
  logo-golden-dark.png      — Combination mark, dark bg (Arial substitute)
  icon-golden-light.png     — Icon only, tight crop
colors_and_type.css         — All CSS custom properties
```

> ⚠️ The PNG logo files use Arial as a font substitute (canvas renderer limitation). For final production logos, use the SVG assets with **Barlow** loaded (free at fonts.google.com/specimen/Barlow).

## Deployment (Static)
```bash
# Netlify / Vercel drop-folder — just drop these files:
True East Shop.html
True East Our Story.html
True East Brand Guidelines.html
assets/
colors_and_type.css

# No build step. No package.json. Works immediately.
```

## Deployment (Framework — e.g. Next.js)
1. Port each page's JSX components into `.tsx` files
2. Replace CDN React/Babel with your framework's bundler
3. Replace Google Fonts `<link>` with `next/font` or equivalent
4. Replace Unsplash URLs with your image CDN / `next/image`
5. Wire the cart state into your state management solution
6. Add real checkout via Stripe, Shopify, or equivalent

## Notes
- The cart is local React state — wire to Shopify/Commerce.js/etc. for persistence
- The product data is a hardcoded array — replace with your CMS or API
- Navigation links between pages use relative paths — update for your routing system
- No analytics, no cookies, no tracking — add as needed
