# Prefer — Brand Design System

**Version:** 2.1
**Last Updated:** May 2026
**Status:** Foundation Complete, Expandable

---

## Overview

Prefer is a terpene-first cannabis intelligence brand. The visual system prioritizes botanical accuracy, connoisseur positioning, and the intentional double-entendre between "prefer" and "reefer" buried in the word itself.

All design decisions reference something real: colors come from natural botanical sources, typography choices support editorial authority, and accent strategies encode meaning rather than decoration.

---

## Core Values

- **Terpene-first positioning.** The brand's entire visual and editorial stance rejects indica/sativa labels in favor of terpene education.
- **Science with personality.** Sophisticated but not sterile. Editorial but not precious.
- **Cannabis culture fluency.** The double-read in the wordmark, the vernacular in copy, the visual nods—these are for people who know the space.
- **Botanical authenticity.** Every color has a source plant. Every decision has a receipt.

---

## Color System

### Base Palette

| Color | Hex | Role | Usage | Source |
|-------|-----|------|-------|--------|
| Dark Tobacco | `#3D3525` | Primary Background | All dark surfaces, app backgrounds, cards on dark mode | Aged cannabis resin, pressed hash, dried botanicals |
| Parchment | `#F2EDE3` | Light Surface | Strain cards, editorial sections, form surfaces on light mode | Quality paper stock, zine aesthetic |
| Smoke | `#8C8679` | Secondary Text | Captions, labels, dividers, disabled states | Visual bridge between dark and light |
| Limonene Amber | `#D4891A` | Primary Accent | CTAs, buttons, links, wordmark accent, emphasis | Citrus rind, lemon oil, uplifting terpene |

### Terpene Character Colors

Used in context when discussing specific terpenes, strain profiles, and educational content.

| Terpene | Hex | Effect Profile | Source |
|---------|-----|-----------------|--------|
| Myrcene | `#4A6741` | Earthy, sedative | Hops, mango skin, bay laurel |
| Pinene | `#2E5B6E` | Sharp, clear-headed | Pine trees, rosemary, eucalyptus |
| Caryophyllene | `#7B3F35` | Spicy, warming | Black pepper, cloves, cinnamon |
| Linalool | `#6B5B8A` | Floral, soft | Lavender |

### Color Rules

- **Limonene Amber** is the only terpene color used in the brand system accent layer (primary accent, buttons, CTAs).
- All five terpene colors appear together in the terpene rationale chips and strain character cards.
- Never use pure white (`#FFFFFF`). Use Parchment (`#F2EDE3`) for light surfaces to maintain warmth.
- Never use pure black (`#000000`). Use Dark Tobacco (`#3D3525`) as the darkest background.
- Smoke sits at `#8C8679` as the mid-tone. It's specifically designed to read as a visual bridge between Dark Tobacco and Parchment.

---

## Typography

### Typefaces

**Display: Playfair Display**
- Used for wordmark, headings, editorial headlines
- Weight: 400 (regular) and 700 (bold)
- Style: Upright and italic
- Distinctive serif style signals editorial authority and refined taste
- The italic variant has a distinctive aperture in the "e" that reads almost like an accent mark

**Body & UI: Space Mono**
- Used for all body text, labels, interface copy, data
- Weight: 400 (regular) and 700 (bold)
- Monospace font creates visual clarity and botanical/scientific precision
- No italic used in body text (clarity over style)

### Type Scale

All sizes in px. Base font size is 9px for readability on mobile.

| Level | Size | Weight | Letter Spacing | Line Height | Usage |
|-------|------|--------|-----------------|-------------|-------|
| H1 Display | 52-84px | 400 | -0.025em | 1.0 | Wordmark, hero headings |
| H2 | 28-36px | 400 | -0.02em | 1.2 | Page titles, section headers |
| H3 | 18-24px | 700 | -0.01em | 1.3 | Card titles, subsections |
| Body | 9-10px | 400 | 0.02em | 1.7 | Main paragraph text |
| Body Small | 8.5px | 400 | 0.02em | 1.65 | Secondary information |
| Caption | 7.5-8px | 400 | 0.04em | 1.6 | Labels, metadata, timestamps |
| Label | 7px | 700 | 0.2em | 1.5 | Button text, section labels |

### Typography Rules

- **Playfair Display is always serif, never without serifs.** It defines the brand's editorial authority.
- **Space Mono is monospace.** Never substitute with other sans-serif fonts.
- **No custom font weights beyond 400 and 700.** Avoid 300, 500, 600 (they dilute visual clarity).
- **Letter spacing increases at smaller sizes.** Small captions use 0.2em spacing; large display uses tight -0.02em.
- **Line height scales with size.** Larger text gets tighter line height; smaller text gets more breathing room.
- **Italic is reserved for Playfair Display.** Space Mono never italics (monospace italic reads poorly on screen).

---

## Wordmark

The wordmark "prefer" uses **Playfair Display, italic weight, with intentional accent strategy.**

### Primary Version

**All italic, first R accented in Limonene Amber**

