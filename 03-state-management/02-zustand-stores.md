# Zustand Stores -- Client State Management

## Why Zustand for Client State

Zustand is a lightweight state management library that provides the simplicity of React Context with the performance and scalability of Redux. It does not require wrapping your application in a Provider -- stores are standalone modules that any component can import.

### Zustand vs React Context vs Redux

| Feature | Zustand | React Context | Redux Toolkit |
|---------|---------|---------------|---------------|
| Boilerplate | None | None | Moderate |
| Provider required | No | Yes | Yes |
| Performance | High (selective subscriptions) | Low (all consumers re-render) | High |
| TypeScript support | Excellent | Good | Excellent |
| Persistence middleware | Built-in | Manual | Requires library |
| Bundle size | ~2KB | Included in React | ~11KB |
| Learning curve | Low | Low | Moderate |

For this application, Zustand handles:
- **Auth state**: Token, user session, authentication status
- **UI state**: Header/footer visibility, scroll position, modal state
- **Preferences**: Any client-only settings

## Store Architecture

```typescript
// src/stores/authStore.ts -- Authentication state
interface AuthState {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  setToken: (token: string | null) => void;
  setUser: (user: User | null) => void;
  logout: () => void;
  hydrate: () => Promise<void>;
}

// src/stores/uiStore.ts -- Global UI state
interface UIState {
  isHeaderVisible: boolean;
  isFooterVisible: boolean;
  activePostForEcho: Post | null;
  activePostForShare: Post | null;
  scrollTrigger: { tab: string | null; ts: number };
  setHeaderVisible: (visible: boolean) => void;
  setFooterVisible: (visible: boolean) => void;
  setActivePostForEcho: (post: Post | null) => void;
  setActivePostForShare: (post: Post | null) => void;
  triggerScrollToTop: (tab: string) => void;
}

// src/stores/chatStore.ts -- Chat-specific UI state
interface ChatState {
  activeChatId: string | null;
  unreadCounts: Record<string, number>;
  isTyping: Record<string, boolean>;
  setActiveChatId: (chatId: string | null) => void;
  incrementUnread: (chatId: string) => void;
  resetUnread: (chatId: string) => void;
  setIsTyping: (chatId: string, typing: boolean) => void;
}
```

## Auth Store with Persistence

The auth store is the most critical store. It manages the user's token and session. The token must survive app restarts, so it uses Zustand's persist middleware with SecureStore for the token and AsyncStorage for non-sensitive user data.

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';
import * as SecureStore from 'expo-secure-store';

interface AuthStore {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  setToken: (token: string | null) => void;
  setUser: (user: User | null) => void;
  logout: () => Promise<void>;
  hydrate: () => Promise<void>;
}

export const useAuthStore = create<AuthStore>()(
  persist(
    (set, get) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      isLoading: true,

      setToken: (token) => {
        if (token) {
          // Store in SecureStore for encrypted persistence
          SecureStore.setItemAsync('auth_token', token);
          set({ token, isAuthenticated: true });
        } else {
          SecureStore.deleteItemAsync('auth_token');
          set({ token: null, isAuthenticated: false });
        }
      },

      setUser: (user) => {
        if (user) {
          AsyncStorage.setItem('cached_user', JSON.stringify(user));
        } else {
          AsyncStorage.removeItem('cached_user');
        }
        set({ user });
      },

      logout: async () => {
        // 1. Clear token from SecureStore
        await SecureStore.deleteItemAsync('auth_token');

        // 2. Clear all AsyncStorage
        const keys = await AsyncStorage.getAllKeys();
        await AsyncStorage.multiRemove(keys);

        // 3. Reset store
        set({ token: null, user: null, isAuthenticated: false });
      },

      hydrate: async () => {
        try {
          const token = await SecureStore.getItemAsync('auth_token');
          const userStr = await AsyncStorage.getItem('cached_user');

          if (token) {
            const user = userStr ? JSON.parse(userStr) : null;
            set({ token, user, isAuthenticated: true, isLoading: false });
          } else {
            set({ isLoading: false });
          }
        } catch {
          set({ isLoading: false });
        }
      },
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => AsyncStorage),
      // Only persist token and user to AsyncStorage
      partialize: (state) => ({
        token: state.token,
        user: state.user,
      }),
    }
  )
);
```

### Why Persist Token Separately?

The persist middleware saves the store to AsyncStorage. However, the JWT token is sensitive data. The ideal approach is:

1. **SecureStore** for the actual token (encrypted at rest, hardware-backed)
2. **AsyncStorage** only for non-sensitive user data (name, avatar URL, preferences)
3. **In-memory cache** in the API client for fast request authentication

On app start, the `hydrate()` function:
1. Reads the token from SecureStore
2. Reads user data from AsyncStorage
3. Sets both in the store
4. Fires a background API call to validate the token and refresh the user profile

## UI Store with Dual Context Pattern

The UI store manages global UI state that affects multiple screens. It uses a **state + actions** separation to prevent unnecessary re-renders.

```typescript
interface UIState {
  isHeaderVisible: boolean;
  isFooterVisible: boolean;
  activePostForEcho: Post | null;
  activePostForShare: Post | null;
  scrollTrigger: { tab: string | null; ts: number };
  isScrollLocked: boolean;
}

