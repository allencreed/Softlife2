---
name: LoveSoftLife
version: alpha
description: A minimal modern ecommerce store for physical and digital goods
colors:
  primary: "#2D3B2D"
  secondary: "#6B7280"
  tertiary: "#9C7C5A"
  neutral: "#F5F2EE"
  accent: "#C4A77D"
typography:
  h1:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.05em
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  xl: 24px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    rounded: "{rounded.md}"
    padding: 12px 24px
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    border: 1px solid {colors.primary}
    rounded: "{rounded.md}"
    padding: 12px 24px
  button-hover:
    backgroundColor: "#1F2A1F"
    textColor: "#FFFFFF"
  card:
    backgroundColor: "#FFFFFF"
    border: 1px solid #E5E5E5
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  input:
    backgroundColor: "#FFFFFF"
    border: 1px solid #D1D1D1
    rounded: "{rounded.md}"
    padding: 12px 16px
---

## Overview

LoveSoftLife is a minimal modern ecommerce store selling curated physical goods and digital products. The aesthetic is clean, warm, and approachable with earthy tones. The design emphasizes product photography and clear typography over decorative elements.

## Colors

The palette uses earthy, grounded tones that feel natural and sustainable.

- **Primary (#2D3B2D):** Deep forest green — the primary brand color for headers, buttons, and key actions.
- **Secondary (#6B7280):** Muted slate — for body text, descriptions, and supporting UI elements.
- **Tertiary (#9C7C5A):** Warm bronze — for accents, highlights, and secondary actions.
- **Neutral (#F5F2EE):** Warm off-white — the foundation background, softer than pure white.
- **Accent (#C4A77D):** Light gold accent for hover states and special highlights.

## Typography

The typography uses Inter as the primary font for a clean, modern feel.

- **H1:** Large, bold headlines for page titles and hero sections
- **H2:** Section headings and product titles
- **H3:** Subsection headers and card titles
- **Body-lg:** Product descriptions and feature text
- **Body-md:** Standard body text and checkout flows
- **Body-sm:** Captions, metadata, and fine print
- **Label:** Small labels, tags, and uppercase text

## Layout

The layout follows a clean, content-focused approach:

- Max content width: 1200px, centered
- 8px base spacing unit
- 16px card padding for product cards
- 24px grid gaps between products
- Generous whitespace for readability

## Shapes

Minimal rounded corners:

- **sm (4px):** Buttons and small elements
- **md (8px):** Input fields
- **lg (16px):** Cards and containers
- **none (0px):** Images (sharp corners)

## Components

### Buttons

- **Primary:** Deep forest green background with white text — main call-to-action
- **Secondary:** Transparent with border — secondary actions
- **Hover states:** Slightly darker shade

### Cards

Product cards use white background with subtle border, rounded corners for product display.

### Inputs

Clean input fields with subtle borders for forms and search.

## Do's and Don'ts

- Do use the primary color for main calls to action
- Don't mix more than 2 font weights on a single screen
- Do maintain 16px minimum padding inside interactive elements
- Don't use pure black (#000000) — use primary forest green instead
- Do use warm neutral background (#F5F2EE) for page backgrounds
- Don't use heavy shadows — prefer subtle borders