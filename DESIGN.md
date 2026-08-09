---
name: Serene Precision
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#3f4949'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#6f7979'
  outline-variant: '#bec8c8'
  surface-tint: '#15696c'
  primary: '#106669'
  on-primary: '#ffffff'
  primary-container: '#347f82'
  on-primary-container: '#f2ffff'
  inverse-primary: '#8ad3d6'
  secondary: '#6b5c4c'
  on-secondary: '#ffffff'
  secondary-container: '#f4dfcb'
  on-secondary-container: '#716252'
  tertiary: '#5d5c5a'
  on-tertiary: '#ffffff'
  tertiary-container: '#757472'
  on-tertiary-container: '#f9ffec'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a6eff2'
  primary-fixed-dim: '#8ad3d6'
  on-primary-fixed: '#002021'
  on-primary-fixed-variant: '#004f52'
  secondary-fixed: '#f4dfcb'
  secondary-fixed-dim: '#d7c3b0'
  on-secondary-fixed: '#241a0e'
  on-secondary-fixed-variant: '#524436'
  tertiary-fixed: '#e5e2df'
  tertiary-fixed-dim: '#c8c6c3'
  on-tertiary-fixed: '#1c1c1a'
  on-tertiary-fixed-variant: '#474745'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '300'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '300'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
    letterSpacing: 0.05em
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
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  button:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base-unit: 8px
  section-padding: 80px
  container-max: 1200px
  gutter: 24px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is anchored in a **Minimalist** and **Tactile** aesthetic tailored for a high-end spa environment. The brand personality is serene, clinical, and sophisticated, aiming to evoke a sense of professional hygiene and artistic precision. 

The visual narrative prioritizes "breathing room" through expansive whitespace, mirroring the mental clarity found in a luxury spa. It avoids clutter to ensure the primary user goal—booking an appointment—remains the focal point. The interface uses thin, architectural lines and subtle depth to guide the eye without overwhelming the senses.

## Colors

The palette is rooted in a "Hygienic Chic" philosophy.
- **Soft Turquoise (#4D9699):** The primary signature color, representing cleanliness and calm. Used for primary actions and essential highlights.
- **Nude Beige (#D9C5B2):** A warm, human element that grounds the design, used for secondary surfaces and sophisticated accents.
- **Off-White (#F9F6F3):** The base canvas color, chosen over pure white to reduce eye strain and provide a softer, premium feel.
- **Deep Charcoal (#2D2D2D):** Used for typography to ensure high legibility while maintaining a softer contrast than pure black.

## Typography

This design system utilizes a dual-typeface strategy to balance editorial elegance with functional clarity. 

**Montserrat** is used for headlines and branding elements. It should be typeset with generous letter-spacing in uppercase for labels or tight, light weights for large displays to emphasize its geometric purity. 

**Inter** handles all body copy and UI-heavy elements. Its neutral, systematic nature ensures that service descriptions and booking forms remain highly legible and professional. Always prioritize line height (1.6) for body text to maintain the "airy" feel of the brand.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop (12 columns) and a fluid model on mobile. 

A "Breath-First" spacing rhythm is applied. Vertical margins between sections should be aggressive (80px+) to prevent the user from feeling rushed. Elements within a card or service item should use the `stack-md` unit to ensure individual items are clearly demarcated without the need for heavy borders. On mobile, margins reduce to 20px, but the "stack" spacing remains consistent to preserve readability.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**. 

- **Surface Levels:** The base background is the Tertiary color. Elements like cards or booking containers use a pure white surface to "lift" them.
- **Shadows:** Use extremely soft, high-diffusion shadows (Blur: 30px, Opacity: 4%) with a slight tint of the Primary color to simulate natural, soft spa lighting. 
- **Thin Lines:** Use 1px strokes in the Secondary color (Nude Beige) for dividers and subtle borders. Avoid heavy black lines; the goal is to define space through color shifts and light shadows rather than rigid containment.

## Shapes

The shape language is **Soft**. 

Edges are gently rounded (0.25rem) to remove the "sharpness" of a digital interface, making it feel more approachable and organic, like a smoothed stone or a polished nail. Large components like service image containers or booking modals use `rounded-lg` (0.5rem) to emphasize comfort.

## Components

- **Primary Button:** Solid Soft Turquoise background, white text, uppercase Montserrat. No shadow on idle; subtle lift on hover.
- **Secondary Button:** Ghost style with 1px Nude Beige border and Deep Charcoal text.
- **Service Cards:** Pure white background, `rounded-lg` corners, and a soft ambient shadow. Typography within cards should be center-aligned to evoke a boutique feel.
- **Input Fields:** Minimalist design with only a bottom border (1px) in Nude Beige. On focus, the border transitions to Soft Turquoise. Labels are always `label-caps`.
- **Chips/Selectors:** Used for time-slot selection. Unselected: Off-white background with beige border. Selected: Soft Turquoise background with white text.
- **Booking Progress Bar:** A thin 2px line at the top of the container that fills with Turquoise as the user completes steps, keeping the "thin line" aesthetic consistent.