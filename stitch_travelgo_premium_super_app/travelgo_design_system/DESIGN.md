---
name: TravelGo Design System
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#46464d'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#76767e'
  outline-variant: '#c6c6ce'
  surface-tint: '#575d78'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#141a32'
  on-primary-container: '#7c839f'
  inverse-primary: '#bfc5e4'
  secondary: '#006399'
  on-secondary: '#ffffff'
  secondary-container: '#0da8fd'
  on-secondary-container: '#003a5c'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#002116'
  on-tertiary-container: '#00966f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#bfc5e4'
  on-primary-fixed: '#141a32'
  on-primary-fixed-variant: '#3f465f'
  secondary-fixed: '#cde5ff'
  secondary-fixed-dim: '#94ccff'
  on-secondary-fixed: '#001d32'
  on-secondary-fixed-variant: '#004b74'
  tertiary-fixed: '#54fdc4'
  tertiary-fixed-dim: '#27e0a9'
  on-tertiary-fixed: '#002116'
  on-tertiary-fixed-variant: '#00513b'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: 0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 80px
---

## Brand & Style
The design system is engineered to evoke a sense of world-class reliability, seamless exploration, and premium hospitality. Targeting a discerning traveler who values both efficiency and aesthetic pleasure, the visual narrative balances **Corporate Modernism** with **Glassmorphism**. 

The interface relies on high-quality imagery treated with subtle frosted glass overlays to create a sense of depth and physical presence. This "tactile digital" approach ensures the app feels like a high-end concierge service—organized, transparent, and sophisticated. The emotional response should be one of calm confidence and excitement for the journey ahead.

## Colors
This design system utilizes a high-contrast, sophisticated palette designed for legibility and premium appeal. 
- **Midnight Primary (#0A1128):** Used for deep backgrounds, primary text, and heavy structural elements to provide a grounded, authoritative feel.
- **Sky Blue Accent (#00A6FB):** Applied to primary actions, interactive states, and progress indicators to inject energy and a "clear skies" optimism.
- **Emerald Tertiary (#06D6A0):** Reserved for success states, price advantages, and eco-friendly travel labels.
- **Surface Strategy:** Backgrounds utilize the Soft Neutral (#F8F9FA) in light mode. In dark mode, surfaces transition to a deep charcoal-navy (#121B33). Transparency is a functional color here; "Glass" tokens must maintain a minimum of 70% opacity to ensure AA accessibility for text overlays.

## Typography
The typography system is built on **Inter**, chosen for its exceptional legibility and systematic, neutral character. 
- **Headings:** Utilize generous tracking (letter-spacing) on Display and Headline levels to enhance the "premium" feel. 
- **Weight Strategy:** Headlines use Semi-Bold (600) and Bold (700) to create a clear visual hierarchy against dense photographic backgrounds.
- **Labels:** Small labels use a slight tracking increase and uppercase transform to distinguish metadata from body content.
- **Accessibility:** Never use a font size smaller than 12px. Ensure a contrast ratio of at least 4.5:1 for all body text against its background.

## Layout & Spacing
The spacing philosophy is defined by **generous whitespace**, prioritizing breathability over information density. 
- **Grid:** A 12-column fluid grid for desktop and a 4-column grid for mobile.
- **Rhythm:** An 8px base unit governs all dimensions. Use the `lg` (40px) and `xl` (64px) tokens frequently between major sections to maintain the premium, unhurried atmosphere.
- **Safe Zones:** High-end travel content (villas, flights) should be framed with wide horizontal margins (`margin-desktop`) to focus the user's eye on the center of the experience.

## Elevation & Depth
Elevation in this design system is achieved through a combination of **Ambient Shadows** and **Glassmorphism**.
- **The Glass Layer:** Elevated components (like search modals or booking summaries) use a `backdrop-filter: blur(12px)` and a subtle 1px white border at 10% opacity.
- **Shadows:** Use extremely diffused, multi-layered shadows. A primary "Float" shadow should have a 30px blur with only 4% opacity of the Midnight Primary color.
- **Z-Index Tiers:** 
  - Level 0: Background Surface.
  - Level 1: Standard Cards (Soft shadows).
  - Level 2: Glass Overlays and Navigation Bars (Blurs).
  - Level 3: Modals and Popovers (Deepest shadows).

## Shapes
The shape language is overtly **Rounded**, reinforcing the friendly yet professional tone. 
- **Cards:** Standard cards use a `24px` (3xl equivalent) radius to create a soft, containerized look for travel destinations.
- **Inputs & Buttons:** Maintain a `12px` radius for a modern, tactile feel that isn't fully circular.
- **Containers:** Large page sections or hero image containers should use the `32px` radius on bottom corners to lead the eye downward into the content.

## Components
- **Buttons:** Primary buttons use the `gradient_accent` with a soft drop shadow. Hover states should slightly increase the shadow's spread. Secondary buttons use a glass-style background with a 1px Midnight border.
- **Cards:** Travel cards must feature a high-resolution image as the base. Text should be housed in a bottom-aligned glassmorphic "tray" that blurs the image behind it.
- **Input Fields:** Use a light grey fill (#F1F3F5) with a 1px transparent border that turns Sky Blue on focus. Labels should float above the field in `label-sm` style.
- **Chips:** Small, highly rounded (pill-shaped) elements used for tags like "Refundable" or "Best Value." Use low-opacity fills of the accent colors (e.g., Sky Blue at 10% opacity) with high-contrast text.
- **Booking Bar:** A persistent, glassmorphic bottom bar for mobile, providing immediate access to the "Book Now" primary action regardless of scroll depth.