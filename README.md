# Social Platform Application -- Engineering Architecture & Developer Documentation

> **🔒 Confidentiality & Integrity Pledge**  
> This repository is **purely educational documentation**. It contains NO actual source code, NO proprietary business logic, NO real API credentials or tokens, and NO confidential company data from any organization.  
>  
> - All app names, product names, and branding have been **replaced with generic placeholders**  
> - All code snippets are **simplified educational examples** demonstrating patterns — they are not real production code  
> - All architecture decisions are presented as **teaching content** for developers learning React Native patterns  
> - No real API endpoints, server URLs, database schemas, or infrastructure details from any production system are included  
>  
> *If you recognize patterns that resemble a specific application, that is because well-architected React Native apps share common solutions to common problems — not because this repo contains leaked code.*

---

## Table of Contents

- [What Is This Repository?](#what-is-this-repository)
- [Project Vision and Goals](#project-vision-and-goals)
- [Architecture Philosophy](#architecture-philosophy)
- [01-architecture -- System Design & Engineering Philosophy](#01-architecture----system-design--engineering-philosophy)
- [02-navigation -- Routing & Screen Architecture](#02-navigation----routing--screen-architecture)
- [03-state-management -- Server State & Client State](#03-state-management----server-state--client-state)
- [04-api-services -- Network & Storage Layer](#04-api-services----network--storage-layer)
- [05-authentication -- Auth & User Lifecycle](#05-authentication----auth--user-lifecycle)
- [06-features -- Feature Modules Deep Dive](#06-features----feature-modules-deep-dive)
- [07-ui-design-system -- Visual Language & Components](#07-ui-design-system----visual-language--components)
- [08-hooks-and-patterns -- Custom Hooks Architecture](#08-hooks-and-patterns----custom-hooks-architecture)
- [09-performance-optimization -- Speed & Efficiency](#09-performance-optimization----speed--efficiency)
- [10-security -- Protection & Privacy](#10-security----protection--privacy)
- [11-testing -- Quality Assurance](#11-testing----quality-assurance)
- [12-backend -- Server-Side Architecture](#12-backend----server-side-architecture)
- [How to Read This Documentation](#how-to-read-this-documentation)
- [Tech Stack Summary](#tech-stack-summary)
- [Architecture Principles](#architecture-principles)

---

## What Is This Repository?

This repository contains architectural documentation for a **production-grade React Native social media application** built with Expo. It is designed to be a full-featured platform where users can create posts with media, follow and connect with other users, engage in real-time chat, receive push notifications, discover content through feeds and hashtags, and build their social network.

The application follows a **feature-first, three-layer architecture** that separates presentation, business logic, and service layers. This architectural choice ensures that the codebase remains maintainable as it scales, testable at every level, and easy for multiple developers to work on simultaneously.

### What Problem Does It Solve?

Building a social media application from scratch requires solving a complex set of interconnected challenges:

- **Real-time engagement**: Users expect instant updates when they receive messages, likes, comments, or follows. The app uses Firebase Realtime Database and Cloud Firestore to deliver real-time updates without polling.
- **Media handling**: Users upload photos and videos. The app handles image picking, manipulation, compression, and upload with progress tracking.
- **Offline resilience**: Mobile networks are unreliable. The app caches aggressively and provides graceful fallbacks when connectivity is lost.
- **Scalable content delivery**: Feeds must load quickly regardless of how many posts exist. The app uses cursor-based pagination, infinite scrolling with FlashList, and TanStack Query for intelligent caching.
- **Notification orchestration**: Push notifications from Firebase Cloud Messaging are combined with in-app notification state to provide a unified user experience.
- **Authentication security**: JWT tokens are stored encrypted in SecureStore, managed in-memory for performance, and automatically refreshed.

### Who Is This Documentation For?

- **Senior engineers** evaluating the architecture for hiring or partnership decisions
- **Developers** who want to understand how to build a production-grade React Native social app
- **Engineering leaders** studying scalability patterns and architectural tradeoffs
- **Students** learning real-world application of state management, real-time systems, and mobile architecture patterns

---

## Project Vision and Goals

### Core Capabilities

The platform is built around six core capabilities that define the social media experience:

| Capability | Description | Why It Matters |
|------------|-------------|----------------|
| **Content Creation** | Users create posts with text, images, and videos. They can tag hashtags, mention other users, and target regions. | Content is the lifeblood of any social platform. The creation flow must be intuitive yet powerful. |
| **Content Discovery** | A home feed, regional feed, trending hashtags, and search help users find relevant content. | Discovery drives engagement. Without it, content gets buried and users lose interest. |
| **Social Graph** | Users follow each other, build connections, and interact through likes, comments, shares, and echoes (reposts). | The social graph creates network effects. Each new connection makes the platform more valuable. |
| **Real-time Communication** | Direct messaging with real-time delivery, read receipts, and online presence indicators. | Messaging is the highest-engagement feature in social apps. It must work instantly and reliably. |
| **Push Notifications** | Users receive notifications for likes, comments, follows, messages, and other events even when the app is closed. | Notifications drive re-engagement. They are the primary channel for bringing users back. |
| **Profile & Identity** | Each user has a profile with their posts, stats, bio, interests, and customizable information. | Profiles establish identity and trust within the community. |

### Design Tenets

1. **Mobile-first, not mobile-only.** Every decision is optimized for the mobile context: touch interactions, network variability, screen size constraints, and battery life.

2. **Offline is not an error, it is a state.** The app should work gracefully with or without a network connection. Cached data is shown immediately, writes are queued, and synchronization happens transparently.

3. **Performance is a feature.** List scrolling, image loading, and navigation transitions must feel instant. Users should never wonder whether the app is frozen or loading.

4. **State management should be boring.** The state architecture should be predictable, debuggable, and follow well-established patterns. Novelty for its own sake is avoided.

5. **Every feature is a module.** Features are self-contained and communicate through well-defined interfaces. This allows parallel development, independent testing, and future code-splitting.

---

## Architecture Philosophy

### Three-Layer Separation

The application is divided into three strict layers. Each layer has well-defined responsibilities and can only communicate with the layer directly below it.

```
Presentation Layer (Screens, Components, Navigators)
        |
        | calls hooks
        v
Business Logic Layer (Hooks, Contexts, Utils)
        |
        | calls services
        v
Service Layer (apiClient, Firebase, Storage)
        |
        | communicates with external systems
        v
External Systems (REST API, Firebase, FCM)
```

**Why three layers?**

A typical React Native app without layer separation quickly devolves into a mess where screens directly call APIs, data transformation logic is scattered across components, and there is no single place to add error handling or caching. The three-layer architecture creates natural boundaries:

- **Screens** only compose hooks and render JSX. They never call APIs directly.
- **Hooks** orchestrate business logic, data fetching, caching, and side effects.
- **Services** are thin wrappers around external dependencies. They have no business logic.

This means you can swap the entire API backend without changing a single screen. You can add caching at the hook layer without touching services. You can test business logic without network calls.

### Feature-First Organization

Code is organized by business domain, not by technical type:

```
src/features/auth/       -- Everything authentication
src/features/feed/       -- Everything feed
src/features/posts/      -- Everything posts
src/features/chat/       -- Everything chat
src/features/profile/    -- Everything profile
```

Each feature contains its own components, hooks, screens, services, and styles. This keeps related code together and makes it easy to understand, modify, and test a feature without jumping across the filesystem.

### State Management Strategy: Zustand + TanStack Query

This documentation describes the **ideal state management architecture** using Zustand for client state and TanStack Query for server state. This combination represents the current best practice in the React Native ecosystem and is what a production-grade app should target.

**TanStack Query** handles all server-derived state:
- Automatic caching with configurable stale times
- Background refetching and cache invalidation
- Pagination and infinite scrolling (useInfiniteQuery)
- Optimistic updates with automatic rollback
- Retry logic with exponential backoff
- Request deduplication

**Zustand** handles all client-side global state:
- Auth tokens and user session
- UI state (scroll position, modals, active tabs)
- Theme and preferences
- Any state that does not originate from the server

```typescript
// Example: Zustand auth store (ideal pattern)
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface AuthState {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
  setToken: (token: string | null) => void;
  setUser: (user: User | null) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      setToken: (token) => set({ token, isAuthenticated: !!token }),
      setUser: (user) => set({ user }),
      logout: () => {
        SecureStore.deleteItemAsync('auth_token');
        set({ token: null, user: null, isAuthenticated: false });
      },
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (state) => ({ token: state.token }),
    }
  )
);
```

```typescript
// Example: TanStack Query for server data (ideal pattern)
import { useInfiniteQuery, useMutation, useQueryClient } from '@tanstack/react-query';

// Query hook with infinite scroll
export function useFeedPosts() {
  return useInfiniteQuery({
    queryKey: ['feed', 'home'],
    queryFn: ({ pageParam = 1 }) => feedService.getPosts({ page: pageParam }),
    getNextPageParam: (lastPage) => lastPage.pagination?.next_page ?? undefined,
    staleTime: 1000 * 60 * 2, // 2 minutes
    gcTime: 1000 * 60 * 30,     // 30 minutes
  });
}

// Mutation with optimistic update
export function useLikePost() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (postId: string) => postsService.likePost(postId),
    onMutate: async (postId) => {
      await queryClient.cancelQueries({ queryKey: ['feed'] });
      const previousFeed = queryClient.getQueriesData({ queryKey: ['feed'] });

      queryClient.setQueriesData({ queryKey: ['feed'] }, (old: any) => {
        if (!old?.pages) return old;
        return {
          ...old,
          pages: old.pages.map((page: any) => ({
            ...page,
            data: page.data.map((post: Post) =>
              post.id === postId
                ? { ...post, is_liked: true, likes_count: post.likes_count + 1 }
                : post
            ),
          })),
        };
      });

      return { previousFeed };
    },
    onError: (err, postId, context) => {
      // Rollback on error
      context?.previousFeed?.forEach(([key, data]) => {
        queryClient.setQueryData(key, data);
      });
    },
  });
}
```

### Firebase for Real-time and Notifications

Firebase provides two critical services for the application:

1. **Cloud Firestore** for scalable real-time chat (ideal approach)
2. **Firebase Cloud Messaging (FCM)** for push notifications

The chat system uses Firestore's real-time listeners (`onSnapshot`) to deliver messages instantly. Messages are structured in a sub-collection pattern for optimal scalability:

```
chats/{chatId}              -- Room metadata (participants, last message, unread counts)
chats/{chatId}/messages/    -- Individual messages with pagination
users/{userId}/chats/       -- User's chat list for inbox queries
```

This structure ensures that:
- Loading a chat room only fetches the messages you need (pagination)
- Loading the inbox only reads lightweight room metadata
- Real-time listeners keep messages synchronized across devices
- Firestore's automatic scaling handles millions of messages

---

## 01-architecture -- System Design & Engineering Philosophy

This section covers the foundational architecture decisions that shape the entire application. Understanding these decisions is critical before diving into any specific feature.

### The Three-Layer Architecture in Practice

The application follows a strict three-layer architecture. Here is how data flows through the system for a typical user action:

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant Service
    participant API

    User->>Screen: Taps "Like" on a post
    Screen->>Hook: Calls onLike(postId)
    Hook->>Hook: Runs optimistic update (cache update)
    Hook->>Service: Calls postsService.likePost(postId)
    Service->>API: PATCH /posts/{id}/like
    API-->>Service: Returns updated post
    Service-->>Hook: Returns response
    Hook->>Hook: On success: invalidates related caches
    Hook->>Hook: On error: rolls back optimistic update
    Hook-->>Screen: Returns updated state
    Screen->>User: Re-renders with new like count
```

This flow ensures:
- **Instant feedback**: The like count updates immediately (optimistic UI)
- **Data consistency**: If the API call fails, the state is rolled back
- **Separation**: The screen only triggers the action; the hook handles all coordination

### Key Architecture Documents

For a complete deep dive into the architecture, read these documents in order:

| Document | What It Covers | Read This When... |
|----------|---------------|-------------------|
| [Architecture Overview](./01-architecture/01-overview.md) | Complete system diagram, tech stack, provider composition, project structure | You want to understand the big picture before diving into details |
| [Layer Architecture](./01-architecture/02-layer-architecture.md) | Strict separation rules, data flow diagrams, what belongs in each layer | You are deciding where to put new code or debugging a data flow issue |
| [Provider Composition](./01-architecture/03-provider-composition.md) | How 11+ providers are composed, ProviderComposer pattern, dependency chain | You are adding a new provider or modifying the App entry point |
| [Feature Module Structure](./01-architecture/04-feature-module-structure.md) | Why feature-first over type-first, barrel exports, shared code promotion | You are creating a new feature or reorganizing existing code |
| [Scalability Considerations](./01-architecture/05-scalability-considerations.md) | Caching strategy, pagination, offline-first, bundle optimization | You are concerned about performance at scale or planning for growth |

---

## 02-navigation -- Routing & Screen Architecture

Navigation in this application is managed by React Navigation 6 with a native stack. The navigation architecture is split into two main stacks based on authentication state.

### Navigation Flow

```
App Entry
  |
  v
NavigationContainer (with state persistence)
  |
  v
RootNavigator
  |
  |-- Guest (not authenticated)
  |     |-- Login
  |     |-- Welcome
  |     |-- SignUp
  |     |-- VerifyOTP
  |     |-- EmailVerified
  |     |-- ForgotPassword
  |     |-- ResetPassword
  |     |-- Onboarding screens (CustomizeProfile, InterestAndBio, FollowRegions, etc.)
  |
  |-- Authenticated
        |-- Main (Tab Navigator)
        |     |-- Home (Home feed)
        |     |-- Trending (Trending/hashtags)
        |     |-- RegionalStack (Regional feed)
        |     |     |-- Regional
        |     |     |-- CustomizeRegion
        |     |     |-- RegionFeed
        |     |-- Connections (Network)
        |     |-- Chat (Inbox)
        |     |-- Notifications
        |     |-- Search
        |     |-- SavedPosts
        |     |-- HashtagPosts
        |
        |-- PostDetail (modal)
        |-- EditProfile (stack)
        |-- ProfileDetail (stack)
        |-- ChatRoom (stack)
        |-- CreatePost (full-screen modal)
        |-- EditPost (full-screen modal)
```

### Key Navigation Decisions

**Header visibility control**: The header is conditionally rendered outside the navigator. It is hidden on auth screens, onboarding screens, and full-screen modals (CreatePost). This gives precise control over when the header appears without duplicating it in each screen.

**State persistence**: Navigation state is persisted to AsyncStorage with a debounce of 1 second. Sensitive route parameters are redacted before persistence. On cold start, the saved state is restored so the user returns to their last screen.

**Deep linking**: The app uses a custom URL scheme for deep linking. Push notification payloads include route data that the notification handler uses to navigate to the correct screen.

### Navigation Documents

| Document | What It Covers | Read This When... |
|----------|---------------|-------------------|
| [Routing Architecture](./02-navigation/01-routing-architecture.md) | Complete navigation tree, RootNavigator logic, state persistence | You need to understand the full navigation structure |
| [Auth Navigator](./02-navigation/02-auth-navigator.md) | Guest stack screens, flow between login/signup/onboarding | You are working on authentication screens |
| [Main Navigator](./02-navigation/03-main-navigator.md) | Tab navigator, custom footer, screen stacks | You are adding a new tab or screen |

---

## 03-state-management -- Server State & Client State

State management is split between two complementary systems. Understanding when to use each is critical.

### When to Use What

| Type of State | Tool | Reason |
|--------------|------|--------|
| Server data (posts, users, comments, notifications) | TanStack Query | Automatic caching, deduplication, retry, pagination, background refresh |
| Auth state (token, user session) | Zustand (with persist middleware) | Needs to survive app restarts, used across all features |
| UI state (scroll position, open modals, active tabs) | Zustand | Changes frequently, needs to be shared across components |
| Form state (create post, edit profile) | Local useState / React Hook Form | Ephemeral, screen-local, no need for global access |
| Theme and preferences | Zustand (with persist middleware) | Needs persistence, used globally |

### TanStack Query: The Server State Engine

TanStack Query is configured with sensible defaults:

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,    // 5 minutes -- data is fresh for 5 minutes
      gcTime: 1000 * 60 * 30,       // 30 minutes -- keep in cache after unmount
      retry: 2,                      // Retry failed requests twice
      refetchOnWindowFocus: false,   // Not needed in mobile apps
      networkMode: 'offlineFirst',    // Show cached data when offline
    },
  },
});
```

**Query Key Convention**: Query keys follow a hierarchical pattern that allows targeted invalidation:

```typescript
['feed', 'home']           // Home feed
['feed', 'regional', regionId]  // Regional feed
['feed', 'trending']       // Trending/hashtag feed
['posts', postId]          // Single post detail
['posts', postId, 'comments']  // Comments for a post
['user', userId]           // User profile
['user', 'counts']         // User notification/message counts
['chat', 'inbox']          // Chat inbox
['notifications', type]    // Notifications list
```

### Zustand Stores (Ideal Pattern)

The application should use the following Zustand stores for client state:

```typescript
// Auth Store - manages user session and token
interface AuthStore {
  token: string | null;
  user: User | null;
  isLoading: boolean;
  setToken: (token: string | null) => void;
  setUser: (user: User | null) => void;
  logout: () => void;
  hydrate: () => Promise<void>;
}

// UI Store - manages global UI state
interface UIStore {
  isHeaderVisible: boolean;
  isFooterVisible: boolean;
  activePostForEcho: Post | null;
  activePostForShare: Post | null;
  scrollTrigger: { tab: string | null; ts: number };
  setHeaderVisible: (visible: boolean) => void;
  setFooterVisible: (visible: boolean) => void;
  setActivePostForEcho: (post: Post | null) => void;
  setActivePostForShare: (post: Post | null) => void;
}

// Chat Store - manages real-time chat UI state
interface ChatStore {
  activeChatId: string | null;
  unreadCounts: Record<string, number>;
  isTyping: Record<string, boolean>;
  setActiveChatId: (chatId: string | null) => void;
  incrementUnread: (chatId: string) => void;
  resetUnread: (chatId: string) => void;
}
```

**Performance Optimization**: Use shallow selectors to prevent unnecessary re-renders:

```typescript
import { useShallow } from 'zustand/react/shallow';

// In a component -- only re-renders when these specific values change
const { isHeaderVisible, isFooterVisible } = useUIStore(
  useShallow((state) => ({
    isHeaderVisible: state.isHeaderVisible,
    isFooterVisible: state.isFooterVisible,
  }))
);
```

### State Management Documents

| Document | What It Covers | Read This When... |
|----------|---------------|-------------------|
| [TanStack Query Cache Strategy](./03-state-management/01-react-query-cache-strategy.md) | Cache configuration, query key factory, invalidation patterns | You are setting up a new query or debugging stale data |
| [Zustand Stores](./03-state-management/02-zustand-stores.md) | Store architecture, persist middleware, slice pattern | You are adding new client state or modifying existing stores |
| [Auth Context Deep Dive](./03-state-management/03-auth-context-deep-dive.md) | Token lifecycle, session restore, logout sequence | You are working on authentication or security |

---

## 04-api-services -- Network & Storage Layer

The service layer is the application's interface to the outside world. It wraps all external communication and provides a clean, consistent API for hooks to consume.

### Axios API Client

The API client is built on Axios with request/response interceptors:

```typescript
const apiClient = axios.create({
  baseURL: process.env.EXPO_PUBLIC_API_URL,
  timeout: 60000,
  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json',
  },
});

// Request interceptor -- injects auth token
apiClient.interceptors.request.use(async (config) => {
  // Check in-memory cache first for performance
  if (cachedToken) {
    config.headers.Authorization = `Bearer ${cachedToken}`;
    return config;
  }

  // Fall back to SecureStore
  const token = await SecureStore.getItemAsync('auth_token');
  if (token) {
    cachedToken = token;
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor -- handles 401 errors
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      cachedToken = null; // Clear in-memory token
      // The auth store will handle redirect to login
    }
    return Promise.reject(error);
  }
);
```

**Key design decisions**:
- Token is cached in-memory to avoid reading SecureStore on every request
- 401 responses clear the in-memory token immediately so no further requests use it
- A separate admin client exists for admin API endpoints

### Firebase Integration

Firebase provides two key services:

**Cloud Firestore for Chat (scalable approach)**:

```typescript
import { collection, query, where, orderBy, limit, onSnapshot, addDoc, serverTimestamp } from 'firebase/firestore';
import { db } from './firebaseConfig';

// Listen to messages in a chat room with pagination
export function listenToMessages(chatId: string, pageSize = 50, callback: (messages: Message[]) => void) {
  const messagesRef = collection(db, 'chats', chatId, 'messages');
  const q = query(messagesRef, orderBy('createdAt', 'desc'), limit(pageSize));

  return onSnapshot(q, (snapshot) => {
    const messages = snapshot.docs.map((doc) => ({
      id: doc.id,
      ...doc.data(),
    })) as Message[];
    callback(messages.reverse());
  });
}

// Send a message
export async function sendMessage(chatId: string, senderId: string, text: string) {
  const messagesRef = collection(db, 'chats', chatId, 'messages');
  return addDoc(messagesRef, {
    senderId,
    text,
    createdAt: serverTimestamp(),
    readBy: [senderId],
  });
}
```

**Firebase Cloud Messaging for Push Notifications**:

```typescript
import * as Notifications from 'expo-notifications';
import { Platform } from 'react-native';

// Configure notification handler
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
  }),
});

// Register for push notifications
export async function registerForPushNotifications(): Promise<string | undefined> {
  // 1. Request permission
  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') return undefined;

  // 2. Get Expo push token
  const tokenData = await Notifications.getExpoPushTokenAsync({
    projectId: process.env.EXPO_PUBLIC_FIREBASE_PROJECT_ID,
  });

  // 3. Send token to backend
  await profileService.updatePushToken(tokenData.data);

  return tokenData.data;
}
```

### Storage Strategy

The application uses a two-tier storage system:

| Data Type | Storage | Reason |
|-----------|---------|--------|
| Auth token (JWT) | expo-secure-store | Encrypted at rest, hardware-backed keystore |
| User profile (cached) | AsyncStorage | Read frequently, not sensitive |
| TanStack Query cache | AsyncStorage (persister) | Survives app restarts for instant loading |
| Navigation state | AsyncStorage | Restore last screen on cold start |
| UI preferences | AsyncStorage | Theme, date ranges, dismissed warnings |

### API Services Documents

| Document | What It Covers | Read This When... |
|----------|---------------|-------------------|
| [API Client Architecture](./04-api-services/01-api-client-architecture.md) | Axios configuration, interceptors, dual client pattern | You are adding a new API endpoint or debugging requests |
| [Token Management](./04-api-services/02-token-management.md) | In-memory cache, SecureStore, 401 handling | You are working on authentication or security |
| [Storage Strategy](./04-api-services/03-storage-strategy.md) | Data classification, SecureStore vs AsyncStorage | You are deciding where to store new data |
| [Firebase Integration](./04-api-services/04-firebase-integration.md) | Firestore chat architecture, FCM push notifications | You are implementing real-time features |

---

## 05-authentication -- Auth & User Lifecycle

Authentication is the foundation of the application. Every authenticated request depends on a robust auth system.

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant SecureStore
    participant API
    participant Firebase

    User->>App: Opens app
    App->>SecureStore: Read auth_token
    alt Token exists
        SecureStore-->>App: Return token
        App->>API: GET /user?basic_info=1 (with Bearer token)
        API-->>App: Return user profile
        App->>App: Navigate to Main screen
    else No token
        SecureStore-->>App: Return null
        App->>App: Navigate to Login screen
    end

    User->>App: Enters credentials
    App->>API: POST /auth/login
    API-->>App: Return JWT token + user data
    App->>SecureStore: Save token
    App->>AsyncStorage: Save user profile
    App->>App: Navigate to Main screen
```

### Authentication Methods

The application supports two authentication methods:

1. **Email/Password Registration**: Users sign up with email, verify via OTP sent to their email, and complete an onboarding flow (profile customization, interests, regions, people discovery).

2. **Google OAuth**: Users authenticate with their Google account. The OAuth flow uses `expo-auth-session` to open a browser window, complete the Google OAuth flow, and receive an authorization code that is exchanged for a JWT.

### Onboarding Flow

New users go through a multi-step onboarding process:

```
1. Welcome -> 2. Profile Customization -> 3. Interests & Bio
   -> 4. Follow Regions -> 5. Search People -> 6. Registration Success
```

Each step collects specific information and updates the user's profile server-side. The onboarding state is tracked so users can resume from where they left off if they close the app mid-flow.

### Authentication Documents

| Document | What It Covers | Read This When... |
|----------|---------------|-------------------|
| [Auth Flow Overview](./05-authentication/01-auth-flow-overview.md) | Complete auth flow diagram, two auth methods, token architecture | You need to understand the full authentication system |
| [Email/Phone Authentication](./05-authentication/02-email-phone-authentication.md) | Login/signup forms, OTP verification, form validation | You are building or debugging credential-based auth |
| [Google Authentication](./05-authentication/03-google-authentication.md) | Google OAuth flow, token exchange, profile mapping | You are implementing social login |
| [Session Restore Flow](./05-authentication/04-session-restore-flow.md) | Cold start token hydration, stub profile pattern | You are debugging session persistence |
| [Registration Onboarding](./05-authentication/05-registration-onboarding-flow.md) | 7-step wizard, profile completion state | You are working on the onboarding experience |
| [Logout Cleanup](./05-authentication/06-logout-cleanup.md) | Multi-step cleanup, cache clearing, FCM token deletion | You are working on security or account management |

---

## 06-features -- Feature Modules Deep Dive

The application has seven major feature modules. Each module is self-contained with its own components, hooks, screens, services, and styles.

### 06.1 Feed System

The feed system is the core content discovery mechanism. It has four distinct feed types:

**Home Feed**: The primary feed showing posts from users the current user follows. It uses cursor-based pagination with TanStack Query's `useInfiniteQuery`. Posts are fetched in pages of 20, and the feed auto-refreshes on pull-to-refresh.

```typescript
// Feed query with infinite scroll
const useHomeFeed = () => {
  return useInfiniteQuery({
    queryKey: ['feed', 'home'],
    queryFn: ({ pageParam }) => feedService.getHomeFeed(pageParam),
    getNextPageParam: (lastPage) => lastPage.next_cursor,
    staleTime: 1000 * 60 * 2,
  });
};
```

**Regional Feed**: Content tagged with specific geographic regions. Users select regions they are interested in during onboarding and can customize their regional preferences.

**Trending Feed**: Posts organized by trending hashtags. The trending algorithm considers post velocity (recent likes, comments, shares) to determine what is popular.

**Saved Posts**: A personal collection of posts the user has bookmarked for later viewing.

### 06.2 Posts System

Posts are the primary content unit. Each post can contain text, images, videos, hashtags, and mentions.

**Post Creation Flow**:
1. User taps the create post button (floating action in footer)
2. A full-screen modal opens with a text input, media picker, and options
3. User can add hashtags (with autocomplete suggestions) and mention other users
4. User can select a region to target the post geographically
5. Media is uploaded with progress tracking
6. Post is submitted and appears in the feed

**Post Interactions**:

| Interaction | Type | Behavior |
|------------|------|----------|
| Like | Toggle | Optimistic update, heart animation |
| Comment | Creation | Opens post detail, real-time updates |
| Save | Toggle | Bookmark for later |
| Share | Action | Generate share link, native share sheet |
| Echo (Repost) | Creation | Share someone else's post to your followers |
| Report | Flag | Submit to moderation |
| Hide | Action | Remove from feed |

```typescript
// Like mutation with optimistic update
const useLikePost = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (postId: string) => postsService.likePost(postId),
    onMutate: async (postId) => {
      await queryClient.cancelQueries({ queryKey: ['feed'] });
      const previousQueries = queryClient.getQueriesData({ queryKey: ['feed'] });

      queryClient.setQueriesData({ queryKey: ['feed'] }, (old: any) => {
        if (!old?.pages) return old;
        return {
          ...old,
          pages: old.pages.map((page: any) => ({
            ...page,
            data: page.data.map((post: Post) =>
              post.id === postId
                ? { ...post, is_liked: !post.is_liked, likes_count: post.is_liked ? post.likes_count - 1 : post.likes_count + 1 }
                : post
            ),
          })),
        };
      });

      return { previousQueries };
    },
    onError: (err, postId, context) => {
      context?.previousQueries?.forEach(([key, data]) => {
        queryClient.setQueryData(key, data);
      });
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['feed'] });
    },
  });
};
```

### 06.3 Chat System (Firebase Real-time)

The chat system is the most architecturally sophisticated feature. It uses Firebase Cloud Firestore for scalable real-time messaging.

**Architecture**:

```
Chat Room (Firestore sub-collection)
  |
  |-- chatId (document)
  |     |-- participants: [userId1, userId2]
  |     |-- lastMessage: { text, senderId, timestamp }
  |     |-- unreadCount: { userId1: 2, userId2: 0 }
  |
  |-- messages (sub-collection)
        |-- messageId (document)
        |     |-- senderId: string
        |     |-- text: string
        |     |-- createdAt: timestamp
        |     |-- readBy: [userId1]
        |     |-- type: 'text' | 'image' | 'post'
```

**Why Firestore over Realtime Database for this use case?**

| Feature | Firestore | Realtime Database |
|---------|-----------|-------------------|
| Data model | Collections and documents | Single JSON tree |
| Querying | Rich, indexed queries | Limited, shallow queries |
| Scaling | Automatic horizontal scaling | Limited to ~200k concurrent connections |
| Security rules | More granular | Simpler but less powerful |
| Offline support | Excellent | Excellent |
| Best for | Complex apps with structured data | Simple real-time sync |

Firestore's sub-collection pattern allows paginating messages efficiently. Loading a chat room only fetches the most recent 50 messages. As the user scrolls up, older messages are fetched in batches.

**Real-time listener pattern**:

```typescript
import { collection, query, orderBy, limit, onSnapshot, FirestoreError } from 'firebase/firestore';

export function useFirestoreMessages(chatId: string, pageSize: number = 50) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [error, setError] = useState<FirestoreError | null>(null);

  useEffect(() => {
    if (!chatId) return;

    const messagesRef = collection(db, 'chats', chatId, 'messages');
    const q = query(messagesRef, orderBy('createdAt', 'desc'), limit(pageSize));

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => {
        const newMessages = snapshot.docs
          .map((doc) => ({
            id: doc.id,
            ...doc.data(),
            createdAt: doc.data().createdAt?.toMillis() ?? Date.now(),
          } as Message))
          .reverse();

        setMessages(newMessages);
        setError(null);
      },
      (err) => {
        setError(err);
      }
    );

    return unsubscribe;
  }, [chatId, pageSize]);

  return { messages, error, isLoading: messages.length === 0 && !error };
}
```

**Hybrid API + Firebase approach**: The current implementation uses both a REST API (via `chatService`) and Firebase Realtime Database. Messages are sent via REST API for guaranteed delivery and persisted server-side, while Firebase provides real-time synchronization. The `useChatRoom` hook merges messages from both sources, deduplicating by UUID.

### 06.4 Profile System

User profiles display user information, posts, and social stats. The profile screen has three tabs:

1. **Posts**: Grid view of the user's posts
2. **Images**: Grid view of the user's image posts
3. **Videos**: Grid view of the user's video posts

Profile editing includes:
- Avatar/photo updates with image picker
- Bio and personal information
- Interest selection with searchable tags
- Privacy settings
- Username changes
- Account deletion

### 06.5 Notifications

The notification system combines push notifications (FCM) with in-app notification state.

**Architecture**:

```
FCM Push Notification
  |
  |-- App in foreground: Show in-app banner via expo-notifications
  |-- App in background: OS shows notification
  |-- App closed: OS shows notification
  |
  User taps notification
  |
  |-- Parse notification data (type, targetId)
  |-- Navigate to relevant screen
  |-- Mark notification as read via API
  |-- Refetch notification list
```

**Notification types**:
- New follower
- Post like
- Comment on post
- Reply to comment
- New message
- Echo (repost)
- Follow request

```typescript
// Notification deep linking handler
Notifications.addNotificationResponseReceivedListener((response) => {
  const { type, targetId } = response.notification.request.content.data;

  switch (type) {
    case 'like':
    case 'comment':
      navigation.navigate('PostDetail', { postId: targetId });
      break;
    case 'follow':
      navigation.navigate('ProfileDetail', { userId: targetId });
      break;
    case 'message':
      navigation.navigate('ChatRoom', { userId: targetId });
      break;
  }
});
```

### 06.6 Search

The search system has two modes:

1. **User search**: Search for users by name or username. Results are displayed as user cards with avatar, name, and follow button.
2. **Hashtag search**: Search for hashtags. Results show the hashtag with post count and a preview of recent posts.

Search uses a debounced input (300ms) to avoid excessive API calls while typing.

### 06.7 Connections

The connections system manages the social graph. Users can:
- Follow and unfollow other users
- View their followers and following lists
- See mutual connections
- Block and report users

```typescript
const useFollowUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (userId: string) => connectionService.followUser(userId),
    onMutate: async (userId) => {
      await queryClient.cancelQueries({ queryKey: ['user', userId] });
      // Optimistic: mark as following
      queryClient.setQueryData(['user', userId], (old: any) => ({
        ...old,
        is_following: true,
        followers_count: (old?.followers_count ?? 0) + 1,
      }));
    },
    onError: (err, userId) => {
      queryClient.invalidateQueries({ queryKey: ['user', userId] });
    },
  });
};
```

### Feature Documents

| Document | What It Covers |
|----------|---------------|
| [Feed Overview](./06-features/01-feed/01-overview.md) | Home feed, regional feed, trending feed, saved posts |
| [Feed Data Flow](./06-features/01-feed/02-feed-data-flow.md) | Feed hooks, infinite query, caching, pagination |
| [Regional Feed](./06-features/01-feed/03-regional-feed.md) | Location-based content, region selection |
| [Trending & Hashtags](./06-features/01-feed/04-trending-hashtags.md) | Hashtag system, trending algorithm |
| [Posts Overview](./06-features/02-posts/01-overview.md) | Post creation, detail, interactions, media |
| [Post Creation](./06-features/02-posts/02-post-creation.md) | Multi-step creation, media upload, hashtags, mentions |
| [Post Interactions](./06-features/02-posts/03-post-interactions.md) | Like, save, share, echo, report, hide |
| [Comments System](./06-features/02-posts/04-comments-system.md) | Comment CRUD, replies, real-time |
| [Media Handling](./06-features/02-posts/05-media-handling.md) | Image/video upload, picker, manipulation |
| [Chat Overview](./06-features/03-chat/01-overview.md) | Firebase real-time chat, inbox, chat rooms |
| [Real-time Messaging](./06-features/03-chat/02-real-time-messaging.md) | Firestore listeners, message sending, read receipts |
| [Chat Hooks](./06-features/03-chat/03-chat-hooks.md) | useChatInbox, useChatRoom, useRealtimeMessages |
| [Message Sync](./06-features/03-chat/04-message-sync.md) | Hybrid API + Firebase, deduplication, offline queue |
| [Profile Overview](./06-features/04-profile/01-overview.md) | User profile, edit, interests, privacy |
| [User Profile](./06-features/04-profile/02-user-profile.md) | Header, stats, tabs, post grid, network modals |
| [Edit Profile](./06-features/04-profile/03-edit-profile.md) | Form architecture, image picking, validation |
| [Interests System](./06-features/04-profile/04-interests-system.md) | Interest selection, data flow |
| [Push Notifications](./06-features/05-notifications/01-push-notifications.md) | FCM integration, token registration, permissions |
| [Notification System](./06-features/05-notifications/02-notification-system.md) | In-app list, unread counts, mark as read |
| [Search System](./06-features/06-search/01-search-system.md) | User search, hashtag search, debounce |
| [Connections System](./06-features/07-connections/01-connections-system.md) | Follow/unfollow, network lists |

---

## 07-ui-design-system -- Visual Language & Components

The design system is built on a token-based architecture. All visual properties (colors, typography, spacing, radii, shadows, gradients) are defined in a single `tokens.js` file and imported wherever needed.

### Design Tokens

```typescript
// Design token structure
export const colors = {
  // Brand Colors (example values — replace with your brand palette)
  primary: '#BRAND_PRIMARY',
  secondary: '#BRAND_SECONDARY',
  accent: '#BRAND_ACCENT',
  background: '#BG_LIGHT',
  heading: '#TEXT_DARK',
  body: '#TEXT_MEDIUM',
  error: '#ERROR_RED',
  success: '#SUCCESS_GREEN',
};

export const fonts = {
  bold: 'PrimaryFont-Bold',
  semiBold: 'PrimaryFont-SemiBold',
  medium: 'PrimaryFont-Medium',
  regular: 'PrimaryFont-Regular',
};

export const spacing = {
  xs: 4, sm: 8, md: 16, lg: 24, xl: 32,
};

export const radii = {
  xs: 4, sm: 8, md: 12, lg: 16, xl: 20, pill: 100,
};
```

### Component Architecture

Components are organized by atomic design principles:

- **UI Components** (`src/components/ui/`): Buttons, inputs, modals, navigation, pickers, display components
- **Common Components** (`src/components/common/`): Layouts, error boundaries, empty states
- **Skeletons** (`src/components/skeletons/`): Loading placeholders for every screen
- **Feature Components** (`src/features/*/components/`): Feature-specific UI

### Design System Documents

| Document | What It Covers |
|----------|---------------|
| [Design Tokens](./07-ui-design-system/01-design-tokens.md) | Complete design token reference |
| [Component Library](./07-ui-design-system/02-component-library.md) | All UI components with usage examples |
| [Responsive Layout](./07-ui-design-system/03-responsive-layout-system.md) | Scaling utilities, ScreenWrapper, safe area |
| [Skeleton Loading](./07-ui-design-system/04-skeleton-loading.md) | Shimmer pattern, skeleton components |
| [Reusable Patterns](./07-ui-design-system/05-reusable-patterns.md) | Toast, Header/Footer, EmptyState, Error boundary |

---

## 08-hooks-and-patterns -- Custom Hooks Architecture

Hooks are the backbone of the business logic layer. They orchestrate data fetching, state management, side effects, and user interactions.

### Hook Categories

| Category | Location | Purpose |
|----------|----------|---------|
| Feature Orchestrators | `src/features/*/hooks/` | Compose multiple sub-hooks into a clean API for screens |
| Sub-hooks | `src/features/*/hooks/` | Single responsibility (query, mutation, data transformation) |
| Shared Hooks | `src/hooks/` | Reusable across features (auth, push notifications) |

### Orchestrator Pattern

```typescript
// Example orchestrator hook
const useFeedScreen = () => {
  const { data, fetchNextPage, hasNextPage, isLoading, refetch } = useHomeFeed();
  const { isHeaderVisible, isFooterVisible, handleScroll } = useScrollBehavior();
  const { showCreatePost } = useNavigation();

  return {
    posts: data?.pages.flatMap(page => page.data) ?? [],
    isLoading,
    isHeaderVisible,
    isFooterVisible,
    onEndReached: fetchNextPage,
    onRefresh: refetch,
    onCreatePost: showCreatePost,
    handleScroll,
    hasMore: hasNextPage,
  };
};
```

### Hook Documents

| Document | What It Covers |
|----------|---------------|
| [Custom Hooks Overview](./08-hooks-and-patterns/01-custom-hooks-overview.md) | Hook categories, design principles |
| [Data Fetching Hooks](./08-hooks-and-patterns/02-data-fetching-hooks.md) | Query patterns, infinite scroll, mutations |
| [Scroll Management](./08-hooks-and-patterns/03-scroll-management.md) | Header/footer hide, scroll-to-top, scroll locking |

---

## 09-performance-optimization -- Speed & Efficiency

Performance is a first-class concern. The application uses multiple strategies to ensure smooth scrolling, fast load times, and efficient network usage.

### Multi-Tier Caching

1. **TanStack Query Cache**: Server data cached with configurable stale times
2. **AsyncStorage Persistence**: Query cache persists across app restarts
3. **Cache Purge**: Automatic cache clearing every 48 hours to prevent stale data accumulation

```typescript
// Automatic cache purge on app start
useEffect(() => {
  const checkCachePurge = async () => {
    const lastPurge = await AsyncStorage.getItem('CACHE_LAST_PURGE');
    const now = Date.now();

    if (!lastPurge || now - parseInt(lastPurge) > 48 * 60 * 60 * 1000) {
      queryClient.clear(); // Clear all cached queries
      await AsyncStorage.setItem('CACHE_LAST_PURGE', now.toString());
    }
  };
  checkCachePurge();
}, []);
```

### FlashList Optimization

The app uses `@shopify/flash-list` for all list views. FlashList is significantly faster than FlatList for large datasets due to its recycling mechanism.

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}     // Helps with initial render
  drawDistance={3000}         // Pre-render items outside viewport
  keyExtractor={(item) => item.id}
  onEndReached={fetchMore}
  onEndReachedThreshold={0.5}
  removeClippedSubviews={true} // Memory optimization
/>
```

### Performance Documents

| Document | What It Covers |
|----------|---------------|
| [Caching Strategy](./09-performance/01-caching-strategy.md) | Multi-tier caching, stale-while-revalidate, cache purge |
| [FlashList Optimization](./09-performance/02-flash-list-optimization.md) | Configuration, estimated sizes, draw distance |
| [Bundle Optimization](./09-performance/03-bundle-optimization.md) | Font loading, tree shaking, dependency management |
| [Network Optimization](./09-performance/04-network-optimization.md) | Axios interceptors, retry strategy, offline behavior |

---

## 10-security -- Protection & Privacy

Security is implemented at multiple layers to protect user data and ensure secure communication.

### Token Security

- JWTs are stored in **expo-secure-store** (hardware-backed encryption on iOS, encrypted SharedPreferences on Android)
- An in-memory cache avoids reading from SecureStore on every API request
- On 401 responses, the in-memory cache is immediately cleared
- On logout, tokens are deleted from both in-memory and SecureStore

### Screen Capture Protection

The app implements screen capture prevention on sensitive screens using a reference counting pattern. When a protected screen mounts, it increments a counter and enables `ScreenCapture.preventScreenCaptureAsync()`. When all protected screens unmount, it re-enables screen capture.

### Security Documents

| Document | What It Covers |
|----------|---------------|
| [Data Security](./10-security/01-data-security.md) | Data classification, encryption, storage security |
| [Token Management](./10-security/02-token-management.md) | JWT lifecycle, in-memory cache, 401 handling |

---

## 11-testing -- Quality Assurance

The testing strategy focuses on unit tests and hook tests. The goal is to test business logic in isolation without UI dependencies.

### Testing Architecture

```typescript
// Example hook test pattern
import { renderHook, act, waitFor } from '@testing-library/react-native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

it('should fetch feed posts', async () => {
  const { result } = renderHook(() => useHomeFeed(), {
    wrapper: createWrapper(),
  });

  expect(result.current.isLoading).toBe(true);

  await waitFor(() => expect(result.current.isLoading).toBe(false));

  expect(result.current.posts).toBeDefined();
  expect(Array.isArray(result.current.posts)).toBe(true);
});
```

### Testing Documents

| Document | What It Covers |
|----------|---------------|
| [Testing Strategy](./11-testing/01-testing-strategy.md) | Jest setup, test types, mocking, coverage |

---

## 12-backend -- Server-Side Architecture

While this repository is the frontend, understanding the backend API contract is essential for development.

### API Design Principles

- RESTful endpoints with consistent response format
- JWT-based authentication with Bearer tokens
- Pagination via cursor or page-number parameters
- Standardized error responses with status codes

### Backend Documents

| Document | What It Covers |
|----------|---------------|
| [API Design](./12-backend/01-api-design.md) | All endpoints, request/response formats, WebSocket events |
| [Database Schema](./12-backend/02-database-schema.md) | Entity relationship diagram, core models, indexing |

---

## How to Read This Documentation

**For architecture understanding**: Start at [01-architecture/01-overview.md](./01-architecture/01-overview.md), then [02-layer-architecture.md](./01-architecture/02-layer-architecture.md), then follow the data flow to [03-state-management/01-react-query-cache-strategy.md](./03-state-management/01-react-query-cache-strategy.md).

**For feature implementation**: Start at the feature overview (e.g. [06-features/01-feed/01-overview.md](./06-features/01-feed/01-overview.md)), then dive into hooks, components, and services from the internal links.

**For the chat system**: Read [06-features/03-chat/01-overview.md](./06-features/03-chat/01-overview.md) first for architecture, then [04-api-services/04-firebase-integration.md](./04-api-services/04-firebase-integration.md) for Firebase setup.

**For the design system**: Read [07-ui-design-system/01-design-tokens.md](./07-ui-design-system/01-design-tokens.md) and [02-component-library.md](./07-ui-design-system/02-component-library.md).

**For state management**: Read [03-state-management/01-react-query-cache-strategy.md](./03-state-management/01-react-query-cache-strategy.md) for server state and [02-zustand-stores.md](./03-state-management/02-zustand-stores.md) for client state.

---

## Tech Stack Summary

| Layer | Technology | Purpose | Key Doc |
|-------|-----------|---------|---------|
| Framework | React Native / Expo | Cross-platform mobile runtime | [Architecture](./01-architecture/01-overview.md) |
| Language | JavaScript (JS) with TypeScript patterns | Application logic | [Layer Architecture](./01-architecture/02-layer-architecture.md) |
| Navigation | React Navigation 6 | Stack, tab, and deep linking | [Routing](./02-navigation/01-routing-architecture.md) |
| Server State | TanStack Query 5 | API caching, pagination, synchronization | [Cache Strategy](./03-state-management/01-react-query-cache-strategy.md) |
| Client State | Zustand (with persist middleware) | Auth, UI, preferences, client-only state | [Zustand Stores](./03-state-management/02-zustand-stores.md) |
| Real-time Chat | Firebase Cloud Firestore | Scalable real-time messaging | [Chat Architecture](./06-features/03-chat/01-overview.md) |
| Push Notifications | Firebase Cloud Messaging + expo-notifications | Push notification lifecycle | [Push Notifications](./06-features/05-notifications/01-push-notifications.md) |
| Secure Storage | expo-secure-store | Encrypted token storage | [Storage Strategy](./04-api-services/03-storage-strategy.md) |
| Cache Storage | AsyncStorage | Query cache, navigation state, preferences | [Storage Strategy](./04-api-services/03-storage-strategy.md) |
| Styling | StyleSheet + theme tokens object | Design system and visual language | [Design Tokens](./07-ui-design-system/01-design-tokens.md) |
| HTTP | Axios | API communication with interceptors | [API Client](./04-api-services/01-api-client-architecture.md) |
| Lists | @shopify/flash-list | High-performance list rendering | [FlashList](./09-performance/02-flash-list-optimization.md) |
| Maps | react-native-maps | Geographic features | [Regional Feed](./06-features/01-feed/03-regional-feed.md) |
| Fonts | expo-font (PrimaryFont, SecondaryFont) | Typography system | [Design Tokens](./07-ui-design-system/01-design-tokens.md) |
| Testing | Jest + React Native Testing Library | Unit and hook testing | [Testing Strategy](./11-testing/01-testing-strategy.md) |

---

## Architecture Principles

1.  **Feature-First Organization** -- Every feature is a self-contained module with its own components, hooks, screens, and services. Related code stays together. See [Feature Module Structure](./01-architecture/04-feature-module-structure.md).

2.  **Separation of Concerns** -- Screens never call APIs directly. Services never import hooks. Each layer communicates only with the layer below. See [Layer Architecture](./01-architecture/02-layer-architecture.md).

3.  **Server State as Source of Truth** -- TanStack Query manages all server-derived state. No duplicating server data in client stores. See [Cache Strategy](./03-state-management/01-react-query-cache-strategy.md).

4.  **Zustand for Client State** -- Zustand handles auth, UI, and preferences. Its lightweight API and persist middleware make it ideal for React Native. See [Zustand Stores](./03-state-management/02-zustand-stores.md).

5.  **Optimistic UI** -- Cache updates optimistically before the server confirms, then rolls back on error. Every interaction feels instant. See [Post Interactions](./06-features/02-posts/03-post-interactions.md).

6.  **Composable Hooks** -- Feature hooks are composed from focused sub-hooks. Each sub-hook has a single responsibility. See [Hook Architecture](./08-hooks-and-patterns/01-custom-hooks-overview.md).

7.  **Design Token System** -- All visual properties come from a single theme object. No magic values in components. See [Design Tokens](./07-ui-design-system/01-design-tokens.md).

8.  **Offline Resilience** -- The app works gracefully with or without connectivity. Cached data is shown immediately; writes are queued and replayed. See [Network Optimization](./09-performance/04-network-optimization.md).

9.  **Firebase for Real-time** -- Cloud Firestore provides scalable real-time synchronization for chat without maintaining custom WebSocket infrastructure. See [Firebase Integration](./04-api-services/04-firebase-integration.md).

10. **Performance First** -- FlashList for lists, aggressive caching, lazy loading, and optimized bundle size ensure the app feels fast on any device. See [Performance Optimization](./09-performance/01-caching-strategy.md).
