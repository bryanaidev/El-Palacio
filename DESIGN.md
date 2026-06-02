---
name: El Palacio Restaurante y Cafetería
description: Authentic multi-national Latin restaurant in Bound Brook, NJ — open at 5AM, serving the community daily.
colors:
  gold: "#c8973a"
  gold-light: "#e0b05a"
  espresso: "#160c05"
  espresso-mid: "#271308"
  cream: "#f5ede0"
  light: "#fdf6eb"
  ink: "#2a160a"
  ink-muted: "#6b5240"
  red: "#9b2d1f"
typography:
  display:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(3.2rem, 9vw, 6.5rem)"
    fontWeight: 900
    lineHeight: 1.0
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(1.9rem, 4vw, 2.8rem)"
    fontWeight: 700
    lineHeight: 1.15
  title:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "1.2rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "'Nunito Sans', system-ui, sans-serif"
    fontSize: "0.97rem"
    fontWeight: 400
    lineHeight: 1.8
  label:
    fontFamily: "'Nunito Sans', system-ui, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: "0.2em"
rounded:
  none: "0px"
  sm: "4px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "28px"
  xl: "48px"
  section: "6.5rem"
components:
  button-primary:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.none}"
    padding: "0.9rem 2rem"
  button-primary-hover:
    backgroundColor: "{colors.gold-light}"
    textColor: "{colors.espresso}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.cream}"
    rounded: "{rounded.none}"
    padding: "0.9rem 2rem"
  button-ghost-hover:
    backgroundColor: "transparent"
    textColor: "{colors.gold}"
  menu-card:
    backgroundColor: "#111520"
    textColor: "{colors.cream}"
    rounded: "{rounded.none}"
    padding: "1.75rem"
  menu-card-hover:
    backgroundColor: "#1e1a0a"
    textColor: "{colors.cream}"
---

# Design System: El Palacio Restaurante y Cafetería

## 1. Overview

**Creative North Star: "La Fonda de Siempre"**

El Palacio is not a brand — it is a place. The design system reflects a neighborhood restaurant that opens at 5 in the morning and closes well into the evening, every single day: deliberate, unhurried, and specific. The palette is built on deep espresso darks and earned gold, not decorative warmth. The typography pairs a weighted serif for display moments with an unfussy sans for everything operational. The overall feeling is: you've been here before, or you should have been.

This system explicitly rejects the visual language of fast-casual chains — no corporate white space, no clean brand-manual minimalism, no friendly-yet-generic type. Chipotle, Sweetgreen, and their kin trade specificity for scale. El Palacio trades nothing; it is exactly itself. It also rejects the polished fine-dining register: no overwrought descriptions, no precious plating photography, no white-tablecloth restraint. This is a restaurant where a pupusa costs $4.38 and is the best thing on the table.

Imagery is not optional on this site. A restaurant without food photography is a restaurant without an argument. Every section that represents food, community, or the space itself must have a real photograph or credible image. Colored placeholder rectangles are a build error, not a design choice.

**Key Characteristics:**
- Deep espresso and candlelight gold — not warm-neutral by accident, by identity
- Sharp edges throughout — no rounded corners on buttons or cards; confidence, not friendliness
- Bilingual by default — Spanish and English coexist as equals, not as translation pairs
- Specificity over aspiration — real menu items, real hours, real address, real ratings
- Imagery-led — food photography anchors every content section; the food is the argument

## 2. Colors: The Espresso & Oro Palette

A two-temperature palette: deep espresso darks that anchor the dark sections, and a warm gold that signals every interactive or highlight moment. The light sections use a warm near-white as the canvas for body text.

### Primary
- **Candlelight Gold** (`#c8973a`): The single interactive color. Used on all primary CTAs, active states, hover treatments, accent tags, and price displays. Every gold element earns attention because nothing else competes with it.
- **Faded Oro** (`#e0b05a`): The hover variant of Candlelight Gold. Never used at rest — only as a state change.

### Tertiary
- **Brick Red** (`#9b2d1f`): Reserved for "top item" tags and highest-priority badges only. Appears on fewer than 3% of page surface at any time. Its rarity makes it read as a signal, not decoration.

