# Provider Composition Pattern

## The Problem

React Native apps require multiple context providers wrapping the entire component tree. Nesting them manually creates deeply nested, unreadable JSX:

```javascript
// BAD -- Deeply nested, hard to read, hard to reorder
const App = () => (
  <GestureHandlerRootView style={{ flex: 1 }}>
    <StatusBar barStyle="dark-content" backgroundColor="#FFFFFF" />
    <SafeAreaProvider>
      <QueryClientProvider client={queryClient}>
        <AuthProvider>
          <UIProvider>
            <ToastProvider>
              <SafeAreaView style={{ flex: 1, backgroundColor: '#FFFFFF' }}>
                <RootNavigator />
              </SafeAreaView>
            </ToastProvider>
          </UIProvider>
        </AuthProvider>
      </QueryClientProvider>
    </SafeAreaProvider>
  </GestureHandlerRootView>
);
```

This works but has problems as the app grows:
- Reordering providers requires careful indentation editing
- Adding a new provider means finding the right nesting level
- It is difficult to see the provider dependency chain at a glance

## The Current Approach: Direct Composition

The application currently uses direct composition in `App.js`. This is the simplest approach and works well when the number of providers remains manageable (under 10).

```javascript
// App.js -- Current provider composition
const App = () => {
  // ... font loading, splash screen logic ...

  return (
    <GestureHandlerRootView>
      <StatusBar barStyle="dark-content"/>
      <SafeAreaProvider>
        <QueryClientProvider client={queryClient}>
          <AppProviders>
            <ToastProvider>
              <SafeAreaView>
                <RootNavigator />
              </SafeAreaView>
            </ToastProvider>
          </AppProviders>
        </QueryClientProvider>
      </SafeAreaProvider>
    </GestureHandlerRootView>
  );
};
```

### The AppProviders Composition

The `AppProviders` wrapper (from `src/context/index.js`) composes the auth and UI providers:

```javascript
// src/context/index.js
export const AppProviders = ({ children }) => (
  <AuthProvider>
    <UIProvider>
      {children}
    </UIProvider>
  </AuthProvider>
);
```

## The Complete Provider Tree

```mermaid
flowchart TD
    A["GestureHandlerRootView"] --> B["StatusBar"]
    B --> C["SafeAreaProvider"]
    C --> D["QueryClientProvider\nclient={queryClient}"]
    D --> E["AuthProvider\nuseAuth hook"]
    E --> F["UIProvider\nuseUIState, useUIActions"]
    F --> G["ToastProvider\nuseToast hook"]
    G --> H["SafeAreaView"]
    H --> I["RootNavigator"]
```

### Provider Dependency Chain

| Level | Provider | Purpose | Depends On | Why It Needs It |
|-------|----------|---------|------------|-----------------|
| 1 | GestureHandlerRootView | Gesture handling (swipe, pinch) | Nothing | Foundation for react-native-gesture-handler |
| 2 | StatusBar | Status bar appearance | Nothing | Visual layer |
| 3 | SafeAreaProvider | Safe area insets for notches/status bars | Nothing | Foundation for all screen layouts |
| 4 | QueryClientProvider | TanStack Query context for all server state | Nothing | Foundation for all data fetching |
| 5 | AuthProvider | Auth state, token, user session | QueryClient | Uses queryClient.setQueryData for profile data |
| 6 | UIProvider | Header/footer visibility, modals, scroll | Nothing | Global UI state management |
| 7 | ToastProvider | Global toast notifications | Nothing | Display notifications from any feature |
| 8 | SafeAreaView | Padding for OS chrome (status bar, home indicator) | SafeAreaProvider | Uses safe area insets |

## Provider Details

### 1. GestureHandlerRootView

This is required by `react-native-gesture-handler` for gesture-based interactions. It must be the outermost wrapper.

### 2. StatusBar

Controls the status bar appearance. The app forces light mode:

```javascript
// Force light mode globally regardless of system settings
Appearance.setColorScheme('light');

<StatusBar barStyle="dark-content" backgroundColor="#FFFFFF" />
```

### 3. SafeAreaProvider

Provides safe area insets that account for notches, status bars, and home indicators on different devices. All screens use these insets for proper layout.

### 4. QueryClientProvider

Provides the TanStack Query client to the entire app. The client is configured with production defaults:

```javascript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,       // 5 minutes -- data is fresh for 5 minutes
      gcTime: 1000 * 60 * 10,          // 10 minutes -- keep in cache after unmount
      retry: 2,                         // Retry failed requests twice
      refetchOnWindowFocus: false,      // Not needed in mobile apps
    },
  },
});
```

**Cache purge mechanism**: The app also has a periodic cache purge that runs on app start. Every 48 hours, all query caches are cleared to prevent stale data accumulation:

