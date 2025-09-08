# Feature Module Structure -- Why Grouping by Feature Beats Grouping by Type

## The Folder Structure Decision

Every React Native project faces a decision early on: how to organize files. Two approaches dominate:

**Type-first** (group by technical role):
```
components/AuthButton.js
hooks/useAuth.js
screens/LoginScreen.js
services/authService.js
```

**Feature-first** (group by business domain):
```
features/auth/
  components/AuthButton.js
  hooks/useAuth.js
  screens/LoginScreen.js
  services/authService.js
```

The project chose feature-first. Here is why.

## The Problem With Type-First

In a type-first structure, building a single feature requires jumping across 5-6 folders. You open `screens/LoginScreen.js`, which imports from `hooks/useAuth.js`, which imports from `services/authService.js`, which uses constants from `constants/api.js`. The feature is scattered across the filesystem.

For a small app (10 files), this is fine. For an app with 200+ files (as this one has), it becomes a productivity tax. Every context switch between folders costs focus. The cognitive load of remembering where each file lives adds up.

More critically, when you need to change how authentication works, you touch files in 5 different folders. A pull request for a single feature touches `screens/`, `hooks/`, `services/`, `constants/`, and `components/`. The reviewer has to understand how files in 5+ directories relate to each other.

## Why Feature-First Works Better

In a feature-first structure, everything related to authentication lives in one folder:

```
src/features/auth/
  components/       # Auth-specific UI (OTPInput, AuthLayout, StepIndicator)
  hooks/            # Auth-specific logic (useLogin, useRegister, useOtp)
  screens/          # Full screens (Login, SignUp, VerifyOTP, Welcome)
  services/         # Auth API calls (authService)
  styles/           # Auth-specific styles (loginStyles, signUpStyles)
  index.js          # Public exports (barrel file)
```

To understand how authentication works, you open `src/features/auth/` and read the files. The structure tells you the story: there are hooks for login and registration, services for API calls, components for OTP input and layout, and screens that compose everything together.

**This is not about code organization. It is about cognitive load.** When you reduce the number of directories a developer needs to keep in their head, they can focus on the actual problem.

### The Feature Module Pattern

Each feature module follows a consistent structure:

```
features/{feature-name}/
  components/     -- Feature-specific UI components
  hooks/          -- Feature-specific hooks (orchestrators + sub-hooks)
  screens/        -- Full screen components
  services/       -- Feature-specific API service calls
  styles/         -- Feature-specific stylesheets
  assets/         -- Feature-specific assets (icons, images)
  index.js        -- Barrel file exporting public API
```

Not every feature has all these directories. A feature only includes the directories it needs. The pattern is a guideline, not a rigid rule.

## Complete Feature Module Map

Here is every feature module in the application with its responsibilities:

| Feature | Directory | Key Files | Responsibility |
|---------|-----------|-----------|----------------|
| Auth | `src/features/auth/` | Login, SignUp, VerifyOTP, ForgotPassword, CustomizeProfile, FollowRegions | User authentication, registration, onboarding |
| Feed | `src/features/feed/` | HomeScreen, RegionalFeedScreen, TrendingScreen, SavedPostsScreen | Content discovery and feed rendering |
| Posts | `src/features/posts/` | CreatePostScreen, PostDetailScreen, PostCard, Comments | Post CRUD, interactions, media, comments |
| Chat | `src/features/chat/` | InboxScreen, ChatRoomScreen, MessageBubble, ChatInput | Real-time messaging |
| Profile | `src/features/profile/` | UserProfileDetailScreen, EditProfileScreen, ProfileEditForm | User profiles, editing, interests |
| Notifications | `src/features/notifications/` | NotificationScreen, NotificationItem | Push and in-app notifications |
| Search | `src/features/search/` | SearchScreen, HashtagScreen, SearchUserCard | User and hashtag search |
| Connections | `src/features/connections/` | ConnectionsScreen, UserListCard | Follow/unfollow, network lists |

## The Composable Hook Architecture Within Features

Each feature follows an internal pattern where a main orchestrator hook composes smaller, focused hooks:

```mermaid
flowchart TD
    O["useFeedScreen (orchestrator)"] --> Q["useUnifiedFeed\nData fetching with TanStack Query"]
    O --> S["useScrollBehavior\nHeader/footer hide on scroll"]
    O --> N["useNavigation\nNavigate to post detail, profile"]
    Q --> T["feedService.getHomePosts\nService layer"]
```

