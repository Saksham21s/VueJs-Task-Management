# Routing Architecture

## Navigation Tree Overview

The application uses React Navigation 6 with a native stack navigator. The navigation tree is split by authentication state -- unauthenticated users see auth screens, authenticated users see the main app with tab navigation.

```mermaid
flowchart TD
    App[App.js Entry Point] --> NC[NavigationContainer]
    NC --> RN[RootNavigator]

    RN --> DECISION{isAuthenticated?}

    DECISION -->|No| GUEST[Guest Stack]
    DECISION -->|Yes| AUTH[Auth Stack]

    subgraph GUEST["Guest Stack"]
        L[Login]
        W[Welcome]
        SU[SignUp]
        VO[VerifyOTP]
        EV[EmailVerified]
        FP[ForgotPassword]
        RP[ResetPassword]
        CP[CustomizeProfile]
        IB[InterestAndBio]
        FR[FollowRegions]
        RS[RegistrationSuccess]
        SP[SearchPeople]
        PS[ProfileSetupFinal]
    end

    subgraph AUTH["Auth Stack"]
        MAIN[Main Tab Navigator]
        CP2[CustomizeProfile]
        IB2[InterestAndBio]
        FR2[FollowRegions]
        RS2[RegistrationSuccess]
        SP2[SearchPeople]
        PS2[ProfileSetupFinal]
        PD[PostDetail]
        EP[EditProfile]
        PRD[ProfileDetail]
        CR[ChatRoom]
        CPOST[CreatePost - FullScreen Modal]
        EPOST[EditPost - FullScreen Modal]
    end

    subgraph TABS["Main Tab Navigator"]
        H[Home - Tab]
        T[Trending - Tab]
        RS3[RegionalStack - Tab]
        CON[Connections - Tab]
        CH[Chat - Tab]
        N[Notifications - Tab]
        S[Search - Tab]
        SP3[SavedPosts - Tab]
        HP[HashtagPosts - Tab]
    end

    MAIN --> TABS

    subgraph REG["Regional Stack (Nested)"]
        RF[Regional Feed]
        CR3[CustomizeRegion]
        RFS[Region Feed]
    end

    RS3 --> REG
```

## RootNavigator Decision Logic

The RootNavigator is the central decision point. It determines which screens to show based on three conditions:

1. **Authentication state**: Is the user logged in?
2. **Profile completion**: Has the user finished onboarding?
3. **Splash/loading state**: Are fonts loaded? Is auth hydrated?

```typescript
const RootNavigator: React.FC = () => {
  const { isAuthenticated, isLoading, user } = useAuth();
  const [showSplash, setShowSplash] = useState(true);
  const [isNavReady, setIsNavReady] = useState(false);
  const [initialState, setInitialState] = useState<NavState | undefined>();

  // Splash screen minimum duration (2 seconds for branding)
  useEffect(() => {
    const timer = setTimeout(() => setShowSplash(false), 2000);
    return () => clearTimeout(timer);
  }, []);

  // Restore saved navigation state
  useEffect(() => {
    AsyncStorage.getItem(NAVIGATION_STATE_KEY).then(savedState => {
      if (savedState) setInitialState(JSON.parse(savedState));
      setIsNavReady(true);
    });
  }, []);

  // Determine initial route based on profile completion
  const isProfileComplete = !!(
    user?.is_profile_customized ||
    user?.profile_complete ||
    (user?.current_step && Number(user.current_step) >= 3)
  );

  // Show splash while loading
  if (showSplash || isLoading || !isNavReady) {
    return <CustomSplashScreen />;
  }

  return (
    <NavigationContainer
      initialState={initialState}
      onStateChange={handleStateChange}
    >
      <Header visible={isAuthenticated} />
      <Stack.Navigator
        key={isAuthenticated ? 'auth' : 'guest'}
        initialRouteName={
          isAuthenticated
            ? (isProfileComplete ? 'Main' : 'CustomizeProfile')
            : 'Login'
        }
      >
        {/* Guest screens or Auth screens */}
      </Stack.Navigator>
    </NavigationContainer>
  );
};
```

### Key Decision Points

| Condition | Value | Navigation Route | Reasoning |
|-----------|-------|------------------|-----------|
| isAuthenticated | false | Login | User must authenticate first |
| isAuthenticated | true, profile incomplete | CustomizeProfile | User must complete onboarding |
| isAuthenticated | true, profile complete | Main (tab navigator) | Full app access |
| isLoading | true | CustomSplashScreen | Auth state not yet determined |
| showSplash | true | CustomSplashScreen | Branding minimum duration |

## Navigation State Persistence

The app persists navigation state to AsyncStorage so users return to their last screen on cold start.

```typescript
// State persistence with debounce
const persistTimerRef = useRef<NodeJS.Timeout>();

const handleStateChange = (state: NavigationState | undefined) => {
  if (!state) return;

  // Debounce persistence to avoid frequent writes
  if (persistTimerRef.current) clearTimeout(persistTimerRef.current);

  persistTimerRef.current = setTimeout(() => {
    // Redact sensitive route params before persistence
    const minimalState = {
      ...state,
      routes: state.routes.map(r => ({
        name: r.name,
        params: undefined,  // Strip params to avoid storing sensitive data
      })),
    };
    AsyncStorage.setItem(NAVIGATION_STATE_KEY, JSON.stringify(minimalState));
  }, 1000);
};
```

