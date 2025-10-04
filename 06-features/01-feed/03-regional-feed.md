# Regional Feed

## Overview

The regional feed delivers location-based content. Users select geographic regions that interest them, and the feed shows posts tagged with those regions.

## Region Hierarchy

```mermaid
flowchart TD
    WORLD[Global] --> ASIA[Asia]
    WORLD --> NA[North America]
    WORLD --> EUROPE[Europe]

    ASIA --> INDIA[India]
    ASIA --> JAPAN[Japan]

    INDIA --> MAHARASHTRA[Maharashtra]
    INDIA --> DELHI[Delhi]
    INDIA --> KARNATAKA[Karnataka]

    MAHARASHTRA --> MUMBAI[Mumbai]
    MAHARASHTRA --> PUNE[Pune]
```

Users can follow at any level. Following a parent region automatically includes all child regions in the feed.

## Region Selection

Users select regions during onboarding (Step 3: Follow Regions). They can also customize their region preferences at any time from the region feed screen.

```typescript
// API endpoints for region management
const ROUTES = {
  REGIONS: {
    LIST: 'regions',                    // GET: Fetch all regions
    FOLLOW: () => 'regions/follow',      // POST: Follow a region
    UNFOLLOW: () => 'regions/unfollow',  // POST: Unfollow a region
    GET_BY_PARENT: (id) => `regions/${id}`, // GET: Get child regions
  },
};
```

## Region Feed Screen

The region feed is organized as a nested stack navigator within the main tab navigator:

```typescript
const RegionsStack = () => (
  <Stack.Navigator>
    <Stack.Screen name="Regional" component={RegionalFeedScreen} />
    <Stack.Screen name="CustomizeRegion" component={CustomizeRegionScreen} />
    <Stack.Screen name="RegionFeed" component={RegionFeedScreen} />
  </Stack.Navigator>
);
```

**Screen flow:**
1. RegionalFeedScreen: Shows posts from user's followed regions, with a "Customize" button
2. CustomizeRegionScreen: Allows adding/removing followed regions from a hierarchical list
3. RegionFeedScreen: Shows posts from a single specific region

## Regional Feed Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Service
    participant API
    participant Cache

    User->>Screen: Opens Regional tab
    Screen->>Service: getRegionalFeed(regionId, isState, page)
    Service->>API: GET /regions/feed/{regionId}
    API-->>Service: { posts, region, next_page }
    Service-->>Screen: Normalized posts + region metadata
    Screen->>User: Display regional posts

    User->>Screen: Taps "Customize"
    Screen->>Screen: Navigate to CustomizeRegion

    User->>Screen: Selects a new region
    Screen->>API: POST /regions/follow
    API-->>Screen: Success

    User->>Screen: Taps on a region name
    Screen->>Screen: Navigate to RegionFeed
    Screen->>Service: getRegionalFeed(newRegionId, false, 1)
    Service->>API: GET /regions/feed/{newRegionId}
    API-->>Service: Region-specific posts
    Screen->>User: Show region-specific content
```

## Regional Content Creation

When creating a post, users can optionally tag a region. The post then appears in that region's feed.

```typescript
const CreatePostForm = () => {
  const [regionId, setRegionId] = useState(user?.region_id);

  const submitPost = () => {
    const formData = new FormData();
    formData.append('post_text', text);
    formData.append('region_id', regionId); // Tag the region
    // ... other post data
  };
};
```

## Related Documents

- For feed overview: [Feed Overview](./01-overview.md)
- For onboarding regions: [Registration and Onboarding Flow](../../05-authentication/05-registration-onboarding-flow.md)
- For post creation: [Post Creation](../02-posts/02-post-creation.md)
