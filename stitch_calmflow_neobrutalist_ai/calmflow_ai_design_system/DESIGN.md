---
name: CalmFlow AI Design System
colors:
  surface: '#fff7f9'
  surface-dim: '#ebd3e4'
  surface-bright: '#fff7f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#ffeff8'
  surface-container: '#ffe7f7'
  surface-container-high: '#fae1f2'
  surface-container-highest: '#f4dcec'
  on-surface: '#251723'
  on-surface-variant: '#564052'
  inverse-surface: '#3b2c38'
  inverse-on-surface: '#ffebf8'
  outline: '#897083'
  outline-variant: '#dcbed4'
  surface-tint: '#a900a9'
  primary: '#a900a9'
  on-primary: '#ffffff'
  primary-container: '#ff00ff'
  on-primary-container: '#510051'
  inverse-primary: '#ffabf3'
  secondary: '#0001c0'
  on-secondary: '#ffffff'
  secondary-container: '#080cff'
  on-secondary-container: '#b6baff'
  tertiary: '#026e00'
  on-tertiary: '#ffffff'
  tertiary-container: '#03a900'
  on-tertiary-container: '#013300'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd7f5'
  primary-fixed-dim: '#ffabf3'
  on-primary-fixed: '#380038'
  on-primary-fixed-variant: '#810081'
  secondary-fixed: '#e0e0ff'
  secondary-fixed-dim: '#bec2ff'
  on-secondary-fixed: '#00006e'
  on-secondary-fixed-variant: '#0000ef'
  tertiary-fixed: '#77ff61'
  tertiary-fixed-dim: '#02e600'
  on-tertiary-fixed: '#002200'
  on-tertiary-fixed-variant: '#015300'
  background: '#fff7f9'
  on-background: '#251723'
  surface-variant: '#f4dcec'
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 120px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 110%
  body-lg:
    fontFamily: Space Mono
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 150%
  body-md:
    fontFamily: Space Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 150%
  label-sm:
    fontFamily: Space Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 100%
spacing:
  unit: 4px
  xs: 8px
  sm: 16px
  md: 32px
  lg: 64px
  xl: 128px
  gutter: 24px
  margin: 32px
---

## Brand & Style

The design system for CalmFlow AI adopts a **Neobrutalist** aesthetic that rejects traditional corporate polish in favor of raw, high-impact honesty. The personality is "Aggressively Organized"—it uses chaotic visual energy to frame a streamlined AI workflow. 

The style is defined by high-contrast intersections, heavy ink-traps, and a total absence of gradients, blurs, or transparency. It prioritizes clarity through extreme structural definition. Visual interest is generated through staggered layouts and "doodly" hand-drawn SVG annotations that contrast against the rigid, 4px-bordered geometric grid.

## Colors

This design system utilizes a "Stark & Toxic" palette. All colors are used at full saturation with zero transparency.

- **Foundational:** Stark White (#FFFFFF) for backgrounds and Jet Black (#000000) for all borders, shadows, and primary text.
- **Actionable:** Vibrant Pink (#FF00FF) and Electric Blue (#0000FF) serve as primary action and interaction colors.
- **Feedback:** Toxic Green (#00FF00) is used for success states and "Go" actions, while Bright Orange (#FFA500) indicates warnings or critical AI insights.

Color application must be flat. Never use gradients. When elements overlap, use alternating high-contrast fills to maintain distinct boundaries.

## Typography

The typography strategy relies on the tension between aggressive display type and technical monospace utility.

- **Headlines:** Use **Space Grotesk**. It should be set tight, bold, and loud. Large display type should use "Massive" sizing to dominate the viewport.
- **Body & Data:** Use **Space Mono**. This reinforces the "AI/Machine" nature of CalmFlow. It provides a clean, rhythmic contrast to the erratic nature of the headlines.
- **Styling:** Headlines should often be set in all-caps or with tight letter-spacing to increase their "block-like" visual weight.

## Layout & Spacing

The layout is built on a **12-column fluid grid** with a hard 4px base unit. 

- **Staggered Placement:** Avoid perfect symmetry. Cards and sections should be slightly offset or staggered (e.g., a 4px or 8px shift) to create a "raw" feel.
- **Rhythm:** Use generous margins (32px+) to allow the heavy borders and shadows room to breathe. 
- **Borders as Spacers:** White space is not just empty; it is often defined by the intersection of 4px black rules.

## Elevation & Depth

In this design system, depth is **physical, not optical**. 

- **Shadows:** Use "Hard Shadows" only. These are solid black (#000000) offsets at a 45-degree angle. 
- **Standard Elevation:** 8px offset (X and Y) with 0px blur.
- **Active/Hover Elevation:** 4px offset with 0px blur (simulating the element being "pressed" into the page).
- **No Blurs:** The use of `box-shadow` blur radii or `backdrop-filter` is strictly prohibited. Depth is achieved through the 4px border and the solid offset block.

## Shapes

The shape language is strictly **geometric and sharp**.

- **Corners:** All containers, buttons, and input fields must have a 0px border-radius. 
- **Borders:** Every UI element (cards, buttons, inputs) requires a 4px solid black border.
- **Accents:** Contrast the rigid rectangles with hand-drawn SVG "doodles." These include squiggly underlines for emphasis, rough-sketched arrows for directional flow, and "X" marks for deletions. These should look like ink on paper.

## Components

### Buttons
- **Primary:** Pink or Blue fill, 4px black border, 8px hard shadow. Text is bold Space Mono.
- **Hover:** The shadow reduces to 4px and the element translates 4px down/right to simulate a physical click.

### Cards
- **Construction:** White or neon fill, 4px black border, 8px hard shadow.
- **Header:** Often separated by a 4px horizontal black line.

### Input Fields
- **Default:** White background, 4px black border, no shadow. 
- **Focus:** Toxic Green background or border, 8px hard shadow. 
- **Placeholder Text:** Space Mono in a dark grey, though pure black is preferred if legibility allows.

### Chips & Tags
- Small rectangular blocks with 2px borders (instead of 4px for scale) and a solid fill color. No shadows for these smaller elements to prevent visual clutter.

### Checkboxes & Radios
- **Checkboxes:** Sharp 0px squares with 4px borders. On check, fill with Toxic Green and a black "X" doodle.
- **Radios:** These are the only exception to the "sharp" rule; they remain circles to ensure user familiarity, but maintain the 4px border and hard shadow.

### Accents
- Use "Doodly" SVG squiggles to highlight key AI-generated text or phrases. Arrows should be used to link staggered cards in a workflow.