```javascript
useEffect(() => {
  const checkCachePurge = async () => {
    const lastPurge = await AsyncStorage.getItem('CACHE_LAST_PURGE');
    const now = Date.now();

    if (!lastPurge || (now - parseInt(lastPurge)) > 48 * 60 * 60 * 1000) {
      queryClient.clear();
      await AsyncStorage.setItem('CACHE_LAST_PURGE', now.toString());
    }
  };
  checkCachePurge();
}, []);
```

### 5. AuthProvider

Manages the authentication lifecycle. It is the most complex provider in the app:

| Responsibility | Implementation |
|----------------|----------------|
| Token storage | SecureStore (encrypted) + in-memory cache (performance) |
| User data | AsyncStorage (cached) + API validation on start |
| Session restore | Hydrate from SecureStore on cold start |
| Login flow | Set token + user + sync to backend |
| Logout flow | Clear token, user, all AsyncStorage, all query caches |

The AuthProvider uses React Context to share state because the auth state affects the navigation tree at the root level:

```javascript
// AuthProvider provides these values to the entire app
<AuthContext.Provider value={{
  user,
  token,
  isAuthenticated: !!token,
  isLoading,
  setUser,
  setToken,
  logout,
  refreshProfile,
}}>
  {children}
</AuthContext.Provider>
```

### 6. UIProvider

Manages global UI state that affects multiple screens:

- **Header visibility**: Hide on scroll down, show on scroll up
- **Footer visibility**: Same behavior as header
- **Echo modal state**: Which post is being echoed (reposted)
- **Share modal state**: Which post is being shared
- **Scroll trigger**: Scroll-to-top coordination across tabs

The UIProvider uses a **dual context pattern** -- separate contexts for state and actions:

```javascript
// State and actions are in separate contexts to prevent unnecessary re-renders
<UIStateContext.Provider value={state}>
  <UIActionsContext.Provider value={actions}>
    {children}
  </UIActionsContext.Provider>
</UIStateContext.Provider>
```

This means a component can consume actions without re-rendering when state changes, and vice versa.

### 7. ToastProvider

Provides a global toast notification system. Any hook or component can show a toast:

```javascript
const { show: showToast } = useToast();
showToast('Post created successfully!', 'success');
showToast('Failed to load feed', 'error');
```

The ToastProvider uses React Context but is thin -- it renders a portal-based overlay that displays toasts with auto-dismiss behavior.

## Font Loading and Splash Screen

Before the provider tree renders, the app handles two initialization tasks:

```javascript
// 1. Prevent splash screen from auto-hiding
SplashScreen.preventAutoHideAsync();

// 2. Load custom fonts
const [fontsLoaded] = useFonts({
  'OpenSans-Regular': require('./assets/fonts/OpenSans-Regular.ttf'),
  'OpenSans-Medium': require('./assets/fonts/OpenSans-Medium.ttf'),
  'OpenSans-SemiBold': require('./assets/fonts/OpenSans-SemiBold.ttf'),
  'OpenSans-Bold': require('./assets/fonts/OpenSans-Bold.ttf'),
  'Raleway-Regular': require('./assets/fonts/Raleway-Regular.ttf'),
  'Raleway-Medium': require('./assets/fonts/Raleway-Medium.ttf'),
  'Raleway-SemiBold': require('./assets/fonts/Raleway-SemiBold.ttf'),
  'Raleway-Bold': require('./assets/fonts/Raleway-Bold.ttf'),
  'MuseoSans-700': require('./assets/fonts/MuseoSans-700.otf'),
  'MuseoSans-400': require('./assets/fonts/MuseoSans-400.ttf'),
});

// 3. Only render after fonts are loaded
if (!fontsLoaded) return null;

// 4. Once both conditions are met, hide splash screen
useEffect(() => {
  if (fontsLoaded) {
    SplashScreen.hideAsync();
  }
}, [fontsLoaded]);
```

The splash screen is shown for a minimum of 2 seconds using a `CustomSplashScreen` component. During this time, fonts are loaded and auth state is restored.

## Provider Ordering Best Practices

When adding a new provider, follow these ordering rules:

1. **Infrastructure providers** (GestureHandler, SafeArea, QueryClient) go outermost. They have no dependencies on other providers.
2. **Data providers** (Auth) go next. They depend on QueryClient for server communication.
3. **UI providers** (UI, Toast) go innermost. They need access to data from outer providers.

```javascript
// Rule of thumb ordering:
1. Gesture/Animation foundation
2. Safe area / Status bar
3. Server state (QueryClient)
4. Auth / Session
5. Feature contexts
6. UI layer (Toast, BottomSheet, etc.)
7. Navigation
```

## Related Documents

- [System Architecture Overview](./01-overview.md) -- High-level system design
- [Layer Architecture](./02-layer-architecture.md) -- Three-layer separation
- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md) -- Most complex provider explained
- [Routing Architecture](../02-navigation/01-routing-architecture.md) -- How navigation integrates with providers
