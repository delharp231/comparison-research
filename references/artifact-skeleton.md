# Artifact skeleton

The structure is fixed. The look is not. Read this for the skeleton, then read the `frontend-design` skill for the visual direction — palette, typefaces, and signature are designed fresh from the subject's own world every single time.

If two briefs in a row look the same, the skeleton leaked into the design.

## Contents

- [What is locked](#what-is-locked)
- [What is fresh](#what-is-fresh)
- [Mobile-first CSS architecture](#mobile-first-css-architecture)
- [Section blueprints](#section-blueprints)
- [The signature visual](#the-signature-visual)
- [Quality floor](#quality-floor)

## What is locked

- Section order (see the brief structure table in SKILL.md)
- Mobile-first breakpoint architecture — phone is the base, wide screens are the upgrade
- Sticky jump nav once the brief exceeds three sections
- Head-to-head as a stacked grid, never an HTML table
- Recommendation cards lead with price
- Tap targets at 38px minimum
- Sources-and-date footer
- Ends on questions for the second reader

## What is fresh

- Palette — four to six named hex values drawn from the subject's world
- Typefaces — a display face, a body face, and a mono or utility face for data
- The signature visual
- Copy voice within the fixed section jobs

Avoid the AI-design defaults: cream background with high-contrast serif and terracotta accent; near-black with one acid accent; broadsheet hairlines with zero border-radius. If the palette could belong to any brief, it belongs to none.

## Mobile-first CSS architecture

Write phone styles as the base. Add complexity upward, never strip it downward.

```css
/* base = phone. single column, comfortable type, generous tap targets */
:root{ --gut:18px; }
.wrap{ padding:0 var(--gut) 80px; }
.cards{ display:grid; gap:9px; }        /* one column */
.h2h-row{ grid-template-columns:1fr; }  /* label stacks above values */

/* upgrade for wider screens */
@media (min-width:700px){
  :root{ --gut:40px; }
  .wrap{ max-width:820px; margin:0 auto; }
  .cards{ grid-template-columns:1fr 1fr; }
  .h2h-row{ grid-template-columns:150px 1fr; }
}
```

Rules that follow from this:

- No horizontal scroll except the jump nav, which scrolls on purpose
- Comparison data stacks into label-above-values on phone. A four-column table forces pinch-zoom and the reader gives up
- Body text 17px base. Do not go smaller to fit more in
- `viewport-fit=cover` in the meta tag
- Test the narrowest realistic width before shipping

## Section blueprints

**Masthead** — eyebrow stamp row (doc type, domain, date), headline, one-sentence standfirst, then the user's stated constraints as a small definition grid. Quote the constraints; don't reinterpret them.

**Jump nav** — sticky, horizontally scrolling chips. Only when the brief has four or more sections. `scroll-margin-top` on sections so anchors don't land under the nav.

**The picks** — one card per recommendation, two to five. Tier label as eyebrow, name, model or identifier in mono, price large in mono, one sentence of why. Each tier gets its own accent colour so the reader can track it through the document.

**Head to head** — one row per dimension that genuinely differs. Skip dimensions where the options tie. Colour-code each column to match its pick card. Follow with a callout naming exactly what the price gap buys and what it doesn't.

**The case against** — full prose section. Make the argument at full strength, in good faith, for the option you didn't pick.

**The disqualifier** — prose explaining the constraint, then the signature visual, then what the reader should physically go check.

**Why now** — price history or timing as a horizontal track with positioned markers. Alternate labels above and below the line so they don't collide on a phone.

**Questions** — numbered, two to four, each answerable in a sentence. Numbering is justified here because the reader replies by number.

**Footer** — mono, small. Sources named, check date stated, explicit line that prices move and should be re-verified. If sources disagreed, say that the disagreement was preserved rather than resolved.

## The signature visual

Inline SVG with a `viewBox`, `width:100%`, `height:auto`, and a real `aria-label` describing what it shows. No canvas, no image files, no chart libraries.

Optional: one orchestrated reveal — dimension lines drawing in on scroll via `stroke-dasharray` and an IntersectionObserver. One moment, not scattered effects. Gate it behind `prefers-reduced-motion`.

## Quality floor

Build to this without announcing it:

- Responsive to 320px
- Visible keyboard focus (`:focus-visible`)
- `prefers-reduced-motion` respected — disables reveals, draw animations, and smooth scroll
- Real `aria-label` on every SVG
- Semantic landmarks: `header`, `nav`, `section`, `footer`
- Graceful fallback when IntersectionObserver is missing — reveal everything immediately
- No browser storage APIs
- Web fonts have local fallbacks in the stack

## Delivery

Write the file to the outputs directory and present it. Tell the user the share button in the artifact's top-right generates a public link — that's how the second reader gets it.
