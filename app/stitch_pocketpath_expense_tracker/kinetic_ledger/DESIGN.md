---
name: Kinetic Ledger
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
  on-surface-variant: '#404752'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#707883'
  outline-variant: '#bfc7d4'
  surface-tint: '#0061a4'
  primary: '#0061a4'
  on-primary: '#ffffff'
  primary-container: '#2196f3'
  on-primary-container: '#002c4f'
  inverse-primary: '#9ecaff'
  secondary: '#006e1c'
  on-secondary: '#ffffff'
  secondary-container: '#91f78e'
  on-secondary-container: '#00731e'
  tertiary: '#bb1614'
  on-tertiary: '#ffffff'
  tertiary-container: '#ff5748'
  on-tertiary-container: '#5e0002'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d1e4ff'
  primary-fixed-dim: '#9ecaff'
  on-primary-fixed: '#001d36'
  on-primary-fixed-variant: '#00497d'
  secondary-fixed: '#94f990'
  secondary-fixed-dim: '#78dc77'
  on-secondary-fixed: '#002204'
  on-secondary-fixed-variant: '#005313'
  tertiary-fixed: '#ffdad5'
  tertiary-fixed-dim: '#ffb4a9'
  on-tertiary-fixed: '#410001'
  on-tertiary-fixed-variant: '#930005'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  title-lg:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1px
  label-md:
    fontFamily: Inter
    fontSize: 11px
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
  unit: 8px
  container-padding: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style

The design system is engineered for a premium yet accessible expense tracking experience tailored for students and young professionals. The aesthetic bridges the functional rigors of financial management with the approachable, fluid motion of modern Android experiences.

The style is a refined interpretation of **Modern Material 3 (M3)**, utilizing high-clarity surfaces, ample whitespace, and a "Soft-Tech" approach. It draws inspiration from the utility of Google Wallet and the premium, high-fidelity finish of CRED. The UI should evoke a sense of organized calm, financial control, and modern efficiency through subtle depth and purposeful color application.

## Colors

The palette is anchored by a vibrant **Primary Blue (#2196F3)**, used for core actions and navigation. To ensure immediate cognitive recognition of financial health, a strict semantic logic is applied: **Income Green (#4CAF50)** for deposits and positive balances, and **Expense Red (#F44336)** for withdrawals and over-budget warnings.

The background remains a crisp white, while secondary surfaces use a soft, cool-toned neutral to create clear containment without heavy borders. Gradients should be used sparingly, primarily as soft "glow" overlays behind primary balance cards to provide a premium, depth-rich feel.

## Typography

The design system utilizes **Inter** for its exceptional legibility and modern, systematic appearance on high-density mobile displays. 

Large display sizes for currency amounts use a bold weight with slightly tightened letter spacing to create a professional "fintech" impact. Headlines follow a clear hierarchy to guide the student through complex spending data. Body text remains generous in line height to ensure readability during quick glance-and-go interactions. All numeric data should utilize tabular figures if available to ensure alignment in transaction lists.

## Layout & Spacing

This design system adheres to a strict **8dp grid system** to maintain rhythmic consistency across the Android ecosystem. 

- **Margins:** Standard mobile views use a 24dp side margin to give content "room to breathe," enhancing the premium feel.
- **Gutters:** 16dp spacing between cards and primary list items.
- **Safe Areas:** Adherence to Android’s system bars and gesture navigation areas is mandatory. 
- **Structure:** Content is organized into clear vertical stacks. Horizontal scrolling is reserved for "Card Swiping" (e.g., switching between different bank accounts or monthly summaries) to mimic the physical gesture of browsing a wallet.

## Elevation & Depth

In alignment with Material 3, elevation is conveyed through **Tonal Layers** rather than heavy shadows. 

The primary canvas is Level 0 (White). Main interactive cards reside on Level 1, utilizing a subtle 10% opacity Primary Blue shadow with a high blur radius (16px - 24px) to create a "floating" effect. Modals and Bottom Sheets utilize Level 2 elevation with a backdrop dim of 40% to focus the user's attention. Surface tinting is used sparingly to indicate active states or grouped content.

## Shapes

The shape language is characterized by **large, friendly radii** that signal an approachable, student-centric brand. 

Main container cards and balance displays use a significant **24dp corner radius** to create a soft, modern silhouette. Secondary elements like input fields and smaller buttons use a **12dp - 16dp radius**. This high degree of roundedness removes the "institutional" feel of traditional banking, replacing it with a tactile, contemporary aesthetic.

## Components

### Buttons
Primary actions use a "Filled" style with the Primary Blue. Secondary actions (like "Add Note") use "Tonal" buttons (light blue background). Buttons should have a minimum height of 56dp for touch accessibility.

### Cards
Cards are the primary organizational unit. They feature a subtle 1px inner border (stroke) at 5% opacity to define edges against the white background. The "Total Balance" card should feature a soft diagonal gradient from Primary Blue to a slightly darker shade.

### Input Fields
Utilize the Material 3 "Filled" text field style with 16dp top-corner rounding. The active state is indicated by a 2dp bottom stroke in Primary Blue.

### Chips
Used for transaction categories (e.g., Food, Rent, Entertainment). Chips are pill-shaped with an 8dp height and 12px font size. When selected, they take on a light tonal version of the category color.

### Transaction Lists
Items are separated by whitespace rather than dividers. Each entry features a 48dp circular icon container for the category, providing a high-contrast visual anchor for the eyes.

### Bottom Sheets
The primary method for adding new expenses. They feature a "Handle Bar" at the top and 28dp top-corner rounding to emphasize the layered architecture.