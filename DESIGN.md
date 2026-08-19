---
name: Kinetic Syntax
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006591'
  on-secondary: '#ffffff'
  secondary-container: '#39b8fd'
  on-secondary-container: '#004666'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#2a1700'
  on-tertiary-container: '#b87500'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#c9e6ff'
  secondary-fixed-dim: '#89ceff'
  on-secondary-fixed: '#001e2f'
  on-secondary-fixed-variant: '#004c6e'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  section-padding: 120px
  section-padding-mobile: 64px
---

## Brand & Style
The design system for Afsal K J’s portfolio is built on a foundation of **Corporate Modernism** with a heavy emphasis on **Precision Minimalism**. The brand personality is professional, stable, and highly technical, reflecting the reliability of a Fullstack Developer. 

The aesthetic focuses on clarity and functional density. It avoids unnecessary ornamentation, using generous whitespace and a rigid structural grid to communicate organizational skills. The interface should feel like a high-end IDE or a premium SaaS dashboard—utilitarian yet refined. Subtle motion and high-quality typography are the primary vehicles for brand expression, ensuring the focus remains on the developer's work and technical proficiency.

## Colors
The palette is anchored by a deep Slate Blue (`#0F172A`), providing a "stable" and authoritative base for the professional context. The primary accent is a vibrant Sky/Teal (`#0EA5E9`), used to highlight technical capabilities and "high-tech" interactive elements. An Amber/Python Yellow (`#F59E0B`) is utilized sparingly for high-interest calls to action or to signify specific Python-related expertise.

Backgrounds primarily use a clean off-white (`#F8FAFC`) to reduce eye strain and maintain a premium feel. Dark mode sections should transition to the primary Slate Blue to create depth and visual interest during the scroll.

## Typography
This design system utilizes **Inter** for all primary interfaces due to its exceptional legibility and systematic appearance. Headlines use tight letter spacing and heavy weights to create a sense of impact and confidence. 

To reinforce the developer identity, **JetBrains Mono** is introduced as a secondary label font for technical metadata, tags, and code snippets. This provides a clear visual distinction between "narrative" content and "technical" content. All body text should be rendered with optimized tracking for long-form readability on high-resolution displays.

## Layout & Spacing
The layout adheres to a **12-column fixed grid** for desktop, ensuring content remains centered and readable. Spacing follows a strict 8px base unit (the "4-pixel rule" for tighter components) to maintain mathematical harmony across the UI.

- **Desktop:** 12 columns, 24px gutter, 80px side margins.
- **Tablet:** 8 columns, 16px gutter, 40px side margins.
- **Mobile:** 4 columns, 16px gutter, 20px side margins.

Sections are separated by significant vertical whitespace to allow the user's eyes to rest between project showcases and skill grids.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Subtle Outlines** rather than heavy shadows. 

1. **Surface 0 (Background):** `#F8FAFC` - The base layer.
2. **Surface 1 (Cards/Inputs):** `#FFFFFF` - Slightly elevated with a 1px border (`#E2E8F0`).
3. **Interactive Elevation:** On hover, elements should use an **Ambient Shadow** (0px 10px 15px -3px rgba(15, 23, 42, 0.08)) to indicate interactivity without breaking the clean, flat aesthetic.

Backdrop blurs (Glassmorphism) are reserved exclusively for the navigation bar to maintain context of the scroll position while keeping the UI feeling modern and airy.

## Shapes
The design system uses **Soft** geometry (`roundedness: 1`). Buttons and cards feature a 0.25rem (4px) or 0.5rem (8px) radius. This choice strikes a balance between the "sharpness" of technical code environments and the "softness" required for an approachable, professional portfolio. High-contrast elements, such as tech-stack chips, may use pill shapes to differentiate them from functional UI components.

## Components

- **Navigation Bar:** Fixed position with a 60% translucent background blur. Use a simple text-based logo for Afsal K J in the primary color.
- **Hero Section:** Large-scale `display-lg` typography. Include a secondary call-to-action button with a "ghost" style (border only) and a primary "Contact Me" button in Slate Blue.
- **Project Cards:** Full-width images on top, 1px border, and `body-md` description below. On hover, the image should slightly scale (1.05x), and the accent Sky Blue should appear on the project title.
- **Tech Stack Grid:** Square tiles with centered icons. Use a very subtle `#F1F5F9` background. On hover, change the background to the secondary color with white icons.
- **Input Fields:** Flat styling with a 1px Slate Gray border. Focus states must use a 2px Sky Blue ring for accessibility.
- **Buttons:** 
  - *Primary:* Solid Slate Blue, white text.
  - *Secondary:* Sky Blue text, no background, 1px border on hover.
  - *Tertiary:* Monospaced JetBrains Mono text with a leading `>` character.