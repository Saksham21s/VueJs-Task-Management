# Problem: Font Loading and Flash of Unstyled Text (FOUT)

## The Problem

Custom fonts make an application look professional and branded. But fonts are a blocking resource — the app cannot render text with the custom font until the font file is downloaded and loaded. This creates a dilemma:

**Option A: Wait for fonts before rendering**
- User sees a blank screen while fonts load (200-500ms)
- When fonts arrive, the full UI appears instantly with correct typography
- The wait is front-loaded

**Option B: Render immediately with system fonts**
- User sees the UI immediately with system fonts
- When custom fonts arrive, the text "flashes" as it swaps from system font to custom font
- This flash is called "Flash of Unstyled Text" (FOUT)

```
Option A (Wait for fonts):
┌──────────────────────────────────────┐
│  0ms: App launches                   │
│  0ms: Font loading starts            │
│  0ms: Splash screen visible          │
│  200ms: Fonts loaded                 │
│  200ms: App renders with custom font │
│  Result: Clean, no flash             │
└──────────────────────────────────────┘

Option B (Render immediately):
┌──────────────────────────────────────┐
│  0ms: App renders with system font   │
│  0ms: Font loading starts            │
│  200ms: Fonts loaded                 │
│  200ms: Text suddenly changes font   │
│  Result: Jarring flash (FOUT)        │
└──────────────────────────────────────┘
```

Earlier versions of the application used Option B — render immediately. Users consistently reported that the app "looked unprofessional" and "felt like a template." The FOUT made the app feel cheap.

## Why This Is Hard on Mobile

Unlike web browsers (where FOUT has been a solved problem for years with `font-display: swap`), React Native does not have a native font-swapping mechanism. The font must be loaded explicitly before it can be used, and loading is asynchronous.

```typescript
// ❌ BAD: Fonts load in background, UI renders with system fonts
//      Later, text flashes as custom fonts arrive
useEffect(() => {
  Font.loadAsync({
    'Inter-Regular': require('./assets/fonts/Inter-Regular.ttf'),
    'Inter-Bold': require('./assets/fonts/Inter-Bold.ttf'),
  });
}, []);

// ✅ GOOD: Fonts load before first render
//      App waits on splash screen until fonts are ready
const [fontsLoaded] = useFonts({
  'Inter-Regular': require('./assets/fonts/Inter-Regular.ttf'),
  'Inter-Bold': require('./assets/fonts/Inter-Bold.ttf'),
});

if (!fontsLoaded) {
  return <SplashScreen />; // Keep splash screen visible
}

return <AppContent />; // Render only when fonts are ready
```

## The Solution: Block on Fonts with Splash Screen

The application uses `expo-font`'s `useFonts` hook, which returns a `fontsLoaded` boolean. The app does not render any content until this boolean is `true`.

```typescript
// App.tsx
import { useFonts } from 'expo-font';

export default function App() {
  // This blocks rendering until fonts are loaded
  const [fontsLoaded] = useFonts({
    'Inter-Regular': require('./assets/fonts/Inter-Regular.ttf'),
    'Inter-Bold': require('./assets/fonts/Inter-Bold.ttf'),
    'Inter-SemiBold': require('./assets/fonts/Inter-SemiBold.ttf'),
    'Inter-Medium': require('./assets/fonts/Inter-Medium.ttf'),
  });

  // Keep splash screen visible while fonts load
  const onLayoutRootView = useCallback(async () => {
    if (fontsLoaded) {
      await SplashScreen.hideAsync(); // Hide splash screen
    }
  }, [fontsLoaded]);

  if (!fontsLoaded) {
    return null; // SplashScreen remains visible (native)
  }

  return (
    <View onLayout={onLayoutRootView}>
      <AppContent />
    </View>
  );
}
```

## The Font Loading Performance

| Device | Font Loading Time | User Experience |
|--------|-------------------|-----------------|
| iPhone 15 Pro | ~80ms | Splash visible briefly, then app |
| iPhone SE (2020) | ~150ms | Splash visible briefly, then app |
| Samsung S24 | ~100ms | Splash visible briefly, then app |
| Redmi Note 10 | ~250ms | Noticeable splash, then app |
| Moto G (2019) | ~400ms | Long splash, then app |
| Slow device + large fonts | ~500ms | Acceptable (under 1 second) |

The trade-off is clear: **a 400ms splash screen is better than a FOUT that makes the app look unprofessional**.

## What If the Font Fails to Load?

Font loading can fail if:
1. The font file is corrupted
2. The file path is incorrect
3. The device is out of storage space
4. The font is not compatible with the device's OS version

The `useFonts` hook provides an `error` value for this case:

```typescript
const [fontsLoaded, fontError] = useFonts({ ... });

if (!fontsLoaded && !fontError) {
  return null; // Still loading, keep splash screen
}

if (fontError) {
  // Font failed to load — render with system font fallback
  console.error('Font loading failed:', fontError);
  return <AppContent />; // Will use system fonts
}

// Fonts loaded successfully
return <AppContent />;
```

## Key Lessons

1. **Render nothing until fonts are loaded**. A brief splash screen is better than FOUT.
2. **`expo-font`'s `useFonts` hook is the simplest solution**. It handles loading, caching, and error states.
3. **Only block on font assets, not on API data**. Fonts load from disk (fast), API data loads from network (slow). Blocking on fonts takes 100-500ms. Blocking on API data takes 1-5 seconds.
4. **Have a fallback for font loading failure**. If a font fails, render with system fonts rather than crashing.
5. **Keep font files small**. Use WOFF2 format (not TTF) when possible. Each font variant should be under 50KB.

## Related

- [Provider Composition](../01-architecture/03-provider-composition.md)
- [Design Tokens](../07-ui-design-system/01-design-tokens.md)
- [Bundle Optimization](../09-performance/03-bundle-optimization.md)