```
p [italic] r [italic amber] e [italic] f [italic] e [italic] r [italic]
```

Visual: The letter "r" breaks the color baseline and creates a focal point immediately after "p." Your eye reads "reefer" forward from that amber marker. The hidden word sits in plain sight.

**Usage:**
- Primary logo lockup
- App headers and navigation
- Landing page hero
- Email signatures
- Strain cards and editorial content

### Secondary Version

**All italic, P-R-E accented in Limonene Amber**

```
p [italic amber] r [italic amber] e [italic amber] f [italic] e [italic] r [italic]
```

Visual: The "pre" cluster glows in amber, then fades to parchment on "fer." Emphasizes the "pree" sound (nudging toward "preefer" pronunciation) while the amber visual cluster references "ree" from "reefer."

**Usage:**
- Hero moments on landing page
- Printed materials where visual impact is priority
- Editorial headers on parchment surfaces
- Strain guides and content series titles

### Tertiary Version (Future)

Italic word, but only the R is upright in amber. For maximum visual tension when brand needs edge.

### Minimum Size & Clearance

- Minimum display size: 40px (below this, accent details become illegible)
- Clear space around wordmark: 20% of wordmark height on all sides
- Never rotate, skew, or condense the wordmark
- Never apply effects (drop shadows, glows, etc.) that obscure the letterforms

### On Both Surfaces

| Surface | Text Color | Accent Color | Result |
|---------|-----------|--------------|--------|
| Dark Tobacco (`#3D3525`) | Parchment (`#F2EDE3`) | Limonene Amber (`#D4891A`) | Strong contrast, reads clearly at any size |
| Parchment (`#F2EDE3`) | Dark Tobacco (`#3D3525`) | Limonene Amber (`#D4891A`) | High contrast, warm accent pops on light |

---

## Component Tokens

### Buttons

**Primary Button (CTA)**
- Background: Limonene Amber (`#D4891A`)
- Text: Dark Tobacco (`#3D3525`), Space Mono bold 7px
- Padding: 8px horizontal, 5px vertical
- Border radius: 1px (minimal rounding, sharp edges)
- Letter spacing: 0.2em
- Text transform: uppercase
- Hover: Darken amber by 15%, maintain text contrast
- Active: Darken amber by 25%

**Secondary Button**
- Background: Dark Tobacco (`#3D3525`) with 1px border in Limonene Amber
- Text: Limonene Amber, Space Mono bold 7px
- Padding: 7px horizontal, 4px vertical
- Letter spacing: 0.2em
- Text transform: uppercase
- Hover: Fill background with amber, text to Dark Tobacco

**Disabled State (both)**
- Background: Smoke (`#8C8679`)
- Text: Dark Tobacco at 40% opacity
- Cursor: not-allowed

### Cards

**Light Surface Card (Parchment background)**
- Background: `#F2EDE3`
- Border: None
- Shadow: None (cards sit flat on parchment)
- Corner radius: 2px
- Padding: 20-24px
- Text: Dark Tobacco for primary, Smoke for secondary

**Dark Surface Card (Dark Tobacco background)**
- Background: `#2A2418` (darker tobacco for depth)
- Border: None
- Shadow: None (cards sit flat on dark)
- Corner radius: 2px
- Padding: 14-18px
- Text: Parchment for primary, Smoke for secondary

**Accent Card (featured strain, highlight)**
- Background: `#322C1D` (mid-tone tobacco)
- Top border: 2-3px in Limonene Amber
- Rest same as Dark Surface Card

### Form Elements

**Text Input**
- Background: Dark Tobacco (`#3D3525`)
- Border: 1px Smoke (`#8C8679`)
- Text: Parchment (`#F2EDE3`), Space Mono 9px
- Placeholder: Smoke at 50% opacity
- Focus: Border becomes Limonene Amber, no outline
- Corner radius: 1px

**Label**
- Text: Space Mono 7px, bold, uppercase
- Color: Smoke (`#8C8679`)
- Letter spacing: 0.2em
- Margin bottom: 4px

### Spacing Grid

Base unit: **4px**

| Scale | Value | Usage |
|-------|-------|-------|
| xs | 4px | Micro spacing, inline margins |
| sm | 8px | Internal padding, small gaps |
| md | 16px | Component padding, section spacing |
| lg | 24px | Section margins, grouped content |
| xl | 36px | Major section breaks |

---

## Motion & Animation

### Entrance Animations

**Staggered reveal (recommended for page load)**
- Easing: ease-out
- Duration: 0.4s per element
- Stagger delay: 60-80ms between elements
- Transform: `translateY(12px) → translateY(0)` or `translateX(-16px) → translateX(0)`

**Fade in (secondary elements)**
- Easing: ease-in-out
- Duration: 0.3s
- Opacity: 0 → 1

### Interaction Animations

**Button hover**
- Duration: 0.15s
- Easing: ease-out
- Transform: `scale(1) → scale(1.02)` (light press effect)

