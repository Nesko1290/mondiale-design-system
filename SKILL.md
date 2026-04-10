---
name: mondiale-design-system
description: Complete design system and framework for MONDIALE EN VILLE event websites. Applies premium footballistic branding, typography, color palette, component architecture, motion system, and French-language standards. Use this skill whenever building or redesigning any MONDIALE EN VILLE website, fanzone page, event landing page, or any site that should follow the established brand identity. Also use when the user mentions "notre design", "notre style", "comme les autres sites", or references the MONDIALE brand.
---

# MONDIALE EN VILLE — Design System & Framework

This skill defines the complete design language for all MONDIALE EN VILLE digital properties. Every new site or page must follow these specifications to maintain brand consistency across the portfolio.

## 1. Brand Identity

**Brand name:** MONDIALE EN VILLE
**Positioning:** Premium football culture experiences in Geneva
**Tone:** Confident, sophisticated, continental European. Never loud, never generic. The brand speaks French and carries itself like a high-end hospitality venue that happens to love football.

**Copywriting language:** All user-facing text must be in French. Navigation, labels, form fields, success messages, error messages, badges, countdown labels, footer content — everything. Use natural Swiss-French phrasing, not translated-from-English French.

## 2. Typography System

Three font families form a strict hierarchy. Load them from Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### Plus Jakarta Sans (Body & UI)
- **Role:** Body text, navigation, buttons, labels, form elements
- **Weights:** 300 (light descriptions), 400 (body), 500 (medium emphasis), 600 (nav links, labels), 700 (buttons, badges), 800 (logo text)
- **Body size:** 16-17px, line-height 1.7-1.8
- **Max paragraph width:** 65 characters (~520px)
- **Smoothing:** `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;`

