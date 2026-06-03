---
name: Kinetic Syntax
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#1f1f21'
  surface-container-high: '#2a2a2b'
  surface-container-highest: '#353436'
  on-surface: '#e4e2e4'
  on-surface-variant: '#c6c6cd'
  inverse-surface: '#e4e2e4'
  inverse-on-surface: '#303032'
  outline: '#909097'
  outline-variant: '#45464d'
  surface-tint: '#bec6e0'
  primary: '#bec6e0'
  on-primary: '#283044'
  primary-container: '#0f172a'
  on-primary-container: '#798098'
  inverse-primary: '#565e74'
  secondary: '#c3c0ff'
  on-secondary: '#1f00a4'
  secondary-container: '#3a2dc2'
  on-secondary-container: '#b4b0ff'
  tertiary: '#dec29a'
  on-tertiary: '#3e2d11'
  tertiary-container: '#231500'
  on-tertiary-container: '#957d5a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#e3dfff'
  secondary-fixed-dim: '#c3c0ff'
  on-secondary-fixed: '#100069'
  on-secondary-fixed-variant: '#372abf'
  tertiary-fixed: '#fcdeb5'
  tertiary-fixed-dim: '#dec29a'
  on-tertiary-fixed: '#271901'
  on-tertiary-fixed-variant: '#574425'
  background: '#131315'
  on-background: '#e4e2e4'
  surface-variant: '#353436'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  code-block:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style
The design system is engineered for a high-performance backend education platform. The brand personality is rooted in technical authority and modern innovation, targeting developers who value precision and clarity. 

The visual direction utilizes a **Corporate Modern** foundation infused with **Glassmorphism** and **High-Tech** accents. The interface prioritizes deep focus through high-contrast typography and structured information density. Subtle micro-animations should be used to denote system status and progress, while frosted glass effects provide depth in complex navigation structures. The overall aesthetic should feel like a premium Integrated Development Environment (IDE) translated into a functional learning interface.

## Colors
The color strategy leverages a "Deep Tech" palette designed for long-duration focus sessions. 

- **Primary:** The core background is a deep navy (#0F172A), providing a low-strain environment for coding.
- **Secondary:** Royal Blue and Indigo gradients are reserved for primary actions, progress indicators, and "active" learning states.
- **Accents:** Cyan and Electric Purple are used sparingly for syntax highlighting, success states, and innovative "power-user" features.
- **Neutral/Surface:** In dark mode, surfaces utilize varied slates to create hierarchy. In light mode, the system transitions to high-utility whites and cool greys to maintain the professional, academic feel.

## Typography
Typography is split between two distinct roles: **Inter** handles all UI instruction, navigation, and long-form reading to ensure maximum legibility and a modern, professional tone. **JetBrains Mono** is utilized for code blocks, technical metadata, and "system-level" labels to reinforce the backend engineering context.

Headlines should use tighter letter spacing and heavier weights to establish a strong hierarchy. Code blocks must maintain a 1.5x line-height ratio to ensure nested logic remains readable during complex tutorials.

## Layout & Spacing
The layout follows a **Fluid Grid** system based on an 8px square rhythm. For desktop views, a 12-column grid with 24px gutters is standard. 

- **Desktop (1280px+):** Content is centered with 48px side margins. 
- **Tablet (768px - 1279px):** Margins reduce to 32px; sidebars collapse into drawers to prioritize the learning workspace.
- **Mobile (<767px):** Single column with 16px margins. 

The "Workspace" layout (lesson + code editor) uses a split-pane approach where the ratio can be adjusted by the user, mimicking modern IDE behaviors.

## Elevation & Depth
Visual hierarchy is established using **Tonal Layers** combined with **Glassmorphism**.

1.  **Level 0 (Base):** Primary background (#0F172A).
2.  **Level 1 (Cards/Sidebar):** Surface-dark (#1E293B) with a subtle 1px border (opacity 10% white).
3.  **Level 2 (Modals/Popovers):** Semi-transparent surfaces with a 12px backdrop blur and a thin, vibrant gradient border (Indigo to Purple) to signify focus.

Shadows are "Ambient"—diffused, large radius (24px+), and tinted with the primary navy color to avoid a "dirty" look on dark backgrounds.

## Shapes
The shape language is **Rounded**, striking a balance between the organic feel of modern SaaS and the structural rigidity of technical tools. 

- Standard components (buttons, inputs) use a 0.5rem (8px) radius.
- Large containers and educational cards use 1rem (16px) to create a soft, approachable frame for complex technical data.
- Small indicators (tags, badges) use a full pill-shape for immediate visual distinction from buttons.

## Components

- **Buttons:** Primary buttons feature a subtle Royal Blue to Indigo gradient with a 1px inner glow on the top edge. Hover states should increase the glow intensity.
- **Syntax Cards:** Educational content cards utilize a glassmorphic header and a dark slate body. Footers should contain "Study Track" metadata in JetBrains Mono.
- **Code Blocks:** High-contrast background (#010409) with a language-specific icon in the top right. Syntax highlighting follows a customized "One Dark" or "Dracula" inspired theme using Cyan and Purple accents.
- **Progress Trackers:** Vertical "Steppers" use Indigo lines and Cyan glowing nodes to represent completed modules.
- **Inputs:** Dark fields with a 1px border that glows Cyan upon focus. Use monospaced font for inputs requiring variable names or code snippets.
- **Chips:** Small, low-profile badges for tagging technologies (e.g., "Node.js", "Rust") using semi-transparent backgrounds of the accent colors.