interface UIActions {
  setHeaderVisible: (visible: boolean) => void;
  setFooterVisible: (visible: boolean) => void;
  resetVisibility: () => void;
  setActivePostForEcho: (post: Post | null) => void;
  setActivePostForShare: (post: Post | null) => void;
  triggerScrollToTop: (tab: string) => void;
  setScrollLocked: (locked: boolean) => void;
}
```

### Scroll Behavior Implementation

The scroll-based header/footer hide is implemented with refs for performance-sensitive state:

```typescript
const useScrollBehavior = () => {
  const lastOffset = useRef(0);
  const visibilityRef = useRef({ header: true, footer: true, isLocked: false });
  const { setHeaderVisible, setFooterVisible } = useUIStore();

  const handleScroll = useCallback((event: NativeScrollEvent) => {
    if (visibilityRef.current.isLocked) return;

    const currentOffset = event.contentOffset.y;
    const diff = currentOffset - lastOffset.current;

    // Reset at top
    if (currentOffset <= 50) {
      if (!visibilityRef.current.header) {
        setHeaderVisible(true);
        setFooterVisible(true);
        visibilityRef.current = { header: true, footer: true, isLocked: false };
      }
      lastOffset.current = currentOffset;
      return;
    }

    // Sensitivity threshold to avoid flickering
    if (Math.abs(diff) < 5) return;

    if (diff > 0) {
      // Scrolling down -- hide
      if (visibilityRef.current.header) {
        setHeaderVisible(false);
        setFooterVisible(false);
        visibilityRef.current = { ...visibilityRef.current, header: false, footer: false };
      }
    } else {
      // Scrolling up -- show
      if (!visibilityRef.current.header) {
        setHeaderVisible(true);
        setFooterVisible(true);
        visibilityRef.current = { ...visibilityRef.current, header: true, footer: true };
      }
    }

    lastOffset.current = currentOffset;
  }, []);

  return { handleScroll };
};
```

**Why refs for scroll state?** The scroll handler fires on every frame while scrolling. Calling setState on every frame would cause massive re-renders. Using refs to track the current visibility state and only calling setState when the visibility actually changes reduces re-renders to at most 2 per scroll direction change.

## Performance Optimization with Shallow Selectors

Zustand re-renders a component whenever the selected state changes. To prevent unnecessary re-renders, use shallow selectors:

```typescript
import { useShallow } from 'zustand/react/shallow';

// BAD: Creates a new object every time, causing re-renders on every store change
const { isHeaderVisible, isFooterVisible } = useUIStore();

// GOOD: Select only the primitive values you need
const isHeaderVisible = useUIStore((state) => state.isHeaderVisible);
const isFooterVisible = useUIStore((state) => state.isFooterVisible);

// GOOD: Use shallow comparison when selecting multiple values
const { isHeaderVisible, isFooterVisible } = useUIStore(
  useShallow((state) => ({
    isHeaderVisible: state.isHeaderVisible,
    isFooterVisible: state.isFooterVisible,
  }))
);
```

### When to Use Shallow Selectors

| Pattern | When to Use | Re-render behavior |
|---------|-------------|-------------------|
| Single primitive | Always | Re-renders only when that value changes |
| Multiple primitives | Use `useShallow` | Re-renders only when any selected value changes |
| Derived data | Use `useMemo` inside selector | Re-renders only when dependencies change |
| Full store | Rarely needed | Re-renders on every store change |

## Slice Pattern for Scaling

As the application grows, a single store file becomes unwieldy. The slice pattern splits stores into focused modules while maintaining a single store instance:

```typescript
// authSlice.ts
export const createAuthSlice = (set: SetState<StoreType>) => ({
  token: null,
  user: null,
  isAuthenticated: false,
  setToken: (token) => set({ token, isAuthenticated: !!token }),
  setUser: (user) => set({ user }),
});

// uiSlice.ts
export const createUISlice = (set: SetState<StoreType>) => ({
  isHeaderVisible: true,
  isFooterVisible: true,
  setHeaderVisible: (visible) => set({ isHeaderVisible: visible }),
  setFooterVisible: (visible) => set({ isFooterVisible: visible }),
});

// Combined store
export const useBoundStore = create<StoreType>()((...a) => ({
  ...createAuthSlice(...a),
  ...createUISlice(...a),
}));
```

This pattern keeps each slice focused and testable while providing a single import for all state.

## Zustand + TanStack Query Integration

The two state systems work together through a clear separation of responsibilities:

```mermaid
flowchart TD
    subgraph SERVER["TanStack Query (Server State)"]
        A["useInfiniteQuery(['feed'])"]
        B["useMutation for likes"]
        C["useQuery(['user', id])"]
    end

    subgraph CLIENT["Zustand (Client State)"]
        D["useAuthStore: token, user"]
        E["useUIStore: header, footer, modals"]
        F["useChatStore: activeChat, typing"]
    end

    G[Screen Component] -->|"reads"| SERVER
    G -->|"reads"| CLIENT
    G -->|"writes via mutations"| SERVER
    G -->|"writes via actions"| CLIENT
```

**Golden rule**: Never store server data in Zustand. If data comes from the server, it belongs in TanStack Query. Zustand only holds client-only state (auth tokens, UI visibility, form drafts).

## Related Documents

- For server state: [TanStack Query Cache Strategy](./01-react-query-cache-strategy.md)
- For auth store deep dive: [Auth Context Deep Dive](./03-auth-context-deep-dive.md)
- For scroll behavior: [Scroll Management](../08-hooks-and-patterns/03-scroll-management.md)
- For combining with TanStack Query: [Data Fetching Hooks](../08-hooks-and-patterns/02-data-fetching-hooks.md)
