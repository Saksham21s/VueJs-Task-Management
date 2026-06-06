# Problem: Navigation State Persistence Across App Restarts

## The Problem

When a user is deep in the application (e.g., viewing a post, looking at comments, scrolling through a user's profile) and the app is killed by the OS (memory pressure) or restarted (crash, update), the user loses their place. They return to the home feed and must navigate back to where they were.

This is frustrating because:

1. The user may have scrolled through 50 posts to find the one they were viewing
2. The user may have filled in a comment that is now lost
3. The user may not remember exactly where they were

From a user experience perspective, losing navigation state feels like the application has "forgotten" the user. For a production application targeting high download volume, this is unacceptable.

## The Solution: Persist Navigation State to AsyncStorage

React Navigation provides a built-in mechanism for persisting and restoring navigation state:

```typescript
import { NavigationContainer } from '@react-navigation/native';
import AsyncStorage from '@react-native-async-storage/async-storage';

const NAVIGATION_STATE_KEY = 'navigation-state';

export function RootNavigator() {
  const [isReady, setIsReady] = useState(false);
  const [initialState, setInitialState] = useState();

  useEffect(() => {
    // Restore navigation state on app launch
    const restoreState = async () => {
      try {
        const savedState = await AsyncStorage.getItem(NAVIGATION_STATE_KEY);
        if (savedState) {
          const state = JSON.parse(savedState);

          // Validate that the saved state is still valid
          // (e.g., the target screens still exist in the navigation tree)
          if (isValidNavigationState(state)) {
            setInitialState(state);
          }
        }
      } catch (e) {
        // If restoration fails, start fresh
        console.warn('Failed to restore navigation state:', e);
      } finally {
        setIsReady(true);
      }
    };

    restoreState();
  }, []);

  if (!isReady) {
    return null; // Or splash screen
  }

  return (
    <NavigationContainer
      initialState={initialState}
      onStateChange={(state) => {
        // Save navigation state on every change
        AsyncStorage.setItem(NAVIGATION_STATE_KEY, JSON.stringify(state));
      }}
    >
      <RootNavigatorInternal />
    </NavigationContainer>
  );
}
```

## The State Validation Problem

Restoring navigation state is not as simple as saving and loading JSON. The saved state might reference screens that:

1. **Do not exist in the current navigation tree** (screen was renamed or removed)
2. **Have stale params** (e.g., a post ID that no longer exists)
3. **Are part of a navigator that requires authentication** (user logged out)

```mermaid
flowchart TD
    LOAD[Load navigation state from AsyncStorage] --> PARSE[Parse JSON]
    PARSE --> VALIDATE{Validate state}

    VALIDATE --> CHECK_SCREENS{Do all screen names exist?}
    CHECK_SCREENS -->|No| RESET[Reset to default state]
    CHECK_SCREENS -->|Yes| CHECK_AUTH{Is user authenticated?}
    CHECK_AUTH -->|No| RESET

    CHECK_AUTH -->|Yes| CHECK_STALE{Are params still valid?}
    CHECK_STALE -->|Stale post ID| REMOVE[Remove stale routes]
    CHECK_STALE -->|Valid| USE[Use saved state]

    REMOVE --> HAS_ROUTES{Any routes left?}
    HAS_ROUTES -->|Yes| USE
    HAS_ROUTES -->|No| RESET

    RESET --> DEFAULT[Start at home screen]
```

### Validation function

```typescript
function isValidNavigationState(state: any): boolean {
  if (!state || !state.routes) return false;

  try {
    // Flatten the route tree and check every route name
    const routes = flattenRoutes(state);

    for (const route of routes) {
      // Check that the screen name exists in our navigation tree
      if (!navigationRegistry.has(route.name)) {
        return false;
      }

      // Check that the screen does not require auth if user is logged out
      if (requiresAuth(route.name) && !authState.isLoggedIn) {
        return false;
      }
    }

    return true;
  } catch {
    return false;
  }
}

const navigationRegistry = new Set([
  'Home',
  'Feed',
  'PostDetail',
  'ProfileDetail',
  'ChatRoom',
  'Comments',
  'Notifications',
  // ... all registered screen names
]);

const authScreens = new Set([
  'EditProfile',
  'Settings',
  'ChatRoom', // Requires auth
  'NewMessage',
  // ... screens that require authentication
]);

function requiresAuth(screenName: string): boolean {
  return authScreens.has(screenName);
}
```

## The Stale Params Problem

A saved navigation state might reference a post that was deleted. Navigating to it would show a "Post not found" error. The solution is to validate params on restore:

```typescript
async function validateNavigationState(state: any): Promise<any> {
  // For each route in the state, validate its params
  const validatedRoutes = await Promise.all(
    state.routes.map(async (route: any) => {
      if (route.name === 'PostDetail' && route.params?.postId) {
        // Check if the post still exists
        const exists = await checkPostExists(route.params.postId);
        if (!exists) {
          // Remove this route and everything after it
          return null;
        }
      }
      return route;
    })
  );

  // Filter out invalid routes
  state.routes = validatedRoutes.filter(Boolean);

  // If no routes left, start fresh
  if (state.routes.length === 0) {
    return undefined;
  }

  return state;
}
```

## Edge Cases

### Edge Case: Navigation State Too Large

A user who has navigated deeply (10+ screens stacked) will have a large navigation state JSON. AsyncStorage has a ~6MB limit on Android, so this is not a practical concern, but the state should be trimmed to prevent unnecessary storage.

**Solution**: Limit restored state to the last 5 screens. If the user had 10 screens stacked, only the last 5 are restored:

```typescript
function trimNavigationState(state: any, maxDepth: number = 5): any {
  if (!state?.routes) return state;

  if (state.routes.length > maxDepth) {
    return {
      ...state,
      index: maxDepth - 1,
      routes: state.routes.slice(state.routes.length - maxDepth),
    };
  }

  return state;
}
```

### Edge Case: User Logs Out on Another Device

The saved navigation state is tied to the navigation tree, not the user. If User A logs in on Device B, the navigation state from User B's session should not be restored.

**Solution**: Key the navigation state by user ID:

```typescript
const NAVIGATION_STATE_KEY = (userId: string) =>
  `navigation-state-${userId}`;

// On login
const savedState = await AsyncStorage.getItem(NAVIGATION_STATE_KEY(authUser.id));

// On logout
AsyncStorage.removeItem(NAVIGATION_STATE_KEY(currentUserId));
```

This ensures that each user's navigation state is independent.

## Key Lessons

1. **Navigation state persistence is not free**. It adds ~200ms to cold start time (AsyncStorage read + JSON parse + validation).
2. **Always validate restored state**. Screen names change, params go stale, and users log out.
3. **Key by user ID**. Navigation state from one user should not be restored for another.
4. **Trim deep navigation stacks**. Restoring a 20-screen stack takes longer and may confuse the user.
5. **Handle the edge case where the target content was deleted**. Show a friendly error instead of crashing.

## Related

- [Routing Architecture](../02-navigation/01-routing-architecture.md)
- [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
- [Session Restore Flow](../05-authentication/04-session-restore-flow.md)
