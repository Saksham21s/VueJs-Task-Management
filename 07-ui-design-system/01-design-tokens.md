# Design Tokens

## Token Architecture

Design tokens are the foundation of the visual language. All visual properties -- colors, typography, spacing, radii, shadows, gradients -- are defined in a single `tokens.js` file and imported wherever needed. This approach ensures visual consistency across the entire application.

```mermaid
flowchart TD
    TOKENS[styles/tokens.js] --> COLORS[Colors]
    TOKENS --> TYPO[Typography]
    TOKENS --> SPACING[Spacing]
    TOKENS --> RADII[Radii]
    TOKENS --> SHADOWS[Shadows]
    TOKENS --> GRADIENTS[Gradients]

    COLORS --> COMPONENT[Component Styles]
    TYPO --> COMPONENT
    SPACING --> COMPONENT
    RADII --> COMPONENT
    SHADOWS --> COMPONENT
    GRADIENTS --> COMPONENT
```

## Color System

```typescript
export const colors = {
  // Brand Colors (example values — replace with your brand)
  primary: '#BRAND_PRIMARY',
  primaryLight: 'rgba(BRAND_PRIMARY_RGB, 0.1)',
  secondary: '#BRAND_SECONDARY',
  accent: '#BRAND_ACCENT',
  blue: '#ACCENT_BLUE',
  blueLight: 'rgba(ACCENT_BLUE_RGB, 0.1)',
  navy: '#TEXT_DARK',

  // Text Colors
  heading: '#TEXT_DARK',
  body: '#TEXT_MEDIUM',
  subtext: '#TEXT_SUBTLE',
  muted: '#TEXT_MUTED',
  placeholder: '#TEXT_PLACEHOLDER',

  // Surface Colors
  background: '#BG_LIGHT',
  white: '#FFFFFF',
  surface: '#SURFACE_WHITE',
  surfaceAlt: '#SURFACE_ALT',
  divider: '#DIVIDER_LIGHT',
  border: '#BORDER_COLOR',
  inputBorder: '#INPUT_BORDER',

  // Semantic Colors
  error: '#ERROR_RED',
  success: '#SUCCESS_GREEN',
  warning: '#WARNING_ORANGE',
  info: '#INFO_BLUE',

  // Misc
  overlay: 'rgba(OVERLAY_RGB, OVERLAY_OPACITY)',
};
```

## Typography

```typescript
export const fonts = {
  bold: 'PrimaryFont-Bold',
  semiBold: 'PrimaryFont-SemiBold',
  medium: 'PrimaryFont-Medium',
  regular: 'PrimaryFont-Regular',
  secondaryBold: 'SecondaryFont-Bold',
  secondarySemiBold: 'SecondaryFont-SemiBold',
};
```

## Spacing Scale

| Token | Value (scaled) | Usage |
|-------|---------------|-------|
| xs | 4px | Minimal spacing between elements |
| sm | 8px | Compact spacing |
| md | 16px | Default spacing |
| lg | 24px | Section spacing |
| xl | 32px | Large section spacing |
| xxl | 40px | Page-level spacing |

## Shadows and Gradients

```typescript
export const shadows = {
  card: { shadowColor: '#000', shadowOffset: { width: 0, height: 4 },
          shadowOpacity: 0.1, shadowRadius: 10, elevation: 4 },
  modal: { shadowColor: '#000', shadowOffset: { width: 0, height: 10 },
           shadowOpacity: 0.1, shadowRadius: 20, elevation: 10 },
};

export const gradients = {
  primary: ['#GRADIENT_START', '#GRADIENT_END'],
  google: ['#GOOGLE_START', '#GOOGLE_END'],
  blue: ['#BLUE_START', '#BLUE_END'],
};
```

## Related Documents

- For component library: [Component Library](./02-component-library.md)
- For responsive layout: [Responsive Layout](./03-responsive-layout-system.md)
- For skeleton loading: [Skeleton Loading](./04-skeleton-loading.md)
