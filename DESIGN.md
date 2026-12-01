---
name: Asyukgo Portfolio
colors:
  surface: '#0f0c0a'
  surface-container: '#221b16'
  surface-container-low: '#1a1614'
  surface-container-high: '#332b26'
  surface-container-highest: '#453b34'
  on-surface: '#c8beb7'
  on-surface-variant: '#8f8176'
  inverse-surface: '#faf7f5'
  inverse-on-surface: '#0f0c0a'
  outline: '#8f8176'
  outline-variant: '#332b26'
  primary: '#ff7b24'
  on-primary: '#faf7f5'
  primary-container: '#c94d18'
  on-primary-container: '#ffc380'
  inverse-primary: '#ffc380'
  secondary: '#c94d18'
  on-secondary: '#faf7f5'
  secondary-container: '#f05a19'
  on-secondary-container: '#faf7f5'
  tertiary: '#ffc380'
  on-tertiary: '#0f0c0a'
  error: '#f05a19'
  on-error: '#faf7f5'
  error-container: '#c94d18'
  on-error-container: '#faf7f5'
  background: '#0f0c0a'
  on-background: '#c8beb7'
  surface-tint: '#ff7b24'
  surface-variant: '#221b16'
typography:
  display-lg:
    fontFamily: Unbounded Variable
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Unbounded Variable
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Unbounded Variable
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: '0'
  body-base:
    fontFamily: Montserrat Variable
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  body-bold:
    fontFamily: Montserrat Variable
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: '0'
  label-caps:
    fontFamily: Unbounded Variable
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  stat-lg:
    fontFamily: Unbounded Variable
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 4rem
  md: 4rem
  lg: 4rem
  xl: 4rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 24px
---

# Design System: Asyukgo Portfolio

## 1. Visual Theme & Atmosphere

Dark, warm, and ember-lit. The interface sits on near-black charcoal with warm
orange accents that feel like glowing embers against a dark room. Surfaces are
slightly warmer and lighter than the background, creating a subtle layered depth
without heavy shadows. Generous spacing on desktop (7rem section padding) and
tighter rhythm on mobile keeps the portfolio breathable but information-dense
enough for a personal showcase. Typography pairs an expressive display sans
(Unbounded) for headings with a clean humanist sans (Montserrat) for body copy.

## 2. Color Palette & Roles

### Primary Foundation

- **Charcoal Night** `#0f0c0a` — Page background, primary surface.
- **Warm Card** `#221b16` — Cards, elevated containers, scrollbar track.
- **Smoke** `#332b26` — Hover surfaces, scrollbar thumb.
- **Ash** `#453b34` — Scrollbar thumb hover, deepest interactive surface.

### Accent & Interactive

- **Ember Orange** `#ff7b24` — Primary CTA, active navigation, section title accent, focus glow.
- **Ember Deep** `#f05a19` — CTA gradient start, hover/pressed states.
- **Burnt Ember** `#c94d18` — CTA inset shadow, deepest accent.
- **Ember Light** `#ffc380` — Custom cursor, blob highlights, hover text.

### Typography & Text Hierarchy

- **Warm White** `#faf7f5` — Headings, button labels, icon hover.
- **Warm Gray** `#c8beb7` — Body copy, default text.
- **Muted Brown** `#8f8176` — Secondary/meta text, outlines.

### Functional States

- **Success/Info** — Uses Ember Orange `#ff7b24` for positive emphasis.
- **Error/Warning** — Uses Ember Deep `#f05a19` for destructive or caution states.

## 3. Typography Rules

### Hierarchy & Weights

- **Display (Unbounded, 600)** — Hero name, section titles, animated words.
- **Headline (Unbounded, 600)** — Subheadings, role labels.
- **Body (Montserrat, 400)** — Paragraphs, descriptions.
- **Body Bold (Montserrat, 600)** — Emphasized inline text.
- **Label (Unbounded, 600, tracked)** — Navigation, small caps labels.

Font sizes scale responsively via CSS variables: biggest 2rem→3rem, h1 1.5rem→2.25rem, normal 0.938rem→1rem.