### Neutral
- **Deep Espresso** (`#160c05`): The primary dark background. Hero, menu section, footer. The darkest surface.
- **Espresso Mid** (`#271308`): Slightly lighter dark. Stats bar, info section, secondary dark surfaces. Creates tonal layering without shadows.
- **Parchment Cream** (`#f5ede0`): Primary text on dark backgrounds. Also used as a base for muted text when at reduced opacity.
- **Warm Light** (`#fdf6eb`): Background for the About and Order sections. The lightest surface.
- **Deep Ink** (`#2a160a`): Body text on light backgrounds. Warm dark brown — never use pure black.
- **Bark** (`#6b5240`): Secondary body text on light backgrounds. Use for supporting copy, not headings.

### Named Rules
**The One Gold Rule.** Gold appears in exactly one role: interactive + highlighted. It is never used as a background fill on large surfaces, never as a heading color on light backgrounds, and never as decoration. Its value comes from its rarity; spend it deliberately.

**The Warm Ink Rule.** Text on light surfaces is always `#2a160a` (Deep Ink) or `#6b5240` (Bark) — never gray, never `#333`, never `rgba(0,0,0,0.5)`. The palette is warm throughout. Gray text is a different design system.

## 3. Typography

**Display Font:** Fraunces (with Georgia, serif fallback) — identity-committed
**Body Font:** Nunito Sans (with system-ui, sans-serif fallback) — identity-committed

**Character:** Fraunces brings weight and warmth to display moments: the hero headline, section headings, prices, and the logo. Nunito Sans handles the operational layer — nav links, body copy, labels, and buttons — without competing. The contrast between the two is tonal rather than radical: both fonts read as approachable, but Fraunces carries history while Nunito Sans stays out of the way.

### Hierarchy
- **Display** (900 weight, clamp(3.2rem–6.5rem), line-height 1.0, -0.02em tracking): Hero heading only. At this size, Fraunces is legible and authoritative. Cap at 6.5rem — above that is shouting.
- **Headline** (700 weight, clamp(1.9rem–2.8rem), line-height 1.15): Section headings. Apply `text-wrap: balance` to prevent awkward orphan lines.
- **Title** (700 weight, 1.2rem, line-height 1.3): Menu card headings, subsection headings. Always Fraunces.
- **Body** (400 weight, 0.97rem, line-height 1.8): All prose. Nunito Sans. Maximum line length: 65ch on light sections, 60ch on dark sections.
- **Label** (700 weight, 0.68–0.72rem, 0.12–0.22em tracking, all-caps): Nav links, section markers, tags, metadata. Never use all-caps at body size. Labels only.

### Named Rules
**The Bilingual Parity Rule.** Spanish and English text receive identical typographic treatment — same size, same weight, same color. Neither language is subordinate. When a heading is in Spanish, its visual weight does not shrink to accommodate the English subtitle.

## 4. Elevation

This system is flat by default. There are no `box-shadow` declarations for resting surfaces. Depth is expressed through two mechanisms: tonal layering (Espresso Mid sits above Deep Espresso) and gold-tinted hairline borders at `rgba(200, 151, 58, 0.12–0.18)`. Cards and order blocks have no shadow at rest.

On interaction, elevation is simulated via `transform: translateY(-4px)` on cards and order blocks — a physical lifting motion rather than a shadow cast. This keeps the effect legible on both dark and light backgrounds.

The hero uses radial ambient glows (gold at 9% opacity at the left edge, red at 12% opacity at the right) as atmosphere, not navigation — they are not interactive signals.

### Named Rules
**The Flat-Until-Touched Rule.** Surfaces rest flat. The lift animation on hover (`translateY(-4px)`) is the only elevation change in the system. Do not add `box-shadow` to card states or navigation without a specific architectural reason.

## 5. Components

### Buttons
Square-cornered at rest. No border-radius. The sharpness reads as direct, not aggressive — matching the plain-dealing personality of the restaurant.

- **Primary (Gold Fill):** `background: #c8973a`, `color: #160c05`, `padding: 0.9rem 2rem`, uppercase Nunito Sans 700 at 0.82rem with 0.09em tracking. Hover: lighten to `#e0b05a`, lift `translateY(-2px)`.
- **Ghost (Cream Outline):** `border: 1px solid rgba(245,237,224,0.35)`, `color: #f5ede0`, same padding and type. Hover: border and text shift to `#c8973a`. Used for secondary actions alongside a primary CTA.
- **Nav CTA:** Same as button-primary at reduced padding (`0.45rem 1.1rem`). Applied inline within the navigation bar.

### Cards / Menu Cards
Used in the menu section on the dark background only. Not appropriate on light backgrounds.