**Why redact params?** Route parameters may contain user IDs, post IDs, or other sensitive identifiers. Persisting them would expose potentially sensitive data in AsyncStorage. The app stores only route names -- the actual params are re-fetched from the server when the route loads.

## Header Visibility Management

The header is rendered outside the navigator at the RootNavigator level. This gives precise control over when it appears without duplicating it in each screen.

```typescript
// Header is shown only for authenticated users on non-excluded screens
const hideHeaderOnScreens = [
  'Welcome', 'Login', 'SignUp', 'VerifyOTP', 'EmailVerified',
  'CustomizeProfile', 'InterestAndBio', 'FollowRegions',
  'RegistrationSuccess', 'SearchPeople', 'ProfileSetupFinal',
  'CreatePost', 'EditPost', 'PostDetail'
];

return (
  <>
    {isAuthenticated && !hideHeaderOnScreens.includes(currentRoute) && <Header />}
    <Stack.Navigator>
      {/* Screens */}
    </Stack.Navigator>
  </>
);
```

The current route is tracked via `NavigationContainer.onReady` and `onStateChange` callbacks. This approach avoids the complexity of `headerShown: false` on individual screen options while giving a single source of truth for header visibility.

## Tab Navigator with Custom Footer

The main app screen uses `createBottomTabNavigator` with all tabs having `tabBar={() => null}`. A custom `Footer` component is rendered outside the tab navigator, pinned to the screen bottom, and animates independently.

```mermaid
flowchart LR
    subgraph SCREEN["Full Screen Layout"]
        HEADER[Header - controlled by scroll]
        TABS[Tab Content - fills remaining space]
        FOOTER[Footer - custom navigation bar]
    end

    HEADER -->|"hides on scroll down<br/>shows on scroll up"| SCROLL
    FOOTER -->|"hides on scroll down<br/>shows on scroll up"| SCROLL
```

**Why a custom footer instead of the built-in tab bar?**

1. **Custom animation**: The footer hides/shows on scroll with header, creating a unified experience. The built-in tab bar does not support this easily.

2. **Create post button**: The footer has a center FAB (Floating Action Button) that opens the CreatePost screen. This is difficult to achieve with the default tab bar.

3. **Performance**: The footer is `memo`-wrapped and only re-renders when its specific state changes, not on every navigation event.

## Modal Presentations

The app uses two types of modal presentations:

| Screen | Animation | Presentation | Use Case |
|--------|-----------|--------------|----------|
| CreatePost | slide_from_bottom | fullScreenModal | Full-screen creation experience |
| EditPost | slide_from_bottom | fullScreenModal | Editing existing posts |
| EchoModal | (custom) | (overlay) | Content reposting dialog |
| ShareModal | (custom) | (overlay) | Content sharing dialog |

The Echo and Share modals are not navigation screens. They are rendered as absolute-positioned overlays in the RootNavigator, controlled by the UI store:

```typescript
// Echo and Share modals are global overlays managed by UI store
const { activePostForEcho, activePostForShare } = useUIState();
const { setActivePostForEcho, setActivePostForShare } = useUIActions();

return (
  <>
    <Stack.Navigator>...screens...</Stack.Navigator>

    <EchoModal
      visible={!!activePostForEcho}
      post={activePostForEcho}
      onClose={() => setActivePostForEcho(null)}
    />

    <ShareModal
      visible={!!activePostForShare}
      post={activePostForShare}
      onClose={() => setActivePostForShare(null)}
    />
  </>
);
```

This pattern allows any screen to trigger an echo or share action without navigating to a new screen. The modal overlays the current content, providing a seamless user experience.

## Deep Linking Architecture

The app registers a custom URL scheme in `app.json`:

```json
{
  "expo": {
    "scheme": "myapp"
  }
}
```

Deep linking is used for:
- Push notification tap handling (navigate to specific post, profile, or chat)
- External URL sharing (open a specific post from a shared link)
- Password reset links (open the reset password screen with a token)

The deep link handler parses the URL path and maps it to a navigation action:

```typescript
const linking = {
  prefixes: ['myapp://', 'https://myapp.example.com'],
  config: {
    screens: {
      PostDetail: 'post/:postId',
      ProfileDetail: 'user/:userId',
      ChatRoom: 'chat/:userId',
      VerifyOTP: 'verify-otp/:userId/:email',
      ResetPassword: 'reset-password/:token',
    },
  },
};

// Pass to NavigationContainer
<NavigationContainer linking={linking}>
```

## Related Documents

- For auth navigation details: [Auth Navigator](./02-auth-navigator.md)
- For the main tab structure: [Main Navigator](./03-main-navigator.md)
- For provider composition: [Provider Composition](../01-architecture/03-provider-composition.md)
- For scroll behavior: [Scroll Management](../08-hooks-and-patterns/03-scroll-management.md)