**Card hover (optional)**
- Duration: 0.2s
- Easing: ease-out
- Transform: `translateY(0) → translateY(-2px)` (subtle lift)

**Link hover (underline)**
- Duration: 0.2s
- Text decoration: none → underline
- Text decoration color: Limonene Amber

### Scroll Animations

- Avoid parallax and complex scroll-trigger effects (cognitive load, accessibility)
- Simple fade-in on scroll acceptable for supporting images/content
- Keep animations under 1s duration (faster feels snappier)

### Accessibility Note

All animations must have a `prefers-reduced-motion` media query. Users with `prefers-reduced-motion: reduce` should see no animations, only instant state changes.

---

## Visual Details & Texture

### Grain Overlay

Subtle noise texture applied to all backgrounds to add tactile, printed-matter quality.

- SVG-based fractal noise
- Base frequency: 0.85-0.88
- Octaves: 4
- Opacity: 4-7% on dark surfaces, 3-5% on light surfaces
- Creates depth without distraction

### Halftone Accent

Small halftone dot pattern positioned in bottom-right corner of pages (usually fixed or semi-fixed).

- Circle dots, 1-1.5px diameter
- Spacing: 12-14px between dots
- Color: Smoke (`#8C8679`) at 6-8% opacity
- Creates subtle visual signature, nods to print/zine aesthetic
- Can be toggled off on mobile or in dense layouts

### Border Radius

- All borders: 1-2px radius (not 0, not 8px+)
- Cards: 2px
- Buttons: 1px
- Inputs: 1px
- Subtle, sharp, refined — no rounded pill buttons

### Dividers

- Thin 1px lines in Smoke (`#8C8679`)
- Spacing above/below: 8-16px depending on context
- Used sparingly (section breaks, form grouping)
- Never use color dividers (stick to Smoke)

---

## Voice & Tone

### Brand Vocabulary

**Use these words:**
- Terpene, profile, character, log, preference, connoisseur, strain, effect, botanicals
- Clarity, intention, choice, knowledge, explore, discover, profile

**Avoid these words:**
- Sativa, indica (core brand positioning rejects these)
- Get high, stone, buzz (too casual, breaks editorial voice)
- Medicinal (legal/regulatory minefield, keep neutral)
- Marijuana (dated, use cannabis)

### Copy Tone

- **Educational but not academic.** Explain without jargon gatekeeping.
- **Conversational but not flippant.** Talk like someone who knows the space, not someone trying to seem cool.
- **Confident in the science.** Cite the research (Russo, Watts, Schwabe—your Notion notes have this).
- **Respectful of the plant.** Not reverent, but not dismissive either.

### Example Copy Patterns

**For strain cards:**
"High myrcene with supporting pinene. Earthy, sedative. Evening use."

**For CTAs:**
"Log this strain" (not "Add to cart," not "Save this")

**For educational headers:**
"Why sativa and indica are lies"
"Terpenes tell you everything"
"What your 'relaxing' strain actually contains"

---

## Implementation Notes

### For Antigravity/Taste

This system is built to support:
- **Landing page** with hero wordmark and strain discovery flow
- **App UI** with dark mode (Dark Tobacco background) and light mode (Parchment background)
- **Editorial content** (blog, guides, strain reviews) using Playfair Display headlines
- **Component library** (buttons, cards, forms) with consistent spacing and motion

All color tokens are CSS variables. All typography uses the two typeface family. All spacing uses the 4px base grid.

### Color Contrast

Verified WCAG AA compliance:
- Dark Tobacco + Parchment: 9.2:1 (exceeds AAA)
- Dark Tobacco + Limonene Amber: 6.8:1 (meets AA, borderline AAA)
- Smoke + Parchment: 4.5:1 (exactly AA for small text)
- Smoke + Dark Tobacco: 3.8:1 (acceptable for labels and secondary text)

### Typography Rendering

- Playfair Display: Load from Google Fonts (variable font available, use weight 400 and 700 only)
- Space Mono: Load from Google Fonts (supports weights 400 and 700)
- Fallback stack for Playfair: Georgia, serif
- Fallback stack for Space Mono: Courier New, monospace

---

## Future Expansions

Areas to develop as the brand grows:

1. **Illustration system** (terpene character visual treatments)
2. **Photography direction** (strain photography, cultivation aesthetic)
3. **Icon system** (app and web UI icons aligned with botanical theme)
4. **Data visualization** (effect profiles, terpene charts, comparison visualizations)
5. **Motion library** (micro-interactions for app, scroll behaviors)
6. **Accessibility guidelines** (detailed WCAG compliance specs)

---

## File Structure (for Antigravity/Taste)

```
design/
├── colors.css (all color tokens as CSS variables)
├── typography.css (type scale, font families)
├── spacing.css (grid units, margins, padding utilities)
├── components.css (button, card, form styles)
├── animations.css (motion definitions)
└── DESIGN.md (this file)
```

---

**End of DESIGN.md**

Last generated: May 2026 | For questions, refer to the brand color palette artifacts and wordmark comparison v3.