```mermaid
flowchart TD
    O2["useChatRoom (orchestrator)"] --> Q2["useMessagesQuery\nREST API message fetching"]
    O2 --> R["useRealtimeMessages\nFirebase real-time listener"]
    O2 --> M["useMemo\nMerge & deduplicate messages"]
    Q2 --> S2["chatService.getMessages\nService layer"]
    R --> FB["Firebase Realtime DB\nonChildAdded listener"]
```

The orchestrator does not implement logic -- it delegates to sub-hooks and composes their return values into a clean API for the screen.

## What About Shared Code?

A common concern with feature-first is duplication. Two features might need similar functionality. Do you duplicate the code?

The answer is to promote shared code to the global directories:

```
src/
  components/
    ui/              -- Reusable UI primitives (Button, Input, Modal, FlashList)
    common/          -- Shared layout components (ScreenWrapper, ErrorBoundary)
    skeletons/       -- Shared skeleton loading states
    layout/          -- Header, footer, feature layout
  hooks/
    useAuth.js       -- Auth state (used by auth, posts, chat, profile)
    usePushNotifications.js  -- Push notification registration (used by notifications)
    useScrollStore.js         -- Scroll behavior state
    useUserCounts.js          -- User count data
  services/
    apiClient.js     -- Axios instance (used by every feature)
    queryClient.js   -- TanStack Query client
    routes.js        -- API route constants
    storageService.js -- SecureStore wrapper
    firebaseConfig.js -- Firebase initialization
  utils/
    responsive.js    -- Responsive scaling utilities
    dateUtils.js     -- Date formatting
    textProcessor.js -- Text parsing (hashtags, mentions)
    authHelpers.js   -- Auth error parsing
```

**The rule of thumb**: If the same function or hook is used by three or more features, promote it to a global directory. Otherwise, keep it local. Premature extraction creates abstractions that fit no use case well.

## The Barrel File Pattern

Each feature has a barrel file (`index.js`) that exports everything external consumers need:

```javascript
// src/features/auth/index.js
export {
  Login, SignUp, VerifyOTP, Welcome,
  RegistrationSuccess, ForgotPassword, ResetPassword,
  EmailVerified, CustomizeProfile, InterestAndBio,
  FollowRegions, SearchPeople, ProfileSetupFinal
} from './screens';

export { useLogin, useRegister, useOtp, useLoginForm, useSignUpForm } from './hooks';

export { authService } from './services';
```

External features and navigators import from the barrel, not from deep paths:

```javascript
import { Login } from '@/features/auth';  // Clean

// Avoid:
import Login from '@/features/auth/screens/Login';
```

This creates a clear public API for each feature. Internal restructuring does not affect consumers as long as the barrel exports remain the same.

### Global Barrel Files

The project also has global barrel files that re-export from across the project:

```javascript
// src/features/index.js -- Re-exports all features
export * from './auth';
export * from './feed';
export * from './chat';
export * from './profile';
export * from './notifications';
export * from './search';
```

```javascript
// src/services/index.js -- Re-exports shared services
export * from './apiClient';
export * from './storageService';
```

These global barrel files provide a single import point for common dependencies.

## Q&A

**Q: Feature-first works for a mobile app. Would you use the same structure for a web app built with React?**

A: Yes. Feature-first is not mobile-specific. Any medium-to-large React application benefits from grouping by domain. The file organization concerns are the same: reducing cognitive load, isolating change, and creating clear ownership boundaries.

**Q: How do you handle cross-feature dependencies? For example, the chat feature needs to show user profiles.**

A: Through the navigation system and shared hooks. The chat feature navigates to the profile detail screen using React Navigation. The shared `useAuth` hook (in `src/hooks/`) handles auth checking. The features remain independent -- they depend on shared utilities and navigation, not on each other's internal structure.

**Q: What happens when a feature grows too large? Say, posts has 15 hooks and 30 components.**

A: Split it into sub-features. If posts becomes too large, it might become `posts/creation/`, `posts/detail/`, and `posts/interactions/`. The split is driven by the same reasoning as the original feature-first decision -- when a folder becomes hard to navigate, it is time to subdivide.

**Q: How do you handle styles that are shared across features?**

A: Shared styles go in `src/styles/` (design tokens) and `src/styles/components/` (shared component styles). Feature-specific styles stay in the feature folder's `styles/` directory. Only promote a style to global when it is used by three or more features.

---

**Related**: [Architecture Overview](../01-architecture/01-overview.md), [Hook Architecture](../08-hooks-and-patterns/01-custom-hooks-overview.md), [Layer Architecture](./02-layer-architecture.md)

*The feature-first structure is widely used in production React applications. Companies like AWS, Uber, and Airbnb have published case studies on their migration from type-first to feature-first organization. The reasoning is the same across all of them: code organized by business domain is easier to own, change, and reason about than code organized by technical role.*
