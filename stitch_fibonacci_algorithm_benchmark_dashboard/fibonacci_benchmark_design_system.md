---
name: "Fibonacci Benchmark"
description: "A clean, modern fintech-inspired analytics design system pairing crisp white surfaces and a dark charcoal frame with soft pastel data blocks."
---

## Overview

Fibonacci Benchmark translates algorithmic performance comparison and seasonal tourism data into a calm, approachable analytics workspace. Inspired by modern fintech dashboards, it pairs a very light blue canvas and a dark charcoal navigation frame with a crisp white primary panel, generous corner radii, and soft pastel metric cards (lavender, mint, cream-yellow, and sky blue).

The visual tone is confident, legible, and uncluttered—letting smooth curves, clear tabular numbers, and subtle semantic badges carry the story without visual noise.

## Colors

The palette balances a cool light-blue outer canvas and deep charcoal navigation frame against pure white content surfaces and soft pastel data containers. Semantic status hues (green for faster/optimal results, soft red for slower/exponential cost) are reserved strictly for data meaning.

- **Primary & Pill Actions:** Deep slate-blue (`primary`) for high-contrast text actions and soft sky-blue (`pill-blue`) with dark navy ink (`on-pill-blue`) for primary pill buttons.
- **Pastel Metric Containers:** `pastel-blue`, `pastel-lavender`, `pastel-mint`, and `pastel-cream` distinguish algorithm cards and chart series at a glance.
- **Dark Frame & Promo Surface:** `frame-dark` anchors the outer shell, left navigation rail, and educational callout card.

```yaml
colors:
  page-bg: "#E9F2FC"
  frame-dark: "#1D202A"
  on-frame-dark: "#FFFFFF"
  frame-dark-muted: "#9CA3AF"
  pill-blue: "#C2E2FF"
  on-pill-blue: "#0E294B"
  pastel-blue: "#E6F2FF"
  on-pastel-blue: "#132944"
  pastel-lavender: "#ECE7FF"
  on-pastel-lavender: "#201A3D"
  pastel-mint: "#DCF5E8"
  on-pastel-mint: "#113322"
  pastel-cream: "#FEF3D6"
  on-pastel-cream: "#382C10"
  series-iterative: "#7C6CE6"
  series-recursive: "#166534"
  series-tourism: "#D99B26"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#0058BE"
    on-primary: "#FFFFFF"
    primary-container: "#2170E4"
    on-primary-container: "#FEFCFF"
    secondary: "#495E8A"
    on-secondary: "#FFFFFF"
    secondary-container: "#B6CCFF"
    on-secondary-container: "#405682"
    tertiary: "#924700"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#B75B00"
    on-tertiary-container: "#FFFBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#191B23"
    surface: "#F9F9FF"
    surface-dim: "#D8D9E3"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F5FA"
    surface-container: "#ECEDF7"
    surface-container-high: "#E6E7F2"
    surface-container-highest: "#E1E2EC"
    on-surface: "#191B23"
    surface-variant: "#DEE2F2"
    on-surface-variant: "#4F5666"
    outline: "#727785"
    outline-variant: "#E2E6F0"
    inverse-surface: "#2E3038"
    inverse-on-surface: "#EFF0FA"
    inverse-primary: "#ADC6FF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#ADC6FF"
    on-primary: "#002E6A"
    primary-container: "#4D8EFF"
    on-primary-container: "#001C46"
    secondary: "#B1C6F9"
    on-secondary: "#182F59"
    secondary-container: "#304671"
    on-secondary-container: "#9FB5E7"
    tertiary: "#FFB786"
    on-tertiary: "#502400"
    tertiary-container: "#DF7412"
    on-tertiary-container: "#351600"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#10131A"
    on-background: "#E1E2EC"
    surface: "#10131A"
    surface-dim: "#10131A"
    surface-bright: "#363941"
    surface-container-lowest: "#0B0E15"
    surface-container-low: "#191B23"
    surface-container: "#1D2027"
    surface-container-high: "#272A31"
    surface-container-highest: "#32353C"
    on-surface: "#E1E2EC"
    surface-variant: "#424754"
    on-surface-variant: "#C2C6D6"
    outline: "#8C909F"
    outline-variant: "#424754"
    inverse-surface: "#E1E2EC"
    inverse-on-surface: "#2E3038"
    inverse-primary: "#005AC2"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Geometric sans-serif headings in **Plus Jakarta Sans** establish crisp fintech authority, paired with **Instrument Sans** for clean, legible UI labels and **Source Code Pro** for algorithmic complexity notations and tabular benchmark timings.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop dashboard targets a 1440px viewport with a dark outer frame (`frame-dark`) enclosing a narrow icon-only left sidebar (76px) and a spacious white main panel. A 12-column CSS Grid with 24px gutters structures the asymmetric top row (4/8 split for controls vs. three stat cards), equal 6/6 middle chart row, and 8/4 bottom row (comparison table vs. dark insight card).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 28px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on tonal contrast and large-radius surface blocks rather than heavy drop shadows. Pastel cards sit directly on the crisp white panel with zero border clutter, while floating elements such as chart hover tooltips and the outer dark frame use soft, diffused ambient shadows (`0 12px 32px rgba(17, 24, 39, 0.08)`).

## Shapes

Generous, friendly corner radii define the fintech aesthetic: 28px on the outer frame and main white panel, 20–24px on dashboard cards, 12–16px on icon tiles and inputs, and full pill radii (`9999px`) on action buttons, segmented controls, and preset chips.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  2xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel crisp and immediate. Button hovers, chip selections, and segmented tab switches settle within 150ms, while chart series transitions and tooltip appearances ease out smoothly over 220ms. All transitions respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and `color`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is direct, analytical, and free of hype. Headings use sentence case or clean title case (`Run Benchmark`, `Running Time Curve`), numeric timings use `tabular-nums` with consistent `ms` and `x` multipliers, and disclaimers such as `"Illustration of non-linear growth, not a forecast."` are stated plainly.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