### Spacing Principles

- Letter-spacing is tight on display headings for density; normal on body for readability.
- Line-height 1.25 on headings, 1.5+ implied on body.
- Responsive type scale jumps at 1150px breakpoint.

## 4. Component Stylings

### Buttons

Pill-shaped (4rem radius) with a 3px Ember Orange border on a charcoal
background. Orange glow shadow with inset depth. Hover intensifies the outer
glow. Font is Unbounded 600. Padding 1rem 2rem. Transition 0.4s on box-shadow.

### Cards & Containers

Rounded corners (4rem on buttons; cards follow container radius). Charcoal
card surface with subtle warmth. Images full-bleed where used. Hover shadows
subtle. No heavy elevation; depth comes from color layering and blur blobs.

### Navigation

Fixed top bar with a gradient fade from charcoal to transparent. Links in
Unbounded 600 small size, 400ms color/text-shadow transition. Active link
colored Ember Orange with orange text-shadow glow. Large horizontal gap (5.5rem)
between links on desktop; stacked on mobile.

### Inputs & Forms

Not heavily styled in this portfolio; contact uses icon links and social
buttons. Form inputs follow the charcoal surface with orange focus accent
where present.

### Domain-Specific Components

- **Blob** — Blurred orange gradient circles (250px) used as ambient
  background decoration, plus smaller animated rotating blobs.
- **Custom Cursor** — 50px orange-light circle with difference blend mode,
  pointer-fine only.
- **Reveal** — Scroll-triggered fade/slide with 1.6s cubic-bezier easing.
- **Marquee** — Infinite horizontal scroll for testimonials, pauses on hover.

## 5. Layout Principles

### Grid & Structure

- Max content width 1120px, centered on desktop, 1.5rem side margins (1rem on
  very small screens).
- Responsive breakpoints: xs 33.75rem, desk 71.875rem (1150px), plus 1150px
  media queries for typography/spacing.
- Hero uses a grid with absolute positioning for name, photo, role, and socials.

### Whitespace Strategy

- Section padding 2rem→7rem vertical. Section title margin-bottom 3rem→4rem.
- Generous on desktop, compact on mobile. 4px base spacing unit.

### Alignment & Visual Balance

- Centered section titles with orange accent span.
- Left-aligned body, centered hero text on mobile, left-aligned on desktop.
- Image-to-text balance favors large profile photo with overlapping gradients.

### Responsive Behavior & Touch

- Mobile-first collapsing: desktop nav becomes stacked, hero repositions.
- Touch targets sized for icons (h-5 w-5 links) and buttons with generous
  padding.
- Reduced-motion support disables animations and reveals.

## 6. Design System Notes for Stitch Generation

### Language to Use

"Dark warm portfolio with charcoal background and ember-orange accents, pill
buttons with orange glow, Unbounded display headings, Montserrat body,
generous desktop spacing, blurred orange ambient blobs, subtle depth through
color layering."

### Color References

- Background: Charcoal Night `#0f0c0a`
- Surface: Warm Card `#221b16`
- Text: Warm Gray `#c8beb7`, headings Warm White `#faf7f5`
- Accent: Ember Orange `#ff7b24`, Ember Deep `#f05a19`, Ember Light `#ffc380`
- Muted: Muted Brown `#8f8176`

### Component Prompts

- "A pill-shaped CTA button on charcoal background with a 3px ember-orange
  border, orange glow shadow, Unbounded 600 label, 1rem 2rem padding."
- "A section title centered with an ember-orange accent word, Unbounded 600,
  with 3rem bottom margin."
- "A fixed navigation bar fading from charcoal to transparent, links in
  Unbounded 600 small with orange text-shadow glow on active."

### Incremental Iteration

Start from the charcoal background and ember-orange accent, then layer
Unbounded headings and Montserrat body. Add blurred orange blobs for ambient
depth. Keep buttons pill-shaped with glow shadows. Maintain 1120px max width
and generous desktop section padding.
