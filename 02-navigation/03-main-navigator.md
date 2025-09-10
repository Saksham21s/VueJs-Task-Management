# Main Navigator -- Post-Auth Navigation

## Tab Navigator Architecture

After authentication, the main app screen uses a bottom tab navigator with a custom footer. The tab navigator contains 8 tabs, each with its own screen stack.

```mermaid
flowchart TD
    MAIN[Main Tab Navigator] --> H[Home Tab]
    MAIN --> T[Trending Tab]
    MAIN --> RS[Regional Stack Tab]
    MAIN --> CON[Connections Tab]
    MAIN --> CH[Chat Tab]
    MAIN --> N[Notifications Tab]
    MAIN --> S[Search Tab]
    MAIN --> SP[Saved Posts Tab]
    MAIN --> HP[Hashtag Posts Tab]

    RS --> RF[Regional Feed]
    RS --> CR[Customize Region]
    RS --> RFS[Region Feed]

    subgraph MODAL["Modal Screens (from Root Stack)"]
        PD[Post Detail]
        EP[Edit Profile]
        PRD[Profile Detail]
        CRS[Chat Room]
        CP[Create Post - fullScreenModal]
        EPS[Edit Post - fullScreenModal]
    end

    H -->|navigate| PD
    H -->|navigate| PRD
    CH -->|navigate| CRS
    CRS -->|navigate| PRD
```

## Tab Configuration

The tab navigator uses `createBottomTabNavigator` with a hidden default tab bar. A custom `Footer` component renders the navigation UI.

```javascript
const Tab = createBottomTabNavigator();

const MainTabNavigator = () => {
  const navigation = useNavigation();

  return (
    <View style={styles.container}>
      {/* Tab content */}
      <Tab.Navigator
        screenOptions={{ headerShown: false }}
        tabBar={() => null}  // Hide default tab bar
        initialRouteName="Home"
      >
        <Tab.Screen name="Home" component={HomeScreen} />
        <Tab.Screen name="Trending" component={TrendingScreen} />
        <Tab.Screen name="RegionalStack" component={RegionsStack} />
        <Tab.Screen name="Connections" component={ConnectionsScreen} />
        <Tab.Screen name="Chat" component={InboxScreen} />
        <Tab.Screen name="Notifications" component={NotificationScreen} />
        <Tab.Screen name="Search" component={SearchScreen} />
        <Tab.Screen name="SavedPosts" component={SavedPostsScreen} />
        <Tab.Screen name="HashtagPosts" component={HashtagFeedScreen} />
      </Tab.Navigator>

      {/* Custom footer */}
      <Footer onCreatePost={() => navigation.navigate('CreatePost')} />
    </View>
  );
};
```

### Tab Reference

| Tab Name | Component | Description | Key Features |
|----------|-----------|-------------|--------------|
| Home | HomeScreen | Primary content feed | Infinite scroll, pull-to-refresh |
| Trending | TrendingScreen | Popular/trending content | Hashtag-based, top posts |
| RegionalStack | RegionsStack | Location-based content | Nested stack navigator |
| Connections | ConnectionsScreen | Social network | Followers, following lists |
| Chat | InboxScreen | Message inbox | Real-time updates, search |
| Notifications | NotificationScreen | Push/in-app notifications | Unread count badge, tabs |
| Search | SearchScreen | User and hashtag search | Debounced input |
| SavedPosts | SavedPostsScreen | Bookmarked posts | Same feed pattern |
| HashtagPosts | HashtagFeedScreen | Posts for a specific tag | Dynamic tag loading |

## Custom Footer Component

The footer is the primary navigation bar for the app. It renders outside the tab navigator for full control over animations and layout.

```mermaid
flowchart LR
    subgraph FOOTER["Footer Component"]
        HOME[Home Icon]
        TREND[Trending Icon]
        CREATE[Create Post FAB]
        CHAT[Chat Icon]
        NOTIF[Notifications Icon]
    end
```

**Footer features:**
- Five navigation icons (Home, Trending, Create, Chat, Notifications)
- Center FAB (Floating Action Button) for post creation
- Active tab highlighting
- Animated hide/show on scroll (coordinated with header)
- Wrapped in `memo` to prevent unnecessary re-renders

