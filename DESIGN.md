---
name: Sovereign Prestige
colors:
  surface: '#111413'
  surface-dim: '#111413'
  surface-bright: '#373a38'
  surface-container-lowest: '#0c0f0d'
  surface-container-low: '#1a1c1b'
  surface-container: '#1e201f'
  surface-container-high: '#282b29'
  surface-container-highest: '#333534'
  on-surface: '#e2e3e0'
  on-surface-variant: '#c0c8c3'
  inverse-surface: '#e2e3e0'
  inverse-on-surface: '#2e312f'
  outline: '#8a938e'
  outline-variant: '#404945'
  surface-tint: '#a0d1bd'
  primary: '#a0d1bd'
  on-primary: '#03382a'
  primary-container: '#0a3d2f'
  on-primary-container: '#79a896'
  inverse-primary: '#396757'
  secondary: '#ecc069'
  on-secondary: '#402d00'
  secondary-container: '#745400'
  on-secondary-container: '#f8cb72'
  tertiary: '#feb3b1'
  on-tertiary: '#512221'
  tertiary-container: '#582726'
  on-tertiary-container: '#d28c8a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#bcedd9'
  primary-fixed-dim: '#a0d1bd'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#204f40'
  secondary-fixed: '#ffdea3'
  secondary-fixed-dim: '#ecc069'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4200'
  tertiary-fixed: '#ffdad8'
  tertiary-fixed-dim: '#feb3b1'
  on-tertiary-fixed: '#370d0e'
  on-tertiary-fixed-variant: '#6c3736'
  background: '#111413'
  on-background: '#e2e3e0'
  surface-variant: '#333534'
typography:
  display-lg:
    fontFamily: Newsreader
    fontSize: 64px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Newsreader
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Newsreader
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-uppercase:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 60px
  section-gap: 120px
---

## Brand & Style
The design system embodies the intersection of environmental stewardship and elite global jurisprudence. The aesthetic is "Minimalist Luxury"—a style that prioritizes breathing room, high-contrast legibility, and refined material effects. It aims to evoke a sense of absolute discretion, multi-generational trust, and modern intellectual authority.

By blending the deep, organic tones of Emerald Green with the crystalline clarity of Glassmorphism, the UI feels both established and technologically advanced. The visual narrative is one of "Quiet Luxury": it does not shout for attention through clutter, but commands it through precision, subtle gold gradients, and a sophisticated interplay between light and shadow.

## Colors
The palette is rooted in a deep, nocturnal foundation to emphasize the firm's stability and premium positioning.

- **Emerald Green (#0A3D2F):** Used as the primary brand anchor. It represents both the "Eco" mission and traditional legal gravitas.
- **Warm Gold (#C9A04C):** Reserved for high-value accents, calls to action, and delicate decorative elements. It should be applied sparingly to maintain its luxury status.
- **Deep Burgundy (#4A1C1C):** A sophisticated tertiary tone used for secondary interactive states or to denote specialized high-stakes practice areas.
- **Surfaces:** The primary background is the Dark Black (#111111), with Charcoal Gray (#2A2A2A) used for glass-morphic containers and Cream Beige (#F8F4ED) reserved exclusively for high-contrast typography or rare light-mode sections.

## Typography
The typographic system utilizes a classic Serif/Sans-Serif pairing to balance heritage with modernity.

**Newsreader** serves as the authoritative voice. It is used for all major headlines and editorial pull-quotes. Its high-contrast strokes reflect the precision of legal documentation.

**Hanken Grotesk** is the functional workhorse. Its clean, contemporary proportions ensure maximum readability for complex legal text and UI labels. 

For the Arabic implementation, **Tajawal** should be mapped to the same scale, utilizing its elegant low-contrast forms to match the sleekness of Hanken Grotesk. Always maintain a generous line height (1.5+) for body text to ensure a luxurious, unhurried reading experience.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to create a centered, cinematic focus reminiscent of a high-end magazine. 

- **Grid:** A 12-column grid with wide gutters (24px) allows for asymmetrical layouts where content can breathe. 
- **Rhythm:** Use an 8px base unit. Sections should be separated by significant vertical gaps (120px+) to emphasize exclusivity and prevent information density from overwhelming the user.
- **Mobile:** On smaller screens, the grid collapses to a single column with 20px margins, but the "luxury" feel is maintained by keeping typography large and imagery prominent.

## Elevation & Depth
Depth is achieved through **Glassmorphism** rather than traditional drop shadows.

- **Surfaces:** Use semi-transparent backdrops (`rgba(42, 42, 42, 0.6)`) with a high-intensity backdrop-blur (20px-30px). 
- **Borders:** Containers should have a 1px solid border with a subtle gradient (top-left to bottom-right) from `rgba(201, 160, 76, 0.3)` to `rgba(201, 160, 76, 0.05)`. This creates a "gold-leaf edge" effect.
- **Glows:** High-importance elements (like the active Hero state) use a soft, large-radius ambient glow in Emerald Green or Gold to lift them from the background without using harsh blacks.

## Shapes
The shape language is "Soft-Architectural." Corners are not sharp (which can feel aggressive) but are also not overly rounded (which can feel too casual). 

- **Standard Elements:** Use a 4px (0.25rem) radius for a disciplined, sharp-suit look.
- **Interactive Containers:** Cards and large modal surfaces use 8px (0.5rem) to feel more approachable.
- **Circular Elements:** Reserved only for specific iconography or the AI chatbot trigger to differentiate them from the structural legal content.

## Components

### Luxury Buttons
- **Base:** Emerald Green background or a transparent "Ghost" style with a Gold border.
- **Typography:** Hanken Grotesk, Semi-bold, Uppercase, with 0.1em letter spacing.
- **Interaction:** On hover, the button should emit a subtle Gold outer glow (`box-shadow: 0 0 20px rgba(201, 160, 76, 0.4)`) and the text should transition slightly upwards.

### Glassmorphism Cards
- **Construction:** A 2px blurred border and a 60% opacity Charcoal Gray fill.
- **Usage:** Used for "Practice Areas" or "Expertise" modules. Content should be vertically center-aligned with generous padding (40px).

### Elegant Hero Sliders
- **Visuals:** Full-bleed cinematic imagery with a dark overlay. 
- **Transitions:** Slow, high-quality "Ken Burns" effect on images.
- **Navigation:** Minimalist pagination dots in Gold; the active dot expands into a short horizontal line.

### AI Chatbot Widget
- **Visuals:** A floating circular glass orb in the bottom-right corner.
- **Styling:** The orb features a slow-pulsing Gold gradient border. When expanded, the chat window uses the standard glass-morphic treatment with a Deep Burgundy header for a sense of "Confidentiality."

### Input Fields
- **Styling:** Bottom-border only (1px Gold) to mimic legal stationery. Backgrounds are fully transparent until focused, where a faint Emerald tint appears.