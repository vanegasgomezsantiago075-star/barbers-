---
name: Modern Urban Grooming
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#d0c5b2'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#99907e'
  outline-variant: '#4d4637'
  surface-tint: '#e6c364'
  primary: '#e6c364'
  on-primary: '#3d2e00'
  primary-container: '#c9a84c'
  on-primary-container: '#503d00'
  inverse-primary: '#755b00'
  secondary: '#c9c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#c9c6c6'
  on-tertiary: '#313030'
  tertiary-container: '#adabab'
  on-tertiary-container: '#40403f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe08f'
  primary-fixed-dim: '#e6c364'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#584400'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Bebas Neue
    fontSize: 72px
    fontWeight: '400'
    lineHeight: 72px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Bebas Neue
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Bebas Neue
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 36px
  headline-md:
    fontFamily: Bebas Neue
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.1em
  button-text:
    fontFamily: Bebas Neue
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0.05em
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  section-gap-lg: 120px
  section-gap-sm: 64px
---

## Brand & Style

The brand identity for this design system is rooted in the "Modern Urban Barber" aesthetic—a blend of raw city grit and high-end luxury. It targets a discerning masculine audience that values precision, heritage, and professional craft. The emotional response is one of confidence, exclusivity, and reliability.

The visual style is **High-Contrast / Bold**. It utilizes a "Dark Mode by Default" philosophy to create a premium, late-night lounge atmosphere. Heavy use of negative space, razor-sharp edges, and a "Gold Standard" accent strategy ensures that every call-to-action feels urgent and high-value. Imagery should feature high-contrast black and white photography with occasional warm, golden-hour lighting to emphasize texture and detail.

## Colors

The palette is intentionally restricted to maintain a high-end, masculine feel. 

- **Primary Background (#0A0A0A):** An "ink black" used for the main canvas to provide maximum contrast for typography.
- **Primary Accent (#C9A84C):** A desaturated, metallic gold used exclusively for interactive elements like buttons, active states, and essential highlights.
- **Surface Tiers:** Use `#1A1A1A` for secondary containers and `#1F1F1F` for elevated cards to create subtle depth without breaking the dark aesthetic.
- **Typography:** Pure white (#FFFFFF) is used for headings to ensure maximum impact, while an off-white or light grey (80% opacity) is used for long-form body text to reduce eye strain.

## Typography

This design system employs a high-contrast typographic pairing. **Bebas Neue** is used for all "Display" and "Headline" roles. Its condensed, vertical nature evokes classic barber shop signage while feeling modern. It should almost always be used in Uppercase.

**Inter** provides the functional balance. It is used for all body copy, labels, and form inputs to ensure readability against the dark background. 

**Key Rules:**
- Use `letter-spacing` on headlines to increase the "premium" editorial feel.
- Button labels use Bebas Neue to maintain brand continuity during the conversion phase.
- Maintain a strict vertical rhythm by adhering to defined line heights.

## Layout & Spacing

The design system utilizes a **Fixed Grid** model for desktop (12 columns) and a fluid 4-column grid for mobile. 

The rhythm is based on an 8px base unit. Wide margins and generous section gaps (`section-gap-lg`) are encouraged to create a sense of luxury and "breathing room," preventing the dark UI from feeling cramped. 

**Adaptation:**
- **Desktop:** 1200px max-width container, centered.
- **Tablet:** 12-column fluid, 32px side margins.
- **Mobile:** 4-column fluid, 16px side margins. Content should stack vertically, with images taking full bleed where possible to showcase the "Urban" photography style.

## Elevation & Depth

To maintain the premium "noir" aesthetic, avoid traditional drop shadows which can look muddy on deep black backgrounds. Instead, use **Tonal Layers** and **Low-contrast outlines**.

1.  **Level 0 (Base):** `#0A0A0A` (The floor).
2.  **Level 1 (Cards/Sections):** `#1A1A1A` with a subtle 1px border of `#2A2A2A`.
3.  **Level 2 (Dropdowns/Modals):** `#1F1F1F` with a soft gold outer glow (5% opacity) only for primary focal points.

Depth is communicated through "Inner Glows" rather than "Outer Shadows" to mimic the effect of light hitting the edge of a physical object like a barber's chair or a straight razor.

## Shapes

The shape language is **Sharp (0)**. To reflect the precision of a barber's blade and the architectural lines of an urban environment, all buttons, input fields, and cards utilize 90-degree corners. 

Avoid rounded corners entirely. This hard-edge approach reinforces the masculine, professional, and "no-nonsense" brand personality. Decorative elements like vertical or horizontal separators should be 1px solid lines using either the Gold accent or a dark grey border.

## Components

### Buttons
- **Primary:** Solid Gold (#C9A84C) background with Black (#0A0A0A) Bebas Neue text. No border. High-impact for "Book Now" or "WhatsApp."
- **Secondary:** Transparent background with a 2px Gold border and White text.
- **Hover States:** Primary buttons should shift to a slightly lighter gold; secondary buttons should fill with a 10% gold tint.

### Inputs
- **Field:** Solid Black background with a 1px Grey (#333) border. On focus, the border turns Gold.
- **Labels:** Inter Bold, Uppercase, 12px, Gold color.

### Cards
- Used for "Services" or "Barbers." Background: `#1A1A1A`. 
- Imagery inside cards should always be top-aligned with 0px border radius.

### Specialized Components
- **Sticky Call Bar:** A mobile-only footer bar containing two equal-width buttons: "WhatsApp" (Green/Black) and "Call Now" (Gold/Black).
- **Service List:** A clean grid where the price is highlighted in Gold Bebas Neue, right-aligned next to the service name.
- **Testimonial Blocks:** Large-scale quotes in White Inter, with a vertical Gold line to the left.