- **Corner Style:** Sharp (0px radius)
- **Background:** `rgba(255,255,255,0.04)` at rest — a near-invisible tint of white on the espresso surface
- **Border:** `1px solid rgba(200,151,58,0.13)` — gold hairline at low opacity
- **Hover:** Background shifts to `rgba(200,151,58,0.07)`, border lifts to `rgba(200,151,58,0.4)`, card lifts `translateY(-4px)`. Transition: 0.3s ease.
- **Internal Padding:** 1.75rem
- **Category tag at bottom:** `font-size: 0.67rem`, uppercase, 0.12em tracking, `color: #c8973a`, separated from content by a `border-top: 1px solid rgba(200,151,58,0.2)`

### Navigation
Fixed, full-width, dark. Background: `rgba(22,12,5,0.93)` with `backdrop-filter: blur(10px)`. Bottom border: `1px solid rgba(200,151,58,0.18)`. Logo: Fraunces at 1.35rem in gold. Nav links: Nunito Sans 700, 0.8rem, 0.1em tracking, uppercase, cream at rest, gold on hover. Mobile: hamburger toggle reveals a vertical drawer.

### Order Blocks (Signature Component)
Full-bleed rectangular cards for DoorDash (red `#ff3008`) and Uber Eats (black `#000`). Flex layout: platform logo glyph (Fraunces 900, 2.2rem) left, service name + subtitle center, arrow right. Hover: `translateY(-4px)`, box-shadow `0 14px 40px rgba(0,0,0,0.2)`. These are the highest-priority CTAs on the page outside the hero.

### Stats Bar
Dark bar (`#271308`) between hero and About. Four stats in a centered flex row: Fraunces number in gold, Nunito Sans label in muted cream at 0.7rem uppercase. No borders between items. Used exactly once on the page.

## 6. Do's and Don'ts

### Do:
- **Do** use photography for every section that represents food, the space, or the community. A restaurant site without food imagery has no argument. The about section's placeholder div must be replaced with a real photograph.
- **Do** keep text on dark backgrounds at `#f5ede0` (Parchment Cream) or its rgba variants. Never use pure white on the espresso backgrounds — it reads as too stark for this palette.
- **Do** match body text contrast to WCAG AA: `#2a160a` (Deep Ink) on `#fdf6eb` (Warm Light) clears 4.5:1. Do not use `#6b5240` (Bark) for body-length prose — reserve it for captions and secondary labels.
- **Do** apply `@media (prefers-reduced-motion: reduce)` to all keyframe and transition animations. The `up` entrance animation and the scroll-line pulse both need static fallbacks.
- **Do** keep the menu's category navigation active state tied to IntersectionObserver — it already is, but preserve this on any rebuild. Scroll position context is the menu's primary UX affordance.
- **Do** use `text-wrap: balance` on all h1–h3 elements and `text-wrap: pretty` on body paragraphs to prevent orphan lines.

### Don't:
- **Don't** use a colored `<div>` placeholder where a food photograph should be. Per the brand strategy: zero images on a restaurant site is a build error, not restraint.
- **Don't** put an uppercase tracked label above every section heading. One kicker used deliberately as a named brand signal is voice; an eyebrow on every section is AI scaffolding. The current site uses `.eyebrow` on six consecutive sections — reduce to one or two deliberate placements, or remove entirely.
- **Don't** make this feel like Chipotle, Sweetgreen, or any fast-casual chain. That means no clean white backgrounds, no friendly rounded corners on primary surfaces, no corporate sans-serif body text, no aspirational lifestyle copy. El Palacio is a specific place — design for that place.
- **Don't** use gray text. All text on dark surfaces is cream-family (`#f5ede0` and its opacity variants). All text on light surfaces is warm-brown (`#2a160a`, `#6b5240`). The palette is warm throughout.
- **Don't** add a second gold. `#c8973a` is the only interactive/highlight color. Avoid adding blue, green, teal, or any cool accent — they are foreign to this system.
- **Don't** use rounded corners on buttons, cards, or any primary interactive surface. Square edges are identity, not a default.
- **Don't** apply `border-left` or `border-right` as a colored side-stripe accent on any element. Use full borders, background tints, or the existing bottom-border tag separator instead.
- **Don't** use gradient text (`background-clip: text`). All text is solid color. The gold is already the accent; it doesn't need to be animated.
