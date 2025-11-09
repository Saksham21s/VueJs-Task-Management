# Bundle Optimization

## What Bundle Size Means for Users

Every line of code in an application must be downloaded, parsed, and executed before the user can interact with it. The larger the JavaScript bundle, the longer the user waits.

**The real-world cost of a bloated bundle:**

| Connection | 1MB Bundle | 3MB Bundle | 5MB Bundle |
|-----------|------------|------------|------------|
| 5G (100 Mbps) | 0.08s | 0.24s | 0.40s |
| 4G LTE (20 Mbps) | 0.40s | 1.20s | 2.00s |
| 3G (3 Mbps) | 2.67s | 8.00s | 13.33s |
| Slow 3G (400 Kbps) | 20.00s | 60.00s | 100.00s |

The difference between a 1MB bundle and a 3MB bundle on slow 3G is **40 seconds** of waiting. For a user in an area with poor connectivity, that is the difference between using the application and giving up.

Bundle optimization is the practice of reducing the amount of code that must be downloaded, so users can interact with the application faster. Every kilobyte removed from the bundle directly reduces the time-to-interactive.

```mermaid
flowchart LR
    subgraph SOURCE["Source Code"]
        A[Your Code]
        B[Third-party Libraries]
        C[Assets: Fonts, SVGs, Images]
    end

    subgraph BUILD["Build Process"]
        D[Bundler - Metro]
        E[Tree Shaking - removes unused code]
        F[Minification - shortens variable names]
        G[Asset Optimization]
    end

    subgraph DELIVERY["What User Downloads"]
        H[Optimized bundle<br/>Smaller = Faster load]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> H
    C --> G
    G --> H
```

## Tree Shaking: Removing What Is Not Used

When a developer imports a library, they rarely use every function the library provides. Tree shaking is the build process of analyzing the code, determining which exports are actually used, and removing the rest from the final bundle.

```mermaid
flowchart TD
    subgraph BEFORE["Before Tree Shaking"]
        FULL_LIB[Full library bundled<br/>e.g., lodash = 500KB]
        UNUSED[80% of code is unused]
    end

    subgraph SHAKE["Tree Shaking Process"]
        ANALYZE[Build tool analyzes imports]
        MARK[Marks used exports]
        REMOVE[Removes unused exports]
    end

    subgraph AFTER["After Tree Shaking"]
        OPT_BUNDLE[Only used code included<br/>e.g., only 2 functions = 20KB]
        RESULT[96% smaller bundle]
    end

    BEFORE --> ANALYZE
    ANALYZE --> MARK
    MARK --> REMOVE
    REMOVE --> AFTER
```

The SVG transformer (`react-native-svg-transformer`) in the application is a form of tree shaking for icons. Instead of bundling an entire icon library (like FontAwesome which is 100KB+), only the specific SVGs used in the application are included. This is the difference between "import everything just in case" and "import only what is actually displayed."

## Font Loading: A Blocking Resource

Fonts are a unique optimization challenge because they are **blocking resources**. The application chooses to wait for all fonts to load before rendering anything. This decision is intentional.

**Why block on fonts?**

If the app rendered immediately and loaded fonts in the background, users would see text rendered in a system font, then a split-second later the text would "flash" as the custom font loads (Flash of Unstyled Text -- FOUT). This layout shift is visually jarring.

By waiting for fonts to load before rendering, the user sees the final, beautiful typography from the very first frame. The trade-off is a slightly longer initial wait, but the result is a polished, professional appearance.

```
Trade-off: Wait 200ms for fonts -> No layout flash -> Professional appearance
Alternative: Render immediately -> Font flash -> Distracting visual jump
```

## The Optimization Mindset

Bundle optimization is not about making the code smaller for its own sake. It is about respecting the user's time and data plan. Every kilobyte removed from the bundle is a kilobyte that does not need to be downloaded on a cellular connection.

For non-technical readers: imagine walking into a restaurant and being handed a 500-page menu when you only want to order a coffee. You have to scan through 500 pages to find coffee. Bundle optimization is like handing the coffee drinker a one-page menu that only lists drinks. The experience is faster, simpler, and more pleasant.

## Related Documents

- For caching strategy: [Caching Strategy](./01-caching-strategy.md)
- For FlashList: [FlashList Optimization](./02-flash-list-optimization.md)
- For font setup: [Provider Composition](../01-architecture/03-provider-composition.md)
