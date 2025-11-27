# Problem: Bundle Size Optimization

## The Problem

In early development, the JavaScript bundle size was 8.2MB. This meant that every time the user opened the app (or the app updated via OTA), they had to download 8.2MB of JavaScript before they could see anything.

On a 4G connection, this took 3-4 seconds. On a 3G connection, this took 15-20 seconds. On a slow 3G connection (common in developing markets), this took 40-60 seconds. Users with slow connections would see a blank screen for 30+ seconds and often closed the app before it finished loading.

```
Bundle Size History:
┌──────────────────────────────────────────┐
│  Version 1:  8.2MB  (Initial release)   │
│  Version 2:  5.1MB  (Removed lodash)    │
│  Version 3:  3.8MB  (Tree-shaking)      │
│  Version 4:  2.1MB  (Code splitting)     │
│  Version 5:  1.8MB  (SVG optimization)   │
│  Version 6:  1.4MB  (Final, Hermes)     │
└──────────────────────────────────────────┘
```

## The Bundle Analysis

The first step was understanding what was in the 8.2MB bundle. Running `npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output test.js --assets-dest ./test` and analyzing the output revealed:

| Category | Size | % of Bundle | What Was Included |
|----------|------|-------------|-------------------|
| node_modules (libraries) | 5.8MB | 71% | react-native, expo, community packages |
| Application code | 1.9MB | 23% | Components, hooks, services, screens |
| Transformed assets | 0.5MB | 6% | SVGs converted to components |
| **Total** | **8.2MB** | **100%** | |

## The Solutions Applied

### 1. Remove Unused Libraries

Several large libraries were imported but rarely used:

| Library | Size Removed | Reason |
|---------|-------------|--------|
| `lodash` | 527KB | Replaced with native Array/Map methods |
| `moment` | 324KB | Replaced with `date-fns` (14KB) |
| `axios` | 52KB | Kept (heavily used for API client) |
| Various UI kits | 1.1MB | Replaced with custom components |

Total saved: ~2MB

### 2. Tree Shaking

Webpack/Metro supports tree shaking — removing unused exports from bundled libraries. But it only works with ES module imports (`import { debounce } from 'lodash-es'`), not CommonJS (`const debounce = require('lodash')`).

The fix was to replace CommonJS imports with ES module imports throughout the codebase:

```typescript
// ❌ BAD: Imports entire lodash
import lodash from 'lodash';
lodash.debounce(fn, 300);

// ✅ GOOD: Imports only the debounce function
import debounce from 'lodash/debounce';
// OR: import { debounce } from 'lodash-es';
```

### 3. Remove Inline SVGs

The application had 200+ SVG icons that were being bundled as React Native components. Each SVG was ~1-2KB, but together they added 400KB+ to the bundle.

**Solution**: Use `react-native-svg-transformer` to convert SVGs to components at build time (not runtime), and only include SVGs that are actually used:

```typescript
// Before: All SVGs bundled regardless of use
import Icons from './assets/Icons'; // 400KB of SVGs

// After: Only used SVGs are bundled
import { HeartIcon, CommentIcon, ShareIcon } from './assets/Icons'; // 12KB
```

### 4. Lazy Load Heavy Screens

Some screens (like the full-screen image viewer and video player) are rarely accessed but include heavy libraries:

```typescript
// ❌ BAD: Always imported
import ImageViewerModal from './features/posts/components/ImageViewerModal';
import VideoPlayerModal from './features/posts/components/VideoPlayerModal';

// ✅ GOOD: Lazy loaded
const ImageViewerModal = React.lazy(() =>
  import('./features/posts/components/ImageViewerModal')
);
const VideoPlayerModal = React.lazy(() =>
  import('./features/posts/components/VideoPlayerModal')
);
```

### 5. Enable Hermes

Hermes is a JavaScript engine optimized for React Native. It precompiles JavaScript into bytecode during the build process, reducing the bundle size by 30-35%:

```
Bundle Size Before Hermes: 2.1MB (after other optimizations)
Bundle Size After Hermes:  1.4MB (32% reduction)
```

Enabling Hermes required adding to `metro.config.js`:

```javascript
// metro.config.js
module.exports = {
  // ... other config
  transformer: {
    // ... other transformers
  },
  resolver: {
    // ... other resolvers
  },
};
```

And to `babel.config.js`:

```javascript
module.exports = {
  presets: [
    ['babel-preset-expo', { lazyImports: true }],
  ],
  // ... plugins
};
```

## The Impact

```
Metric: Before → After  Improvement
┌──────────────────────────────────────────┐
│ Bundle size:  8.2MB → 1.4MB  83% smaller │
│ Cold start (4G):  4s → 1.5s  63% faster  │
│ Cold start (3G):  20s → 5s   75% faster   │
│ Cold start (2G):  60s → 15s  75% faster   │
│ OTA update size:  Reduced by 80%         │
└──────────────────────────────────────────┘
```

## Key Lessons

1. **Measure before optimizing**. Run `npx react-native bundle` and analyze the output. Guessing what is in the bundle is inaccurate.
2. **Libraries are the main culprit**. Your code is 20-30% of the bundle; third-party libraries are 70-80%.
3. **Replace large libraries with smaller alternatives**. `moment` → `date-fns`, `lodash` → native methods.
4. **Tree shaking requires ES module imports**. CommonJS `require()` cannot be tree-shaken.
5. **Enable Hermes**. It reduces bundle size by 30% and improves performance by 50% with zero code changes.
6. **Lazy load heavy screens**. Not every screen needs to be loaded on startup.
7. **SVGs add up**. 200 SVGs at 2KB each = 400KB. Only import what you use.

## Related

- [Bundle Optimization](../09-performance/03-bundle-optimization.md)
- [Caching Strategy](../09-performance/01-caching-strategy.md)
- [Performance Overview](../09-performance/01-caching-strategy.md)
