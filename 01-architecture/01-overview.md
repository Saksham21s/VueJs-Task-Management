# System Architecture Overview

## The Big Picture

This is a **three-layer React Native social media application** built with Expo. The architecture prioritizes **offline resilience**, **real-time synchronization**, and **feature independence** -- qualities that become critical when building social applications at scale.

The app must handle:
- Thousands of posts in an infinite-scrolling feed with multiple feed types (home, regional, trending, saved)
- Real-time chat with Firebase Firestore synchronization
- Multi-step registration with onboarding flow (profile customization, interests, regions)
- Media upload with chunked resumable upload for images and videos
- Push notifications via Firebase Cloud Messaging with deep linking
- User interactions at scale (likes, comments, shares, echoes, follows)
- Regional content delivery with geographic targeting

Every architectural decision below was made to serve these requirements without premature optimization.

## Three-Layer Architecture

```mermaid
flowchart TD
    subgraph UI_Layer["Presentation Layer"]
        A["App.js -- Entry Point<br/><small>Provider composition, font loading, splash screen</small>"]
        B["Navigators<br/><small>React Navigation stacks & tabs</small>"]
        C["Screens<br/><small>Feature screens composed from hooks</small>"]
        D["Components<br/><small>Reusable UI primitives (buttons, inputs, modals)</small>"]
        E["Custom Hooks<br/><small>Business logic orchestrators</small>"]
    end

    subgraph State_Layer["State Layer"]
        F["TanStack Query Cache<br/><small>Server state with persistence</small>"]
        G["Zustand Stores<br/><small>Client state (auth, UI, preferences)</small>"]
        H["AsyncStorage<br/><small>Non-sensitive cache, navigation state, preferences</small>"]
        I["SecureStore<br/><small>Encrypted tokens and credentials</small>"]
    end

    subgraph Service_Layer["Service Layer"]
        J["API Client (Axios)<br/><small>HTTP client with interceptors, retry, timeout</small>"]
        K["Firebase Services<br/><small>Cloud Firestore for chat, FCM for pushes, Realtime DB</small>"]
        L["Storage Services<br/><small>SecureStore + AsyncStorage wrappers</small>"]
        M["Media Service<br/><small>Chunked upload, image manipulation</small>"]
    end

    subgraph External["External Systems"]
        N["REST API Backend<br/><small>Backend API server</small>"]
        O["Firebase Cloud Firestore<br/><small>Scalable real-time chat infrastructure</small>"]
        P["Firebase Cloud Messaging<br/><small>Push notification infrastructure</small>"]
        Q["Google OAuth<br/><small>Social authentication</small>"]
    end

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    E --> G
    F --> J
    G --> J
    J --> N
    K --> O
    K --> P
    F --> H
    G --> I
    L --> H
    L --> I
```

### Layer 1: Presentation Layer

Everything the user sees and touches. Screens never call services directly -- they call hooks, which call services. This indirection is the key testability and maintainability pattern.

**What lives here:**
- `App.js` -- Entry point with provider composition, font loading, splash screen
- `src/navigation/` -- All navigators (RootNavigator, MainTabNavigator)
- `src/components/` -- UI primitives (`ui/`), common layouts (`common/`), skeletons (`skeletons/`), layout (`layout/`)
- `src/features/*/screens/` -- Feature screens
- `src/features/*/components/` -- Feature-specific components

### Layer 2: State Layer

Two parallel state systems:

1. **TanStack Query** manages ALL server-derived state with automatic caching, deduplication, and background refetching
2. **Zustand (ideal pattern)** manages truly global client state (auth, UI state, preferences)

**Why two systems?** TanStack Query gives us cache invalidation, pagination, retry, optimistic updates, and persistence out of the box. Zustand handles the client-only state that TanStack Query does not manage -- auth tokens, UI visibility flags, modal state -- with a lightweight API and zero boilerplate.

### Layer 3: Service Layer

Stateless singleton objects that wrap external dependencies. They are pure I/O -- no business logic, just API calls, Firebase operations, and storage management.

**What lives here:**
- `src/services/apiClient.js` -- Axios instance with interceptors for token injection and 401 handling
- `src/services/firebaseConfig.js` -- Firebase initialization (Firestore, Realtime Database, FCM)
- `src/services/storageService.js` -- SecureStore wrappers
- `src/features/*/services/` -- Feature-specific service calls

## Tech Stack -- Why Each Choice

| Technology | Version | Why This Choice | Alternative Considered |
|-----------|---------|-----------------|----------------------|
| React Native | latest | Cross-platform from single codebase, mature ecosystem | Flutter (larger bundle, smaller RN ecosystem) |
| Expo | latest | Managed build pipeline, OTA updates, EAS builds | bare RN (more control, more maintenance) |
| TanStack Query | 5.x | Built-in cache, pagination, retry, optimistic updates | Redux Toolkit Query (more opinionated) |
| Zustand | 5.x | Lightweight, no boilerplate, persist middleware, TypeScript-first | React Context (performance issues at scale), Redux (too much boilerplate) |
| React Navigation | 6.x | Industry standard, deep linking, native transitions | react-native-navigation (less flexible) |
| Firebase Firestore | 10.x | Scalable real-time chat, sub-collections for pagination, automatic scaling | Firebase Realtime DB (limited querying, single JSON tree), custom WebSocket (infrastructure overhead) |
| Firebase Cloud Messaging | 24.x | Free, reliable push infrastructure, Expo integration | OneSignal (paid at scale) |
| Axios | 1.x | Interceptors for token injection, timeout control, upload progress | fetch (no interceptors, less feature-rich) |
| FlashList | 2.x | 10x faster than FlatList for large datasets | RecyclerListView (less maintained) |
| expo-secure-store | 15.x | Hardware-backed encrypted storage, Expo managed compatibility | react-native-keychain (more complex setup) |

