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
  // Brand Colors
  primary: '#D80B8C',
  primaryLight: 'rgba(216, 11, 140, 0.1)',
  secondary: '#49627D',
  accent: '#FCAF17',
  blue: '#2972E2',
  blueLight: 'rgba(41, 114, 226, 0.1)',
  navy: '#0f263d',

  // Text Colors
  heading: '#0f263d',
  body: '#49627D',
  subtext: '#8190C5',
  muted: '#9aabbc',
  placeholder: '#C5CED9',

  // Surface Colors
  background: '#FAFCFD',
  white: '#FFFFFF',
  surface: '#FFFFFF',
  surfaceAlt: '#F4F7FA',
  divider: '#F0F2F5',
  border: '#D7E1F1',
  inputBorder: '#E2E8F0',

  // Semantic Colors
  error: '#FF4D4F',
  success: '#52C41A',
  warning: '#FF7A50',
  info: '#2972E2',

  // Misc
  overlay: 'rgba(15, 38, 61, 0.6)',
};
```

## Typography

```typescript
export const fonts = {
  bold: 'OpenSans-Bold',
  semiBold: 'OpenSans-SemiBold',
  medium: 'OpenSans-Medium',
  regular: 'OpenSans-Regular',
  secondaryBold: 'Raleway-Bold',
  secondarySemiBold: 'Raleway-SemiBold',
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
  primary: ['#D80B8C', '#FCAF17'],
  google: ['#2E5CA2', '#133466'],
  blue: ['#2972E2', '#1558C0'],
};
```

## Related Documents

- For component library: [Component Library](./02-component-library.md)
- For responsive layout: [Responsive Layout](./03-responsive-layout-system.md)
- For skeleton loading: [Skeleton Loading](./04-skeleton-loading.md)
