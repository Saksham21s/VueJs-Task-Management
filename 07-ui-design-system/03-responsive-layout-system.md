# Responsive Layout System

## The Problem Responsive Design Solves

Mobile devices come in a bewildering variety of screen sizes. An iPhone SE has a 4.7-inch display. A Samsung Galaxy S24 Ultra has a 6.8-inch display. An iPad has a 12.9-inch display. Content designed for one size looks wrong on another.

Responsive design is not about making things fit -- it is about making things feel intentional at every size. A button should look equally proportioned whether it is on a small phone or a large tablet.

```mermaid
flowchart TD
    subgraph DEVICES["Device Diversity"]
        PHONE_SM[Small Phone<br/>320px wide]
        PHONE_LG[Large Phone<br/>428px wide]
        TABLET[Tablet<br/>1024px wide]
    end

    subgraph PROBLEM["The Problem"]
        STATIC[Static layout] --> WRONG_SM[Too big on small screen]
        STATIC --> WRONG_LG[Too small on large screen]
    end

    subgraph SOLUTION["Responsive Solution"]
        SCALING[Scaling Functions] --> PROPORTIONAL[Proportional sizing]
        SAFE_AREA[Safe Area Insets] --> NO_CLIP[Content not clipped by notches]
        FLEX[Flexible Layouts] --> ADAPT[Content adapts to available space]
    end

    DEVICES --> PROBLEM
    DEVICES --> SOLUTION
```

## Responsive vs. Adaptive Design

These two terms are often confused. They solve the same problem in different ways:

- **Responsive Design**: The same layout flexes and scales to fit different screen sizes. Elements reflow, resize, and reposition fluidly. This is what the application uses.

- **Adaptive Design**: Different layouts are designed for specific screen size breakpoints. A phone gets a single-column layout, a tablet gets a multi-column layout. The layout "snaps" between breakpoints.

The application uses a responsive approach with scaling functions. This is the right choice for a social media application where content density is important and the user's primary device is a phone. Adaptive design makes more sense for content-heavy applications like dashboards where different information density is appropriate at different screen sizes.

## The Scaling Function Philosophy

The application uses three scaling functions: `s()` for horizontal scaling, `vs()` for vertical scaling, and `ms()` for font scaling. These functions take a base pixel value and scale it proportionally to the device's screen size.

```mermaid
flowchart LR
    subgraph INPUT["Design Input"]
        A[Design specifies 16px spacing]
    end

    subgraph SCALING["Scaling Calculation"]
        B[Device: iPhone SE = 320px wide]
        C[Base device: iPhone 14 = 390px wide]
        D[Scale factor: 320 / 390 = 0.82]
        E[Final spacing: 16 * 0.82 = 13px]
    end

    subgraph RESULT["Result"]
        F[Proportionally smaller on small device]
        G[Proportionally correct on all devices]
    end

    A --> B
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
```

The reason developers do not just use percentages or CSS-like `flex` values is that React Native's layout system needs explicit pixel values for many properties (borders, shadows, padding, margins). Scaling functions bridge the gap between design intent and device reality.

## Safe Area Handling: Beyond Simple Padding

Modern phones have notches, status bars, gesture areas, and camera cutouts. Content that appears behind these areas looks broken. The safe area system handles this by providing insets that account for the device's specific hardware.

```mermaid
flowchart TD
    subgraph DEVICE["Physical Device"]
        NOTCH[Notch / Dynamic Island]
        STATUSBAR[Status bar area]
        HOMEIND[Home indicator / gesture bar]
        SAFE[Safe content area]
    end

    subgraph LAYER["Application Layer"]
        PROVIDER[SafeAreaProvider - detects device geometry]
        WRAPPER[ScreenWrapper - applies insets]
        CONTENT[Content renders in safe area]
    end

    NOTCH --> PROVIDER
    STATUSBAR --> PROVIDER
    HOMEIND --> PROVIDER
    PROVIDER --> WRAPPER
    WRAPPER --> CONTENT
```

The `SafeAreaProvider` at the root of the application reads the device's geometry and provides insets to all child components. The `ScreenWrapper` applies these insets consistently, so every screen automatically adapts to the device's hardware without manual adjustments.

## From the Designer's Perspective

For non-technical readers, responsive design is about honoring the designer's intent. When a designer specifies 16px spacing between elements, they have thought about how that spacing affects visual hierarchy, readability, and overall feel. Responsive design ensures that the same visual relationships are maintained across devices -- nothing looks stretched, cramped, or lost.

## Related Documents

- For design tokens: [Design Tokens](./01-design-tokens.md)
- For component library: [Component Library](./02-component-library.md)
- For the SafeAreaProvider setup: [Provider Composition](../01-architecture/03-provider-composition.md)