### Instrument Serif (Display & Headlines)
- **Role:** All major headings (H1, H2, section titles)
- **Weight:** 400 only (the font's natural weight carries enough presence)
- **Sizing:** Use `clamp()` for fluid scaling. Hero: `clamp(52px, 10vw, 120px)`. Section titles: `clamp(36px, 5vw, 56px)`
- **Line-height:** 0.92-0.95 for large display text (tight)
- **Letter-spacing:** `-0.03em` for large sizes, `-0.02em` for section headings
- **Italic:** Use for emphasis within headings or decorative accents

### JetBrains Mono (Data & Numbers)
- **Role:** Countdown timers, statistics, match times, scores, prices, any numerical data
- **Weights:** 400 (data display), 500 (emphasized numbers)
- **Always enable:** `font-variant-numeric: tabular-nums` for aligned columns
- **Sizing:** Large display numbers 48px, inline data 14-16px

### Typography Micro-Patterns
- **Eyebrow badges:** 10-11px, letter-spacing 2-3px, uppercase, weight 600-700
- **Section subtitles:** 15-17px, weight 300-400, muted color, max-width 520px
- **Card titles:** 18-20px, Instrument Serif, weight 400
- **Metadata labels:** 10px, uppercase, letter-spacing 2px, weight 600
- **Never use:** Inter, Roboto, Arial, Open Sans, Helvetica

## 3. Color Palette

The palette draws from football culture: pitch green, deep navy, warm bone, accent red, and gold. These are the exact CSS custom properties to use:

```css
:root {
    /* Primary — Pitch Greens */
    --pitch: #1a7a45;
    --pitch-deep: #0f5c30;
    --pitch-soft: #2d9a5c;
    --pitch-muted: #a3d4b5;

    /* Accent — Competition Red */
    --accent: #c8102e;
    --accent-soft: #e8384f;

    /* Accent — Trophy Gold */
    --gold: #b8960c;
    --gold-soft: #d4af37;

    /* Light Surfaces */
    --bone: #faf9f6;
    --warm-white: #f5f4f0;
    --card-white: #ffffff;

    /* Dark Surfaces */
    --navy: #0c1a2e;
    --navy-mid: #142238;
    --navy-light: #1c2d45;

    /* Text — Light Mode */
    --text-primary: #1a1a2e;
    --text-secondary: #5a6070;
    --text-tertiary: #8a8f9c;

    /* Text — Dark Mode */
    --text-on-dark: #e8e6e1;
    --text-muted-dark: #8a9ab0;

    /* Borders & Shadows */
    --border-light: rgba(0,0,0,0.06);
    --border-dark: rgba(255,255,255,0.08);
    --shadow-card: 0 1px 3px rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.03);
    --shadow-card-hover: 0 4px 12px rgba(0,0,0,0.06), 0 20px 48px rgba(0,0,0,0.06);
}
```

### Color Usage Rules
- **Light sections:** `--bone` or `--warm-white` background, `--text-primary` for headings, `--text-secondary` for body
- **Dark sections:** `--navy` background, `--text-on-dark` for headings, `--text-muted-dark` for body
- **Alternate sections:** Light and dark sections must alternate throughout the page to create visual rhythm. Never stack two dark or two light sections
- **Accent use:** `--pitch` for success states, positive actions, and primary branding. `--accent` sparingly for urgency or key CTAs. `--gold` for statistics, premium indicators, and VIP elements
- **Never use:** Pure #000000 black backgrounds, oversaturated neon colors, purple/blue AI gradients

## 4. Component Architecture

### The Double-Bezel Card (Doppelrand)

Every major card, container, or interactive surface uses a two-layer nested structure that creates physical, machined depth:

```css
/* Outer Shell */
.card-shell {
    background: rgba(0,0,0,0.02);          /* or rgba(255,255,255,0.04) on dark */
    border: 1px solid var(--border-light);  /* or var(--border-dark) */
    border-radius: 2rem;
    padding: 6px;                           /* the "tray" gap */
}

/* Inner Core */
.card {
    background: var(--card-white);          /* or var(--navy-mid) on dark */
    border-radius: calc(2rem - 6px);        /* mathematically concentric */
    padding: 32px;
    box-shadow: inset 0 1px 1px rgba(255,255,255,0.08);  /* inner highlight */
}
```

This pattern applies to: venue cards, group stage cards, form containers, ticket sections, lounge booking cards, and any elevated content block. Elements sitting flat on the background without this treatment look unfinished.

### Floating Pill Navbar

The navigation detaches from the top edge and floats as a rounded pill:

```css
nav {
    position: fixed;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 100;
    height: 56px;
    background: rgba(255,255,255,0.82);
    backdrop-filter: blur(20px) saturate(180%);
    -webkit-backdrop-filter: blur(20px) saturate(180%);
    border: 1px solid rgba(0,0,0,0.06);
    border-radius: 100px;
    width: max-content;
    max-width: calc(100vw - 32px);
    box-shadow: 0 4px 24px rgba(0,0,0,0.04);
}
```

- **Scroll state:** On scroll, increase background opacity to 0.92 and deepen shadow
- **Mobile:** Hamburger icon morphs to X (rotate lines 45deg/-45deg), menu expands as full-screen glass overlay with `backdrop-blur-3xl` and staggered link reveals
- **CTA button:** Pill-shaped with nested circular arrow icon (the "button-in-button" pattern)

### Eyebrow Badges

Precede all major headings with a micro pill badge:

```css
.eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 16px;
    background: rgba(0,0,0,0.03);      /* or rgba(255,255,255,0.06) on dark */
    border: 1px solid var(--border-light);
    border-radius: 100px;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
}
```

Include a breathing dot animation (`scale(1)` to `scale(0.8)`, 3s loop) inside the badge for live/active indicators.

### Button Architecture

```css
.btn-primary {
    background: var(--text-primary);     /* or var(--pitch) for green variant */
    color: white;
    padding: 10px 20px;
    border: none;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
    border-radius: 100px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: all 0.4s var(--ease-spring);
}

.btn-primary:hover { transform: scale(0.97); }
.btn-primary:active { transform: scale(0.95); }

/* Nested arrow icon */
.btn-primary .arrow {
    width: 22px; height: 22px;
    background: rgba(255,255,255,0.12);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    transition: transform 0.3s var(--ease-spring);
}
.btn-primary:hover .arrow {
    transform: translate(1px, -1px) scale(1.05);
}
```

### Form Styling

Forms live inside double-bezel containers. Inputs use:
- Full-width, `padding: 14px 20px`
- `border-radius: 12px` (not fully rounded — distinguish from buttons)
- Light: `background: var(--warm-white)`, border: `1px solid var(--border-light)`
- Dark: `background: rgba(255,255,255,0.04)`, border: `1px solid var(--border-dark)`
- Focus: `border-color: var(--pitch)`, subtle `box-shadow: 0 0 0 3px rgba(26,122,69,0.1)`
- Labels: 12px, weight 600, uppercase, letter-spacing 1px, margin-bottom 8px

## 5. Motion System

All motion simulates real-world mass. No default browser easing.

### Easing Curves
```css
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);    /* primary — heavy deceleration */
--ease-spring: cubic-bezier(0.32, 0.72, 0, 1);      /* interactive — springy feel */
```

Never use `linear`, `ease`, or `ease-in-out`.

### Scroll-Reveal Animations

Elements enter the viewport with a combined translate + blur + opacity transition:

```css
.reveal {
    opacity: 0;
    transform: translateY(24px);
    filter: blur(4px);
    transition: opacity 0.8s var(--ease-out-expo),
                transform 0.8s var(--ease-out-expo),
                filter 0.8s var(--ease-out-expo);
}
.reveal.visible {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0);
}
```

Trigger with `IntersectionObserver` at `threshold: 0.15`. Add stagger delays (100ms increments) for groups of cards. Never use `window.addEventListener('scroll')`.

### Button Hover Physics
- Scale down slightly on hover (`scale(0.97)`) and more on active (`scale(0.95)`)
- Inner icon translates diagonally on hover (`translate(1px, -1px) scale(1.05)`)

### Mobile Menu Reveal
- Links fade in with staggered delays: `delay-100`, `delay-150`, `delay-200`, etc.
- Each link transitions from `translateY(20px) opacity(0)` to `translateY(0) opacity(1)`

## 6. Layout Patterns

### Spatial Rhythm
- **Section padding:** `120px` vertical (minimum `py-24` in Tailwind terms). Let the design breathe
- **Container max-width:** `1200px` for standard content, `800px` for narrow/text-focused sections
- **Card grids:** CSS Grid, not Flexbox. Use asymmetric column spans when possible

### Section Alternation
Pages follow a strict light/dark rhythm:
1. Hero (dark — navy background)
2. Content section (light — bone/white)
3. Data section (dark — navy)
4. Content section (light — bone/white)
5. Continue alternating...

### Mobile Breakpoint (768px)
- All multi-column layouts collapse to single column
- Navigation becomes hamburger with full-screen overlay
- Section padding reduces to `64px 16px`
- Grid gaps reduce proportionally
- Remove all decorative rotations and overlaps
- Use `min-height: 100dvh` instead of `height: 100vh` (iOS Safari fix)

## 7. Texture & Depth

### Noise Overlay
Apply a subtle SVG noise texture as a fixed overlay on the body:

```css
body::after {
    content: '';
    position: fixed;
    inset: 0;
    z-index: 9000;
    pointer-events: none;
    opacity: 0.02;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

This adds physical texture without performance cost. Never attach noise to scrolling containers.

### Hero Background Treatment
- Background image at low opacity (0.15-0.20)
- Multi-layer gradient overlay: colored radial gradients (green, red) at low opacity + directional linear gradient
- Optional: subtle grid lines overlay at 0.03 opacity for structure

### Shadows
- Tint shadows to match the background hue, not pure black
- Card shadows use two layers: a tight subtle one + a wide ambient one
- On hover, expand the ambient shadow for lift effect

## 8. Functional Patterns

### Auto-Refresh
Add a meta refresh tag for live event data:
```html
<meta http-equiv="refresh" content="300">
```
Include a visible refresh progress bar (thin line at bottom of page, 5-minute animation) so users know the page is live.

### Countdown Timer
JavaScript countdown to a target date, displaying days/hours/minutes/seconds in JetBrains Mono. Update every second. Labels in French: "Jours", "Heures", "Minutes", "Secondes".

### FourVenues Integration
Embed the ticketing widget inside a styled double-bezel container:
```html
<div class="ticket-shell">
    <div class="ticket-inner">
        <script src="https://www.fourvenues.com/assets/iframe/Locos/events"></script>
    </div>
</div>
```

## 9. Performance Rules

- **GPU-safe animation:** Only animate `transform` and `opacity`. Never animate `top`, `left`, `width`, `height`
- **Blur constraints:** `backdrop-filter: blur()` only on fixed/sticky elements (nav, overlays). Never on scrolling content
- **Noise overlay:** Must be `position: fixed` and `pointer-events: none`
- **Font loading:** Use `display=swap` on Google Fonts link
- **Z-index scale:** Nav=100, mobile overlay=99, noise=9000. No arbitrary values

## 10. HTML Standards

- Semantic HTML: `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Include proper `<meta>` tags: charset, viewport, description, og:title, og:description
- All images need meaningful `alt` text in French
- Include `<html lang="fr">`
- Smooth scrolling: `html { scroll-behavior: smooth; }`

## 11. Pre-Output Checklist

Before delivering any MONDIALE EN VILLE website, verify:
- [ ] All three fonts loaded (Plus Jakarta Sans, Instrument Serif, JetBrains Mono)
- [ ] Color palette uses only the defined custom properties
- [ ] All major cards use double-bezel architecture
- [ ] Navigation is a floating pill, not an edge-to-edge sticky bar
- [ ] Sections alternate light/dark backgrounds
- [ ] All transitions use custom cubic-bezier curves
- [ ] Scroll-reveal animations are present on section entry
- [ ] Mobile layout collapses cleanly below 768px
- [ ] All text content is in French
- [ ] Noise overlay is present and fixed
- [ ] No banned fonts, no generic shadows, no linear transitions
- [ ] The result reads as premium hospitality, not generic sports template