## Project Structure

```
src/
  assets/                  -- Fonts, icons, SVGs, patterns
  components/              -- Shared UI components
    common/                -- Layouts, error boundaries, empty states
    layout/                -- Header, footer, feature layout
    skeletons/             -- Shimmer loading placeholders
    ui/                    -- Atomic UI (buttons, inputs, modals, navigation, pickers, display)
  context/                 -- Global context providers (auth, UI)
  features/                -- Feature modules
    auth/                  -- Authentication (login, signup, OTP, Google, onboarding)
    feed/                  -- Feed system (home, regional, trending, hashtags, saved)
    posts/                 -- Posts (create, detail, comments, interactions, media)
    chat/                  -- Chat (inbox, chat rooms, real-time messaging)
    profile/               -- Profile (view, edit, interests, privacy)
    notifications/         -- Notifications (push, in-app list, unread counts)
    search/                -- Search (users, hashtags)
    connections/           -- Connections (follow, following, followers)
  hooks/                   -- Shared hooks (auth, push notifications, scroll, user counts)
  navigation/              -- RootNavigator, MainTabNavigator
  providers/               -- Provider composition
  services/                -- Shared services (apiClient, queryClient, routes, storage, Firebase)
  styles/                  -- Design tokens (colors, typography, spacing, shadows, gradients)
  utils/                   -- Utility functions (responsive, date, text processing, auth helpers)
```

## Provider Composition

The provider tree in `App.js` is composed as follows:

```javascript
// App.js provider composition
<GestureHandlerRootView>
  <StatusBar />
  <SafeAreaProvider>
    <QueryClientProvider client={queryClient}>
      <AppProviders>     {/* AuthProvider + UIProvider */}
        <ToastProvider>
          <SafeAreaView>
            <RootNavigator />
          </SafeAreaView>
        </ToastProvider>
      </AppProviders>
    </QueryClientProvider>
  </SafeAreaProvider>
</GestureHandlerRootView>
```

**Provider dependency chain:**

| Provider | Purpose | Depends On |
|----------|---------|------------|
| GestureHandlerRootView | Gesture handling foundation | Nothing |
| SafeAreaProvider | Safe area insets | Nothing |
| QueryClientProvider | TanStack Query context | Nothing |
| AuthProvider | Auth state, token, user session | QueryClient |
| UIProvider | Header/footer visibility, modals, scroll state | Nothing |
| ToastProvider | Global toast notifications | Nothing |

## Design Decisions Explained

### Why Feature-First over Type-First?

**Type-first** (all components in one folder, all hooks in another) causes:
- Files from unrelated features in the same folder
- Difficulty finding what belongs to what
- Merge conflicts when multiple features touch the same file
- No clear ownership boundary

**Feature-first** solves this:
```
src/features/posts/      -- Everything posts-related
src/features/chat/       -- Everything chat-related
src/features/auth/       -- Everything auth-related
src/features/feed/       -- Everything feed-related
```

Each feature can be developed, tested, and even code-split independently. Related code stays together, reducing cognitive load.

### Why TanStack Query + Zustand Instead of Redux?

TanStack Query handles server data with: cache invalidation, pagination, retry, optimistic updates, and persistence out of the box. Redux would duplicate this functionality while adding boilerplate.

Zustand handles client-only state with a minimal API (no providers, no reducers, no actions) and built-in persist middleware for React Native. Together, they cover all state needs with less code than Redux alone.

### Why Firebase Firestore for Chat?

Firestore's sub-collection pattern allows for scalable message storage:
```
chats/{chatId}               -- Room metadata (participants, last message)
chats/{chatId}/messages/     -- Message documents (paginated)
```

This avoids the single-JSON-tree limitations of Firebase Realtime Database. Firestore automatically scales horizontally, supports rich queries (orderBy, limit, where), and provides real-time listeners via onSnapshot.

### Why Chunked Media Upload?

The app implements resumable chunked upload for images and videos. Large files are split into 1MB chunks and uploaded sequentially. This provides:
- Progress tracking (percentage per chunk)
- Resume capability if the upload is interrupted
- No file size limits on the client side
- Real-time progress feedback to the user

## App Initialization Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Fonts
    participant Splash
    participant Auth
    participant Nav

    User->>App: Opens app
    App->>Fonts: Load custom fonts (PrimaryFont, SecondaryFont)
    App->>Splash: Show splash screen (minimum 2 seconds)
    App->>Auth: Check for existing token
    Auth->>SecureStore: Read auth_token
    alt Token found
        Auth->>API: GET /user?basic_info=1 (validate token)
        API-->>Auth: Return user profile
        Auth->>Auth: Set authenticated state
        Auth->>Nav: Navigate to Main screen
    else No token
        Auth->>Auth: Set unauthenticated state
        Auth->>Nav: Navigate to Login screen
    end
    App->>Firebase: Initialize Firebase services
    App->>FCM: Register for push notifications
    App->>Cache: Check if cache purge is needed (every 48 hours)
    Splash-->>User: Hide splash screen
    Nav-->>User: Show appropriate screen
```

## Where To Go Next

- **For a deep dive into how data flows**: [Layer Architecture](./02-layer-architecture.md) explains the strict dependency rules between layers
- **For understanding the provider tree**: [Provider Composition](./03-provider-composition.md) shows how providers are composed in App.js
- **For feature module organization**: [Feature Module Structure](./04-feature-module-structure.md) shows the directory convention
- **For scalability patterns**: [Scalability Considerations](./05-scalability-considerations.md) covers caching, pagination, and network optimization
