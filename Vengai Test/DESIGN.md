---
name: Cinematic Frost
colors:
  surface: '#1e100a'
  surface-dim: '#1e100a'
  surface-bright: '#48352e'
  surface-container-lowest: '#180b06'
  surface-container-low: '#271812'
  surface-container: '#2c1c16'
  surface-container-high: '#372620'
  surface-container-highest: '#43312a'
  on-surface: '#fadcd2'
  on-surface-variant: '#e4beb1'
  inverse-surface: '#fadcd2'
  inverse-on-surface: '#3e2c26'
  outline: '#ab897e'
  outline-variant: '#5b4137'
  surface-tint: '#ffb59a'
  primary: '#ffb59a'
  on-primary: '#5b1b00'
  primary-container: '#ff5a00'
  on-primary-container: '#511700'
  inverse-primary: '#a83900'
  secondary: '#c1c6d7'
  on-secondary: '#2b303e'
  secondary-container: '#414755'
  on-secondary-container: '#afb5c6'
  tertiary: '#b4c5ff'
  on-tertiary: '#002a78'
  tertiary-container: '#638cff'
  on-tertiary-container: '#00256c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbcf'
  primary-fixed-dim: '#ffb59a'
  on-primary-fixed: '#380d00'
  on-primary-fixed-variant: '#802900'
  secondary-fixed: '#dde2f4'
  secondary-fixed-dim: '#c1c6d7'
  on-secondary-fixed: '#161c28'
  on-secondary-fixed-variant: '#414755'
  tertiary-fixed: '#dbe1ff'
  tertiary-fixed-dim: '#b4c5ff'
  on-tertiary-fixed: '#00174b'
  on-tertiary-fixed-variant: '#003ea8'
  background: '#1e100a'
  on-background: '#fadcd2'
  surface-variant: '#43312a'
typography:
  display-lg:
    fontFamily: Orbitron
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: 0.05em
  headline-xl:
    fontFamily: Orbitron
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Orbitron
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Orbitron
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  button-text:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '700'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  glass-padding: 32px
---

## Brand & Style
The design system for the Vengai Studios website is built on a "Cinematic Frost" aesthetic—a sophisticated blend of high-end motion graphics culture and modern Glassmorphism. The brand personality is innovative, precise, and tech-forward, aimed at high-growth SaaS brands looking for premium storytelling.

The visual style utilizes a deep, immersive background to create a "dark room" feel, allowing vibrant orange accents to pop with energy. "Frosty glass" surfaces act as the primary interface layer, providing depth and a sense of high-fidelity craftsmanship. The emotional response is one of trust in technical mastery and excitement for creative possibilities.

## Colors
The palette is dominated by **Midnight Navy (#0B111D)**, serving as the canvas for the entire experience. This deep base is critical for the glassmorphism effects to remain legible and luminous.

- **Primary Accent:** Vibrant Orange (#FF5A00) is used sparingly for high-priority calls to action, focus states, and key brand highlights.
- **Support Blue:** A tech-oriented Blue (#2563EB) is used for secondary interactive elements and brand iconography.
- **Glass System:** The UI relies on a white-tinted translucent layer with 8-12% opacity. Background blur is set at a heavy 20px to 30px to ensure text readability over dynamic background content.

## Typography
This design system pairs the geometric, sci-fi aesthetic of **Orbitron** for headings with the extreme legibility of **Inter** for functional text. 

Headlines should always use a wide letter-spacing to emphasize the cinematic, futuristic nature of the studio. Body text is kept clean and neutral to balance the expressive nature of the display type. Use bold weights of Inter for buttons and UI labels to maintain a professional, sturdy feel within the soft glass containers.

## Layout & Spacing
The layout uses a **12-column fluid grid** for desktop and a **4-column grid** for mobile. A generous 8px baseline grid ensures consistent vertical rhythm.

- **Content Blocks:** Large glass panels should have a minimum of 32px internal padding to allow the frosted effect to breathe around the content.
- **Section Spacing:** Vertical gaps between major sections are set to 120px-160px on desktop to create a premium, editorial feel with significant whitespace.
- **Safe Zones:** Content is centered with a max-width of 1280px to prevent excessive line lengths on ultra-wide monitors.

## Elevation & Depth
Depth is created exclusively through **Backdrop Blurs** and **Stacked Translucency** rather than traditional drop shadows.

1.  **Base Layer:** The Deep Navy background.
2.  **Surface Layer (Level 1):** Large panels with `backdrop-filter: blur(20px)` and a subtle `1px` solid border (`rgba(255,255,255,0.1)`).
3.  **Interactive Layer (Level 2):** Hovered states or modals use a slightly higher opacity (15%) and a brighter inner glow or border to indicate focus.
4.  **Floating Elements:** Small decorative elements or tooltips use `blur(10px)` and a thin orange stroke for high-contrast visibility.

## Shapes
The design system utilizes **Rounded (0.5rem)** corners as the standard for all interactive elements, balancing the sharp, technical lines of the Orbitron font with approachable, modern UI containers. 

Large glass panels should use `rounded-xl` (1.5rem) to emphasize the "fluid" and "soft" glass aesthetic, while buttons and input fields stick to the standard 0.5rem (8px) for a more precise, tool-like appearance.

## Components

### Buttons
- **Primary:** Solid Vibrant Orange (#FF5A00) with bold Inter text in White or Deep Navy. 8px corner radius.
- **Glass/Ghost:** Frosted glass background, white border, and white text. Subtle orange underline or glow on hover.

### Glass Cards
- Used for testimonials, team profiles, and service descriptions. 
- Must include a `1px` top-weighted border to simulate a light catch on the edge of the glass.
- Internal text should maintain a high contrast ratio against the blurred background.

### Input Fields
- Dark, semi-transparent backgrounds (`rgba(0,0,0,0.2)`).
- 1px border that glows Vibrant Orange when focused.
- Placeholder text in a muted grey-blue.

### Navigation Header
- A fixed-position "Floating Glass" bar.
- Uses `backdrop-filter: blur(30px)` and sits 24px from the top of the viewport with a width of 90%.

### Video Wrappers
- Cinematic motion content should be encased in a glass frame with a "Play" icon using the Vibrant Orange accent color.