**Scroll coordination:**
```javascript
// In the UI store - header and footer hide/show together
const handleScroll = (event) => {
  const currentOffset = event.nativeEvent.contentOffset.y;
  const diff = currentOffset - lastOffset.current;

  // Reset at top
  if (currentOffset <= 50) {
    setHeaderVisible(true);
    setFooterVisible(true);
    return;
  }

  // Sensitivity threshold to avoid flickering
  if (Math.abs(diff) < 5) return;

  if (diff > 0) {
    // Scrolling down - hide
    setHeaderVisible(false);
    setFooterVisible(false);
  } else {
    // Scrolling up - show
    setHeaderVisible(true);
    setFooterVisible(true);
  }

  lastOffset.current = currentOffset;
};
```

## Nested Stack: RegionalStack

The RegionalStack is a nested navigator within the tab navigator. It manages three screens related to location-based content:

```javascript
const RegionsStack = () => (
  <Stack.Navigator screenOptions={{
    headerShown: false,
    animation: 'slide_from_right',
  }}>
    <Stack.Screen name="Regional" component={RegionalFeedScreen} />
    <Stack.Screen name="CustomizeRegion" component={CustomizeRegionScreen} />
    <Stack.Screen name="RegionFeed" component={RegionFeedScreen} />
  </Stack.Navigator>
);
```

This nested stack allows the user to navigate from the regional feed into region customization and then into a specific region's feed without leaving the tab context. The tab remains active and the footer stays visible.

## Modal Screens

Several screens are presented as modals in the root stack rather than tabs:

| Screen | Animation | Gesture | Purpose |
|--------|-----------|---------|---------|
| PostDetail | slide_from_right | Full-screen swipe back | View post with comments |
| EditProfile | slide_from_right | Swipe back | Edit user profile |
| ProfileDetail | slide_from_right | Full-screen swipe back | View another user's profile |
| ChatRoom | slide_from_right | Full-screen swipe back | Individual chat conversation |
| CreatePost | slide_from_bottom | None (full-screen) | Create a new post |
| EditPost | slide_from_bottom | None (full-screen) | Edit existing post |

The `fullScreenGestureEnabled` option on PostDetail, ProfileDetail, and ChatRoom allows users to swipe from the left edge to go back -- a native-feeling gesture that is more intuitive than tapping a back button.

## Screen Transition Between Tabs

When a user taps the same tab twice, the app scrolls to the top of that tab's content. This is the standard social media behavior.

```javascript
// Scroll-to-top on double-tap
const handleTabPress = (tabName) => {
  if (currentTab === tabName) {
    // Already on this tab - scroll to top
    triggerScrollToTop(tabName);
  } else {
    // Switch to tab
    setCurrentTab(tabName);
  }
};
```

The `scrollTrigger` in the UI store coordinates this behavior. When the trigger is updated with a tab name and timestamp, the corresponding screen's FlashList scrolls to the top.

## Performance Considerations

1. **Tab Navigator with `tabBar={() => null}`**: Hiding the default tab bar prevents React Navigation from rendering its tab bar component, saving memory and render time. The custom Footer is lighter and only re-renders when necessary.

2. **Memo-wrapped Footer**: `export default memo(MainTabNavigator)` prevents re-renders when the parent component updates but the tab state has not changed.

3. **Lazy tab loading**: React Navigation tabs load lazily by default. A tab's content is not rendered until the user navigates to it for the first time.

4. **Nested stack for Regional**: Using a nested stack instead of a flat navigator keeps the regional navigation isolated. Changes to the regional stack do not affect the root stack or other tabs.

## Related Documents

- For the full navigation tree: [Routing Architecture](./01-routing-architecture.md)
- For auth navigation: [Auth Navigator](./02-auth-navigator.md)
- For scroll behavior: [Scroll Management](../08-hooks-and-patterns/03-scroll-management.md)
- For the UI store: [Zustand Stores](../03-state-management/02-zustand-stores.md)
